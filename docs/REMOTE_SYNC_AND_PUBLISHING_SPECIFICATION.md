# Remote Server Synchronization & Web Publishing Specification

## 1. Executive Summary & Purpose

This specification document focuses strictly on the architecture, endpoints, data streams, and protocols required for a backend system that supports **Remote Server / Node Synchronization** and **Public Web & Network Publishing** for Anytype clients.

If you are building an independent backend service tasked specifically with multi-device peer/server synchronization, encrypted media asset delivery, live query subscriptions, and public web page hosting, this document serves as your complete blueprint.

---

## 2. Remote Server Sync & Publishing Architecture

### 2.1 Core Synchronization Paradigm
Anytype uses a local-first, peer-to-peer, zero-knowledge encrypted synchronization model (`any-sync` network protocol).
When communicating with a remote synchronization node or backup server:
1. **Zero-Knowledge Encryption:** Data objects, blocks, relations, and file payloads are encrypted client-side before transmission. The remote sync server operates on encrypted DAGs (Directed Acyclic Graphs) and encrypted binary snapshots without reading plaintext content.
2. **Space-Based Access Isolation:** Data is partitioned into **Spaces**. Sync state, participant permissions, and cryptographic access keys are scoped per Space ID.
3. **P2P & Remote Node Protocol:** Nodes connect over TLS/gRPC or QUIC/WebSockets to exchange block updates, ACL changes, and file chunks.

---

## 3. Remote Server Synchronization RPC Command Catalog

Below is the complete specification of all backend routes required for remote node sync, multi-device peering, file payload transfer, and live state subscriptions.

---

### 3.1 Network Config & Account Sync Node Setup

| Route / Command | Payload Parameters | Description & Expected Server Action |
| :--- | :--- | :--- |
| `AccountCreate` | `networkMode`, `networkCustomConfigFilePath` | Registers client with remote sync node network (`any-sync`), initializing identity keys and P2P bootstrap node addresses. |
| `AccountSelect` | `id`, `rootPath`, `networkMode`, `networkCustomConfigFilePath`, `preferredSpaceId` | Connects active profile session to configured sync nodes and opens P2P sync streams for preferred space. |
| `AccountPreloadRemainingSpaces` | `{}` | Asynchronously initiates background remote node synchronization for inactive spaces. |

---

### 3.2 Space Collaboration, Membership & Sync ACLs

Synchronization permissions and peer access are governed by Space Access Control Lists (ACLs).

| Route / Command | Payload Parameters | Description & Expected Server Action |
| :--- | :--- | :--- |
| `SpaceInviteGenerate` | `spaceId`, `inviteType`, `permissions`, `shareWithinSpace` | Generates space invitation ticket (CID and File Key) for joining remote peers or backup nodes. |
| `SpaceInviteChange` | `spaceId`, `permissions` | Updates default permissions (Owner, Writer, Reader) for new sync peers using the invite. |
| `SpaceInviteView` | `inviteCid`, `inviteFileKey` | Queries remote sync node to verify invitation validity and retrieve space metadata. |
| `SpaceInviteRevoke` | `spaceId` | Invalidates active invitation tokens on remote sync nodes. |
| `SpaceInviteGetCurrent` | `spaceId` | Fetches active invitation link details for the space. |
| `SpaceMakeShareable` | `spaceId` | Converts local space into a remote network sync space and advertises space ID to sync nodes. |
| `SpaceStopSharing` | `spaceId` | Disconnects remote sync nodes and stops network replication for the space. |
| `SpaceJoin` | `networkId`, `spaceId`, `inviteCid`, `inviteFileKey` | Requests space ACL inclusion on remote nodes and begins full space sync replication. |
| `SpaceJoinCancel` | `spaceId` | Cancels pending space join/replication process with remote nodes. |
| `SpaceRequestApprove` | `spaceId`, `identity`, `permissions` | Approves pending peer sync join request on remote node. |
| `SpaceRequestDecline` | `spaceId`, `identity` | Rejects pending peer sync join request. |
| `SpaceParticipantPermissionsChange` | `spaceId`, `changes` (Array of Identity + Permission changes) | Updates participant ACLs on remote sync nodes. |
| `SpaceParticipantRemove` | `spaceId`, `identities` | Revokes sync permissions for specified peer identity and purges remote node access keys. |
| `SpaceParticipantsAddList` | `spaceId`, `identities`, `permissions` | Batch adds peer identities to space sync access list. |
| `SpaceChangeOwnership` | `spaceId`, `newOwnerIdentity` | Re-keys space master ACL on remote sync nodes to new owner identity. |

---

### 3.3 File Asset Sync & Storage Offloading

Encrypted media files, attachments, and images are synchronized across storage nodes using chunked file transfer pipelines.

