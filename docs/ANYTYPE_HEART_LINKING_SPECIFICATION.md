# Linking Anytype-Heart (Go Middleware) to Anytype-TS (Frontend/Electron)

## 1. Executive Summary

This document explains the technical mechanisms used to link **`anytype-heart`** (the Go-based backend/middleware repository) into **`anytype-ts`** (the Electron/React/TypeScript frontend application repository).

It details the lifecycle across three distinct phases:
1. **Build & Fetch Phase** (Downloading/building the `anytypeHelper` binary).
2. **Packaging Phase** (Bundling native binaries into the Electron ASAR container).
3. **Runtime & IPC Linking Phase** (Spawning child process and establishing loopback gRPC-Web proxy connections).

---

## 2. Phase 1: Build & Fetch (`update.sh` & `middleware.version`)

The Go middleware is compiled into a standalone executable called **`anytypeHelper`** (or `anytypeHelper.exe` on Windows).

### 1. Version Pinning:
The exact required version of `anytype-heart` is pinned in the `middleware.version` file at the root of the repo.

### 2. Fetch Script (`update.sh` / `update-ci.sh`):
When running `./update.sh <platform> <arch>`:
- The script queries GitHub releases for `anyproto/anytype-heart` matching the tag in `middleware.version`.
- Downloads the release asset archive (`addon.tar.gz` or `addon.zip`).
- Extracts the compiled `grpc-server` binary and renames it to `dist/anytypeHelper` (or `dist/anytypeHelper.exe`).
- Downloads and extracts accompanying `.proto` files into `dist/lib/protos/` and generated JSON assets into `dist/lib/json/generated/`.

### 3. Alternative Local Checkout Mode:
Developers working on both repos clone `anytype-heart` alongside `anytype-ts` and run:
```bash
cd ../anytype-heart && make install-dev-js CLIENT_DESKTOP_PATH=../anytype-ts
```
This builds `anytypeHelper` directly from Go source and copies it into `anytype-ts/dist/`.

---

## 3. Phase 2: Binary Packaging (`package.json` & `electron-builder`)

Because `anytypeHelper` is a compiled native Go binary, it cannot be packed inside Electron's compressed `app.asar` archive.

In `package.json`, `electron-builder` is configured with `asarUnpack` and `files` directives:

```json
"build": {
  "asarUnpack": [
    "dist/anytypeHelper",
    "dist/anytypeHelper.exe"
  ],
  "files": [
    "dist/anytypeHelper",
    "dist/anytypeHelper.exe"
  ]
}
```

This ensures `anytypeHelper` remains a standalone executable file in the app bundle resources directory alongside Electron's native Node binaries.

---

## 4. Phase 3: Runtime Execution & Linking

When the Electron desktop application launches, `anytype-ts` links to `anytypeHelper` through a child process spawn and localhost loopback proxy.

### Step 1: Binary Path Resolution (`electron/ts/main.ts`)
The main process computes the unpacked binary path:
```typescript
const binPath = fixPathForAsarUnpack(
    path.join(__dirname, 'dist', `anytypeHelper${is.windows ? '.exe' : ''}`)
);
```

### Step 2: Child Process Spawn (`electron/ts/server.ts`)
The main process invokes `Server.start(binPath, workingDir)`:
```typescript
this.cp = childProcess.spawn(
    binPath,
    [ '127.0.0.1:0', '127.0.0.1:0' ],
    { windowsHide: false, env }
);
```
Passing `127.0.0.1:0` tells `anytypeHelper` to bind its gRPC server and gRPC-Web HTTP proxy to an available dynamic loopback port on `localhost`.

### Step 3: Dynamic Port Discovery (`electron/ts/server.ts`)
- `anytypeHelper` writes its startup message to `stdout`:
  `gRPC Web proxy started at: 127.0.0.1:<DYNAMIC_PORT>`
- Electron's `Server.ts` captures stdout with a regex:
  ```typescript
  const stdoutWebProxyPrefix = 'gRPC Web proxy started at: ';
  if (str.indexOf(stdoutWebProxyPrefix) >= 0) {
      const regex = new RegExp(stdoutWebProxyPrefix + '([^\n^\s]+)');
      this.address = 'http://' + regex.exec(str)[1]; // e.g. "http://127.0.0.1:58432"
  }
  ```

### Step 4: Renderer IPC Linking (`electron/ts/preload.cjs` & `src/ts/lib/api/dispatcher.ts`)
- Electron exposes `this.address` to the React renderer via Electron IPC (`window.electron.getServerAddress()`).
- The React frontend API dispatcher (`src/ts/lib/api/dispatcher.ts`) configures its gRPC-Web `ServiceClient` using this dynamically assigned localhost URL.
- All subsequent UI actions (`C.BlockCreate`, `C.ObjectOpen`, `C.PublishingCreate`) are dispatched over gRPC-Web to `http://127.0.0.1:<DYNAMIC_PORT>`.

---

## 5. Summary Architecture Diagram

```
┌────────────────────────────────────────────────────────────────────────┐
│                        BUILD / PACKAGING TIME                          │
│  [anyproto/anytype-heart] ──> update.sh ──> dist/anytypeHelper        │
│                                                   │                    │
│                                           electron-builder             │
│                                                   │                    │
│                                           [app.asar.unpacked/...]      │
└────────────────────────────────────────────────────────────────────────┘
                                   │
                                   ▼
┌────────────────────────────────────────────────────────────────────────┐
│                             RUNTIME EXECUTION                          │
│                                                                        │
│  ┌───────────────────────┐   child_process.spawn()  ┌───────────────┐ │
│  │ Electron Main Process │ ────────────────────────>│ anytypeHelper │ │
│  └───────────┬───────────┘                          │ (Go Backend)  │ │
│              │                                      └───────┬───────┘ │
│         IPC  │ stdout: "gRPC Web proxy started..."          │         │
│              ▼                                              │         │
│  ┌───────────────────────┐         gRPC-Web Calls           │         │
│  │ React Renderer UI     │ ─────────────────────────────────┘         │
│  │ (anytype-ts)          │   http://127.0.0.1:<dynamic_port>          │
│  └───────────────────────┘                                            │
└────────────────────────────────────────────────────────────────────────┘
```

---
