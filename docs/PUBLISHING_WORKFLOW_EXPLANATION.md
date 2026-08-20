# Anytype Web Publishing Workflow & Function Execution Specification

## 1. Overview

This document explains what happens step-by-step when a user clicks **"Publish"** in Anytype. It details the functions invoked within **this repository (`anytype-ts`)** and clarifies what heavy lifting occurs in **external repositories (`anytype-heart` middleware & publishing gateway services)**.

---

## 2. Execution Flow in THIS Repository (`anytype-ts`)

When a user clicks "Publish" in the desktop UI, the execution travels through the following layers in `anytype-ts`:

```
[UI Menu] -> [MenuPublish.onPublish()] -> [C.PublishingCreate()] -> [dispatcher.request()] -> [ServiceClient gRPC-Web]
                                                                                                        │
                                                                                                        v
                                                                                           (To Go Middleware)
```

### Step-by-Step Function Breakdown:

1. **UI Component & User Event (`src/ts/component/menu/publish.tsx`):**
   - **Component:** `MenuPublish`
   - **Input Handler:** `setSlugHandler(v)` cleans and slugifies user-entered URI strings using `U.String.slug(v)`.
   - **Trigger Function:** `onPublish(isUpdate?: boolean)`
     ```typescript
     const onPublish = (isUpdate?: boolean) => {
         publishRef.current?.setLoading(true);

         C.PublishingCreate(space, rootId, slug, spaceInfoRef.current?.getValue(), (message: any) => {
             publishRef.current?.setLoading(false);
             if (!message.error.code && message.url) {
                 Action.openUrl(message.url); // Opens published site in browser
                 close();
             }
         });
     };
     ```

2. **API Command Wrapper Layer (`src/ts/lib/api/command.ts`):**
   - **Function:** `C.PublishingCreate(...)`
     ```typescript
     export const PublishingCreate = (spaceId: string, objectId: string, uri: string, joinSpace: boolean, callBack?: (message: any) => void) => {
         dispatcher.request('PublishingCreate', {
             objectId,
             spaceId,
             uri,
             joinSpace,
         }, callBack);
     };
     ```

3. **Dispatcher & Serialization Layer (`src/ts/lib/api/dispatcher.ts` & `service.ts`):**
   - **Function:** `dispatcher.request('PublishingCreate', payload, callback)`
   - Serializes payload using `ts-proto` `MessageFns` encoders (`struct.ts`).
   - Sends binary gRPC-Web request (`application/grpc-web+proto`) over localhost port to `anytypeHelper`.

4. **Response Handling Layer (`src/ts/lib/api/response.ts`):**
   - **Function:** `Response.PublishingCreate(response)`
   - Decodes protobuf response bytes and delivers `{ url, error }` to the UI callback.

5. **Client URL Action (`src/ts/lib/util/action.ts`):**
   - **Function:** `Action.openUrl(message.url)`
   - Opens the newly created public webpage in the operating system's default browser.

---

## 3. Operations Handled in EXTERNAL Repositories

This frontend repository (`anytype-ts`) does **NOT** compile HTML, decrypt block trees, or host static files locally in JavaScript. All static page generation and gateway uploads are performed by external services:

### Repository 1: `anytype-heart` (Go Middleware Backend)
- **Role:** Local backend process (`anytypeHelper` binary).
- **Functions Executed:**
  1. **gRPC Endpoint Handler:** Receives `PublishingCreate` RPC call from `anytype-ts`.
  2. **CRDT Block Fetch & Decryption:** Loads document blocks, custom relations, and media file chunks from encrypted local storage (`anytype-heart/pb`).
  3. **Site Generation & Compilation:**
     - Converts internal CRDT block trees into HTML/CSS/JS static bundles or JSON AST.
     - Decrypts local image files and prepares them for media storage upload.
     - Rewrites internal block URLs (`anytype://file/<id>`) to public Gateway CDN paths.
  4. **Gateway Transfer:** Communicates with the remote publishing gateway service.

### Repository 2: `any-sync-publish` / Public Gateway Service
- **Role:** Cloud hosting and IPFS gateway node.
- **Functions Executed:**
  1. **Asset Storage Upload:** Receives compiled static site bundles and decrypted image files, storing them in S3/Cloud Storage or IPFS nodes.
  2. **Domain & URI Routing:** Registers the public URI slug (e.g. `https://anytype.page/my-page`) and binds it to the published object snapshot.
  3. **HTTP Web Serving:** Serves public web traffic, SSL certificates, and static site assets to external web visitors.
  4. Returns the final public URL back to `anytype-heart`, which forwards it to `anytype-ts`.

---

## 4. Summary Table of Functions & Responsibilities

| Function / Action | Location / Repository | Responsibility |
| :--- | :--- | :--- |
| `MenuPublish.onPublish()` | `anytype-ts` (`src/ts/component/menu/publish.tsx`) | UI button event, loading state, triggers publish command. |
| `C.PublishingCreate()` | `anytype-ts` (`src/ts/lib/api/command.ts`) | Constructs protobuf request payload. |
| `dispatcher.request()` | `anytype-ts` (`src/ts/lib/api/dispatcher.ts`) | Sends gRPC-Web request to localhost middleware. |
| `Action.openUrl()` | `anytype-ts` (`src/ts/lib/util/action.ts`) | Opens returned URL in external browser. |
| `PublishingCreate` Service | `anytype-heart` (External Go repo) | Decrypts document, compiles HTML/assets, sends bundle to gateway. |
| Gateway Host / IPFS Node | `any-sync-publish` (External Cloud repo) | Hosts static HTML/CSS files on public Web and routes domain URIs. |

---