| Route / Command | Payload Parameters | Description & Expected Server Action |
| :--- | :--- | :--- |
| `FileUpload` | `spaceId`, `url`, `localPath`, `type`, `details`, `preloadFileId`, `preloadOnly`, `imageKind`, `createdInContext`, `createdInContextRef` | Encrypts local file asset, splits into chunks, and streams to remote storage nodes. |
| `FileDownload` | `objectId`, `path` | Queries remote storage nodes for encrypted file chunks, downloads, decrypts, and saves to target path. |
| `FileListOffload` | `onlyIds`, `includeNotPinned` | Clears local cached binary files while keeping encrypted metadata intact on remote server. |
| `FileSetAutoDownload` | `enabled`, `wifiOnly` | Configures auto-fetch policies for remote media assets. |
| `FileAutoDownloadSetLimit` | `sizeLimitMebibytes` | Sets threshold size for automatically fetching remote files. |
| `FileReconcile` | `{}` | Re-indexes remote vs local file inventory, identifying missing chunks or sync drift. |

---

### 3.4 Live Search, Subscription & Real-Time Sync Streams

To maintain live state synchronization across multiple client instances and remote nodes, the backend uses subscription queries and push event streams.

| Route / Command | Payload Parameters | Description & Expected Server Action |
| :--- | :--- | :--- |
| `ObjectSearchSubscribe` | `spaceId`, `subId`, `filters`, `sorts`, `offset`, `limit`, `keys`, `source`, `afterId`, `beforeId`, `noDepSubscription`, `collectionId` | Opens live subscription stream. Remote server pushes state deltas whenever matching objects are modified anywhere in the space. |
| `ObjectCrossSpaceSearchSubscribe` | `subId`, `filters`, `sorts`, `keys`, `source`, `noDepSubscription`, `collectionId` | Multi-space live query subscription stream across synced spaces. |
| `ObjectGroupsSubscribe` | `spaceId`, `subId`, `relationKey`, `filters`, `source`, `collectionId` | Subscribes to live updates on grouped dataview layout trees (e.g. Kanban/Board views). |
| `ObjectSubscribeIds` | `spaceId`, `subId`, `ids`, `keys`, `noDepSubscription` | Subscribes to explicit document ID updates. |
| `ObjectSearchUnsubscribe` | `subIds` | Closes active subscription streams on remote sync server. |

---

## 4. Public Web Publishing Specification

Anytype allows users to publish encrypted local documents/pages to the **Public Web** or **IPFS / Any-Sync Gateway** with public human-readable URIs.

---

### 4.1 Site Formation Architecture: Local vs Cloud Pipeline

A common question when architecture planning is: **Where is the web site formed (Local or Cloud)?**

In Anytype's local-first architecture, site formation is a **hybrid two-stage pipeline (Local Compile -> Cloud Push)**:

1. **Local Formation Phase (Client / Local Backend):**
   - Documents in Anytype are local-first and zero-knowledge encrypted on the user's device.
   - When the user triggers `PublishingCreate`, the **local backend/client** performs the site generation:
     - Decrypts the local document blocks, relations, and media assets.
     - Compiles the block hierarchy into standard web-renderable HTML, CSS, JavaScript bundles, and JSON metadata.
     - Resolves internal page-links and references into public URI web paths.
2. **Cloud Deployment Phase (Publishing Gateway Node):**
   - The compiled static site bundle and assets are pushed via `PublishingCreate` to the **Remote Cloud Gateway / IPFS Node**.
   - The Cloud Gateway hosts the static web pages, manages public SSL certificates, binds custom domain names / subdomains (e.g., `https://anytype.page/<uri>`), and handles public HTTP traffic for web visitors.

> **Summary:** The site bundle is **generated locally** on the user's device (to preserve zero-knowledge encryption until explicitly published) and then **pushed to the cloud gateway** for hosting and web distribution.

---

### 4.2 Publishing RPC Command Catalog

| Route / Command | Payload Parameters | Description & Expected Server Action |
| :--- | :--- | :--- |
| `PublishingCreate` | `spaceId`, `objectId`, `uri`, `joinSpace` | Decrypts, compiles, and uploads object snapshot to public web publishing gateway / IPFS node and maps human-readable `uri`. |
| `PublishingRemove` | `spaceId`, `objectId` | Unpublishes object from web gateway and revokes public URI mapping. |
| `PublishingList` | `spaceId` | Returns catalog of all published objects and URIs for a space. |
| `PublishingResolveUri` | `uri` | Resolves public URI slug (e.g. `my-page`) to internal `spaceId` and `objectId`. |
| `PublishingGetStatus` | `spaceId`, `objectId` | Returns publishing sync state (e.g. Pending, Published, Sync Failed, Outdated). |

---

### 4.3 Web Publishing Gateway Pipeline

When a user executes `PublishingCreate`:
1. **Document Bundling:** The local backend extracts the target document's block hierarchy, images, custom types, and relations.
2. **HTML / Asset Rendering:** Page content is compiled locally into web-standard HTML/CSS/JSON bundles or static website assets.
3. **Gateway Deployment:** The bundle is uploaded to the publishing gateway node (e.g. `https://anytype.page/<uri>` or IPFS CID).
4. **Subdomain / Custom URI Routing:** The gateway maintains a reverse lookup index mapping public URIs to active document version hashes.

---

### 4.4 Page Types & Block-to-Static HTML Conversion Examples

Anytype supports multiple Object Types (e.g., **Standard Page**, **Note / Task List**, **Bookmarks / Gallery**, **Dataview / Database**). The compiler converts native block trees into semantic HTML static pages.

#### Example 1: Standard Document Page (Headings, Text, Code, Callouts)

##### Native Anytype Block Model (Input JSON):
```json
{
  "id": "block_root",
  "children": [
    {
      "id": "block_1",
      "type": "text",
      "style": "h1",
      "text": "Welcome to My Documentation Page"
    },
    {
      "id": "block_2",
      "type": "text",
      "style": "paragraph",
      "text": "This is a local-first page published as a static website."
    },
    {
      "id": "block_3",
      "type": "callout",
      "text": "Pro-tip: All links and media assets are resolved during static export.",
      "fields": { "iconEmoji": "💡", "backgroundColor": "amber" }
    }
  ]
}
```

##### Compiled Static Page (Output HTML):
```html
<article class="anytype-page" data-page-id="block_root">
  <h1 class="block-h1">Welcome to My Documentation Page</h1>
  <p class="block-paragraph">This is a local-first page published as a static website.</p>
  <aside class="block-callout bg-amber">
    <span class="callout-icon">💡</span>
    <div class="callout-content">Pro-tip: All links and media assets are resolved during static export.</div>
  </aside>
</article>
```

---

#### Example 2: Task List / Checklist Page

##### Native Anytype Block Model (Input JSON):
```json
{
  "id": "task_root",
  "children": [
    { "id": "t1", "type": "text", "style": "checkbox", "text": "Draft system API routes", "checked": true },
    { "id": "t2", "type": "text", "style": "checkbox", "text": "Publish website to remote gateway", "checked": false }
  ]
}
```

##### Compiled Static Page (Output HTML):
```html
<ul class="anytype-task-list">
  <li class="task-item is-completed">
    <input type="checkbox" checked disabled />
    <span class="task-text">Draft system API routes</span>
  </li>
  <li class="task-item">
    <input type="checkbox" disabled />
    <span class="task-text">Publish website to remote gateway</span>
  </li>
</ul>
```

---

#### Example 3: Dataview / Database Table Page

##### Native Anytype Block Model (Input JSON):
```json
{
  "id": "dataview_block_1",
  "type": "dataview",
  "fields": { "layout": "table" },
  "rows": [
    { "id": "row_1", "title": "Project Alpha", "status": "In Progress", "assignee": "Alex" },
    { "id": "row_2", "title": "Project Beta", "status": "Completed", "assignee": "Sarah" }
  ]
}
```

##### Compiled Static Page (Output HTML):
```html
<div class="anytype-dataview-table-wrapper">
  <table class="anytype-dataview-table">
    <thead>
      <tr>
        <th>Name</th>
        <th>Status</th>
        <th>Assignee</th>
      </tr>
    </thead>
    <tbody>
      <tr>
        <td><a href="/project-alpha">Project Alpha</a></td>
        <td><span class="tag tag-blue">In Progress</span></td>
        <td>Alex</td>
      </tr>
      <tr>
        <td><a href="/project-beta">Project Beta</a></td>
        <td><span class="tag tag-green">Completed</span></td>
        <td>Sarah</td>
      </tr>
    </tbody>
  </table>
</div>
```

---

## 5. Event Stream Payload Contracts for Sync & Publishing

When sync or publishing operations run, the backend emits server-sent push events on the active event stream (`listenEvents`).

### Key Event Types for Remote Sync & Publishing:
1. **`SyncStatus`**: Emits sync node network connection state, pending upload/download queue length, and sync progress.
2. **`Progress`**: Emits percentage completion for large media uploads, space join operations, or publishing bundle exports.
3. **`ObjectView`**: Pushed when a remote peer updates an open document or relation schema.
4. **`BlockAdd` / `BlockRemove` / `BlockSetFields`**: Pushed during real-time co-authoring synchronization when remote edits arrive.

---

## 6. Implementation Roadmap for a Remote Sync & Publishing Backend

If building a custom remote sync server or web publishing gateway:

1. **Step 1: Identity & ACL Management**
   - Implement key exchange, space access verification (`SpaceJoin`, `SpaceInviteView`), and user identity ACL checks.
2. **Step 2: Sync Delta Engine**
   - Implement storage for encrypted block CRDT / version trees and delta exchange streams.
3. **Step 3: Encrypted File Storage Node**
   - Build S3/MinIO or IPFS chunk storage pipeline (`FileUpload`, `FileDownload`).
4. **Step 4: Web Publishing Gateway**
   - Build static page exporter and reverse proxy service for `PublishingCreate` and `PublishingResolveUri`.

---
