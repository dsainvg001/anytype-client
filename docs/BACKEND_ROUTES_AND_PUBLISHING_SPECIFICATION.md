# Anytype Backend API Routes, Sync & Publishing Master Specification

## 1. Executive Summary & Architectural Overview

This document serves as the single complete specification for building an alternative backend system targeting the Anytype client (`anytype-ts`).

### 1.1 Architectural Comparison
- **Existing Production Architecture (`anytype-heart`):**
  - Local Go binary (`anytypeHelper`) running on localhost.
  - Protobuf over gRPC-Web binary framing (`application/grpc-web+proto`) for RPC commands.
  - Base64 HTTP event stream (`listenEvents`) for real-time pushed updates.
  - Client-side zero-knowledge encryption with CRDT block trees over `any-sync` network protocol.

- **Requirements for an Alternative Backend (REST / GraphQL / WebSockets):**
  - **RPC Commands:** Endpoint routes for all ~120+ commands across 18 functional domains.
  - **Real-time Push Transport:** WebSockets (`ws://` / `wss://`) or Server-Sent Events (SSE) to push block, chat, and sync state mutations.
  - **Dynamic Schema Storage:** Support protobuf `Struct` and `Value` dynamic key-value storage (e.g., PostgreSQL `jsonb` or SQLite `JSON1`).

---

## 2. Complete Backend RPC Command Catalog (18 Domains)

Below is the exhaustive catalog of all backend RPC commands supported by `src/ts/lib/api/command.ts`.

---

### Domain 1: Application & System Initialization
- `InitialSetParameters(platform, version, workDir, logLevel, doNotSendLogs, doNotSaveLogs)`
- `AppShutdown()`
- `AppGetVersion()`
- `AppSetDeviceState(deviceState)`
- `ProcessCancel(id)`
- `LinkPreview(url)`

### Domain 2: Wallet, Vault & Session Management
- `WalletCreate(rootPath)`
- `WalletRecover(rootPath, mnemonic)`
- `WalletConvert(mnemonic, entropy)`
- `WalletCreateSession(mnemonic, appKey, token)`
- `WalletCloseSession(token)`

### Domain 3: Account & Identity Management
- `AccountCreate(name, avatarPath, storePath, icon, mode, networkConfigPath, jsonApiListenAddr, enableMembershipV2)`
- `AccountRecover()`
- `AccountSelect(id, path, mode, networkConfigPath, preferredSpaceId)`
- `AccountPreloadRemainingSpaces()`
- `AccountMigrate(id, path)`
- `AccountMigrateCancel(id)`
- `AccountStop(removeData)`
- `AccountDelete()`
- `AccountRevertDeletion()`
- `AccountRecoverFromLegacyExport(path, rootPath, icon)`
- `AccountLocalLinkNewChallenge(appName)`
- `AccountLocalLinkSolveChallenge(challengeId, answer)`
- `AccountLocalLinkListApps()`
- `AccountLocalLinkCreateApp(app)`
- `AccountLocalLinkRevokeApp(appHash)`

### Domain 4: Workspaces & Spaces Management
- `WorkspaceCreate(details, usecase)`
- `WorkspaceOpen(spaceId)`
- `WorkspaceObjectAdd(spaceId, objectId)`
- `WorkspaceObjectListRemove(objectIds)`
- `WorkspaceSetInfo(spaceId, details)`
- `WorkspaceSetHomepage(spaceId, homepage)`
- `SpaceDelete(spaceId)`
- `SpaceSetOrder(spaceViewId, spaceViewOrder)`
- `SpaceUnsetOrder(spaceViewId)`

### Domain 5: File & Storage System
- `FileDrop(contextId, dropTargetId, position, localFilePaths, style, spaceId)`
- `FileUpload(spaceId, url, localPath, type, details, preloadFileId, preloadOnly, imageKind, createdInContext, createdInContextRef)`
- `FileDownload(objectId, path)`
- `FileListOffload(onlyIds, includeNotPinned)`
- `FileNodeUsage()`
- `FileReconcile()`
- `FileDiscardPreload(fileId)`
- `FileSetAutoDownload(enabled, wifiOnly)`
- `FileAutoDownloadSetLimit(sizeLimitMebibytes)`

### Domain 6: Navigation & Document Hierarchy
- `NavigationGetObjectInfoWithLinks(objectId)`

### Domain 7: Block Engine & Document Editing
- `BlockCreate(contextId, targetId, position, block)`
- `BlockReplace(contextId, blockId, block)`
- `BlockSetFields(contextId, blockId, fields)`
- `BlockMerge(contextId, firstBlockId, secondBlockId)`
- `BlockSplit(contextId, blockId, range, style, mode)`
- `BlockSetCarriage(contextId, blockId, range)`
- `BlockCopy(contextId, blocks, selectedTextRange, selectedTextRangeLastBlock)`
- `BlockCut(contextId, blocks, selectedTextRange, selectedTextRangeLastBlock)`
- `BlockPaste(contextId, focusedBlockId, selectedTextRange, isPartOfBlock, selectedBlockIds, textSlot, htmlSlot, anySlot, fileSlot, url)`
- `BlockListMoveToExistingObject(contextId, targetContextId, blockIds, dropTargetId, position)`
- `BlockListConvertToObjects(contextId, blockIds, objectTypeUniqueKey, templateId, block)`
- `BlockListDuplicate(contextId, targetContextId, blockIds, targetId, position)`
- `BlockListTurnInto(contextId, blockIds, style)`
- `BlockListDelete(contextId, blockIds)`
- `BlockListSetBackgroundColor(contextId, blockIds, color)`
- `BlockListSetAlign(contextId, blockIds, align)`
- `BlockListSetVerticalAlign(contextId, blockIds, verticalAlign)`
- Text Blocks: `BlockTextSetText`, `BlockTextSetChecked`, `BlockTextSetIcon`, `BlockTextListSetColor`, `BlockTextListSetMark`, `BlockTextListSetStyle`, `BlockTextListClearStyle`, `BlockTextListClearContent`.
- Divider & Latex: `BlockDivListSetStyle`, `BlockLatexSetText`.
- Links & Embeds: `BlockLinkCreateWithObject`, `BlockLinkListSetAppearance`, `BlockBookmarkFetch`, `BlockBookmarkCreateAndFetch`, `BlockPreview`.
- Tables: `BlockTableCreate`, `BlockTableExpand`, `BlockTableSort`, `BlockTableRowCreate`, `BlockTableRowDuplicate`, `BlockTableRowListFill`, `BlockTableRowListClean`, `BlockTableRowSetHeader`, `BlockTableColumnCreate`, `BlockTableColumnDelete`, `BlockTableColumnMove`, `BlockTableColumnDuplicate`, `BlockTableColumnListFill`.
- File Blocks: `BlockUpload`, `BlockFileCreateAndUpload`, `BlockFileListSetStyle`, `BlockFileSetTargetObjectId`.
- Widgets: `BlockWidgetSetTargetId`, `BlockWidgetSetLayout`, `BlockWidgetSetLimit`, `BlockWidgetSetViewId`, `BlockCreateWidget`.

### Domain 8: Dataviews, Filters & Sorts
- `BlockDataviewViewCreate(contextId, blockId, view, source)`
- `BlockDataviewViewUpdate(contextId, blockId, viewId, view)`
- `BlockDataviewViewDelete(contextId, blockId, viewId)`
- `BlockDataviewViewSetPosition(contextId, blockId, viewId, position)`
- `BlockDataviewViewSetActive(contextId, blockId, viewId)`
- `BlockDataviewFilterAdd`, `BlockDataviewFilterRemove`, `BlockDataviewFilterReplace`, `BlockDataviewFilterSort`
- `BlockDataviewSortAdd`, `BlockDataviewSortRemove`, `BlockDataviewSortReplace`, `BlockDataviewSortSort`
- `BlockDataviewViewRelationRemove`, `BlockDataviewViewRelationReplace`, `BlockDataviewViewRelationSort`
- `BlockDataviewGroupOrderUpdate`, `BlockDataviewObjectOrderUpdate`
- `BlockDataviewRelationSet`, `BlockDataviewRelationAdd`, `BlockDataviewRelationDelete`
- `BlockDataviewSetSource`

### Domain 9: Objects, Types & Relations CRUD
- `ObjectCreate(details, internalFlags, templateId, spaceId, objectTypeUniqueKey)`
- `ObjectCreateSet(source, details, templateId, spaceId)`
- `ObjectCreateFromUrl(details, spaceId, objectTypeUniqueKey, url, addPageContent, templateId)`
- `ObjectCreateBookmark(details, spaceId, templateId)`
- `ObjectCreateObjectType(details, internalFlags, spaceId)`
- `ObjectCreateRelation(details, spaceId)`
- `ObjectCreateRelationOption(details, spaceId)`
- `RelationListRemoveOption(optionIds, checkInObjects)`
- `RelationOptionSetOrder(spaceId, relationKey, relationOptionOrder)`
- `ObjectOpen(objectId, traceId, spaceId)`
- `ObjectShow(objectId, traceId, spaceId)`
- `ObjectClose(objectId, spaceId)`
- `ObjectUndo(contextId)` / `ObjectRedo(contextId)`
- `ObjectSetObjectType(contextId, objectTypeUniqueKey)`
- `ObjectSetSource(contextId, source)`
- `ObjectListSetDetails(objectIds, details)`
- `ObjectListModifyDetailValues(objectIds, operations)`
- `ObjectDuplicate(contextId)`
- `ObjectApplyTemplate(contextId, templateId)`
- `ObjectToSet(contextId, source)`
- `ObjectToCollection(contextId)`
- `ObjectCollectionAdd(contextId, objectIds)`
- `ObjectCollectionRemove(contextId, objectIds)`
- `ObjectCollectionSort(contextId, objectIds)`
- `ObjectListDuplicate(objectIds)`, `ObjectListDelete(objectIds)`
- `ObjectListSetIsArchived(objectIds, isArchived, skipCascade)`
- `ObjectListSetObjectType(objectIds, objectTypeUniqueKey)`
- `ObjectListExport(spaceId, path, objectIds, format, zip, includeNested, includeFiles, includeArchived, isJson)`

### Domain 10: Import & Data Ingestion
- `ObjectImport(spaceId, snapshots, updateExistingObjects, type, mode, noProgress, isMigration, isNewSpace, ...params)`
- `ObjectImportNotionValidateToken(token)`
- `ObjectImportUseCase(spaceId, useCase)`
- `ObjectImportExperience(spaceId, url, title, isNewSpace, isAi)`

### Domain 11: Search, Subscription & Real-Time Sync
- `ObjectSearch(spaceId, filters, sorts, fullText, offset, limit, keys)`
- `ObjectSearchWithMeta(spaceId, filters, sorts, fullText, offset, limit, keys)`
- `ObjectSearchSubscribe(spaceId, subId, filters, sorts, offset, limit, keys, source, afterId, beforeId, noDepSubscription, collectionId)`
- `ObjectCrossSpaceSearchSubscribe(subId, filters, sorts, keys, source, noDepSubscription, collectionId)`
- `ObjectGroupsSubscribe(spaceId, subId, relationKey, filters, source, collectionId)`
- `ObjectSubscribeIds(spaceId, subId, ids, keys, noDepSubscription)`
- `ObjectSearchUnsubscribe(subIds)`
- `ObjectGraph(spaceId, filters, limit, objectTypeFilter, keys, collectionId, setSource, includeTypeEdges)`

### Domain 12: History, Version Control & Audit
- `HistoryGetVersions(objectId, lastVersionId, limit)`
- `HistoryShowVersion(objectId, versionId)`
- `HistorySetVersion(objectId, versionId)`
- `HistoryDiffVersions(objectId, spaceId, currentVersion, previousVersion)`
- `ObjectCleanupSuggestions(spaceId, keys)`
- `ObjectCleanupSuggestionIgnore(objectIds, ignored)`
- `ObjectDeletionAudit(spaceId, keys, offset, limit)`

### Domain 13: Chat, Messaging & Discussions
- `ObjectChatAdd(objectId)`
- `ObjectAddDiscussion(objectId)`
- `ChatAddMessage(chatObjectId, message)`
- `ChatEditMessageContent(chatObjectId, messageId, editedMessage)`
- `ChatToggleMessageReaction(chatObjectId, messageId, emoji)`
- `ChatDeleteMessage(chatObjectId, messageId)`
- `ChatGetMessages(chatObjectId, beforeOrderId, afterOrderId, limit, includeBoundary)`
- `ChatGetMessagesByIds(chatObjectId, messageIds)`
- `ChatReadMessages(chatObjectId, beforeOrderId, afterOrderId, lastStateId, type)`
- `ChatUnreadMessages(chatObjectId, afterOrderId)`
- `ChatReadReactions(chatObjectId, orderId)`
- `ChatReadAll()`
- `ChatSubscribeLastMessages(chatObjectId, limit, subId)`
- `ChatSubscribeToMessagePreviews(subId)`
- `ChatUnsubscribe(chatObjectId, subId)`
- `ChatSearch(spaceId, chatId, fullText, offset, limit, sorts)`
- `ChatSetPinnedMessages(chatObjectId, messageIds, pinned)`
- `ChatGetPinnedMessages(chatObjectId)`

### Domain 14: Space Sharing, Collaboration & Permissions
- `SpaceInviteGenerate(spaceId, inviteType, permissions, shareWithinSpace)`
- `SpaceInviteChange(spaceId, permissions)`
- `SpaceInviteView(inviteCid, inviteFileKey)`
- `SpaceInviteRevoke(spaceId)`
- `SpaceInviteGetCurrent(spaceId)`
- `SpaceMakeShareable(spaceId)`
- `SpaceStopSharing(spaceId)`
- `SpaceJoin(networkId, spaceId, inviteCid, inviteFileKey)`
- `SpaceJoinCancel(spaceId)`
- `SpaceRequestApprove(spaceId, identity, permissions)`
- `SpaceRequestDecline(spaceId, identity)`
- `SpaceParticipantPermissionsChange(spaceId, changes)`
- `SpaceParticipantRemove(spaceId, identities)`
- `SpaceParticipantsAddList(spaceId, identities, permissions)`
- `SpaceChangeOwnership(spaceId, newOwnerIdentity)`

### Domain 15: Public Web Publishing
- `PublishingCreate(spaceId, objectId, uri, joinSpace)`
- `PublishingRemove(spaceId, objectId)`
- `PublishingList(spaceId)`
- `PublishingResolveUri(uri)`
- `PublishingGetStatus(spaceId, objectId)`

### Domain 16: Notifications & Preferences
- `PushNotificationSetSpaceMode(spaceId, mode)`
- `PushNotificationSetForceModeIds(spaceId, chatIds, mode)`
- `PushNotificationResetIds(spaceId, chatIds)`
- `NotificationList(includeRead, limit)`
- `NotificationReply(ids, actionType)`

### Domain 17: External Integrations & Memberships
- `UnsplashSearch(query, limit)`
- `UnsplashDownload(spaceId, pictureId, createdInContext, createdInContextRef)`
- `GalleryDownloadIndex()`, `GalleryDownloadManifest(url)`
- `MembershipCodeGetInfo(code)`, `MembershipCodeRedeem(code, name)`
- `MembershipV2GetPortalLink()`, `MembershipV2CartUpdate()`, `MembershipV2GetStatus()`, `MembershipV2GetProducts()`, `MembershipV2AnyNameIsValid()`, `MembershipV2AnyNameAllocate()`, `MembershipV2SubscribeToUpdates()`

### Domain 18: Diagnostics & Debugging
- `DebugTree(treeId, path, unanonymized)`
- `DebugExportLocalstore(path, docIds)`
- `DebugSpaceSummary(spaceId)`
- `DebugStackGoroutines(path)`
- `DebugStat()`
- `DebugNetCheck(clientYml)`
- `DebugExportLog(path)`, `DebugExportReport(dir, full)`, `DebugCleanupReport(ts)`

---

## 3. Site Formation Architecture: Local Compile vs Cloud Gateway Pipeline

When publishing a document to the web (`PublishingCreate`):

1. **Local Compile Phase (Client Device):**
   - Documents are zero-knowledge encrypted on local storage.
   - When the publishing function is executed, the **local exporter function** decrypts document blocks, compiles the block hierarchy into semantic HTML/CSS/JS bundles, and resolves internal page references to public URI paths.
2. **Cloud Gateway Phase (Remote Gateway / IPFS):**
   - The compiled static site bundle is pushed to the **Remote Publishing Gateway / IPFS node**.
   - The Gateway serves public HTTP requests, manages SSL certificates, and maps public URIs (e.g. `https://anytype.page/<uri>`).

---

### 3.1 Image & Media Asset Handling Pipeline

When a page containing embedded images or media files is published:

1. **Local Asset Decryption:**
   - In local storage, images exist as encrypted binary file blocks or chunks (`FileUpload` storage model).
   - During site generation, the local publisher function decrypts the binary image data into standard JPEG/PNG/WebP format.
2. **Public Gateway Media Transfer:**
   - The decrypted image files are uploaded alongside the site bundle to the public Gateway storage bucket or IPFS media node (`/assets/img_<fileId>.<ext>`).
3. **URL Rewriting & HTML Rendering:**
   - Internal local references (`anytype://file/<id>`) are rewritten to public CDN URLs (e.g., `https://pub.anytype.io/assets/img_<fileId>.png`) or relative bundle paths (`./assets/img_<fileId>.png`).
   - The HTML compiler converts image blocks to:
     ```html
     <figure class="block-image-wrapper">
       <img src="https://pub.anytype.io/assets/img_123.png" alt="Caption" loading="lazy" />
       <figcaption class="image-caption">Caption text</figcaption>
     </figure>
     ```

---

## 4. 10 Page/Block Types & Their Static HTML Counterparts

Below are **10 concrete examples** showing the input native Anytype block JSON model alongside its corresponding compiled static HTML page output when published.

---

### Example 1: Standard Document Page (Heading + Text)

#### Input Native Anytype Block JSON:
```json
{
  "id": "doc_root",
  "children": [
    { "id": "b1", "type": "text", "style": "h1", "text": "Architecture Overview" },
    { "id": "b2", "type": "text", "style": "paragraph", "text": "Anytype is a local-first knowledge management system." }
  ]
}
```

#### Compiled Static HTML Counterpart:
```html
<article class="anytype-page" data-page-id="doc_root">
  <h1 class="block-h1">Architecture Overview</h1>
  <p class="block-paragraph">Anytype is a local-first knowledge management system.</p>
</article>
```

---

### Example 2: Checklist / Task List Page

#### Input Native Anytype Block JSON:
```json
{
  "id": "task_root",
  "children": [
    { "id": "t1", "type": "text", "style": "checkbox", "text": "Setup gRPC server", "checked": true },
    { "id": "t2", "type": "text", "style": "checkbox", "text": "Deploy publishing gateway", "checked": false }
  ]
}
```

#### Compiled Static HTML Counterpart:
```html
<ul class="anytype-task-list">
  <li class="task-item is-completed">
    <input type="checkbox" checked disabled />
    <span class="task-text">Setup gRPC server</span>
  </li>
  <li class="task-item">
    <input type="checkbox" disabled />
    <span class="task-text">Deploy publishing gateway</span>
  </li>
</ul>
```

---

### Example 3: Callout / Warning Card Page

#### Input Native Anytype Block JSON:
```json
{
  "id": "callout_root",
  "children": [
    {
      "id": "c1",
      "type": "callout",
      "text": "Security Warning: Keep your seed recovery phrase offline.",
      "fields": { "iconEmoji": "⚠️", "backgroundColor": "red" }
    }
  ]
}
```

#### Compiled Static HTML Counterpart:
```html
<aside class="block-callout bg-red">
  <span class="callout-icon">⚠️</span>
  <div class="callout-content">Security Warning: Keep your seed recovery phrase offline.</div>
</aside>
```

---

### Example 4: Code Block Page

#### Input Native Anytype Block JSON:
```json
{
  "id": "code_root",
  "children": [
    {
      "id": "code1",
      "type": "code",
      "text": "const sync = new AnySyncClient();\nawait sync.connect();",
      "fields": { "language": "typescript" }
    }
  ]
}
```

#### Compiled Static HTML Counterpart:
```html
<pre class="block-code-wrapper"><code class="language-typescript">const sync = new AnySyncClient();
await sync.connect();</code></pre>
```

---

### Example 5: Image & Media Page

#### Input Native Anytype Block JSON:
```json
{
  "id": "media_root",
  "children": [
    {
      "id": "img1",
      "type": "image",
      "fields": { "url": "https://pub.anytype.io/assets/diagram.png", "caption": "Network Diagram" }
    }
  ]
}
```

#### Compiled Static HTML Counterpart:
```html
<figure class="block-image-wrapper">
  <img src="https://pub.anytype.io/assets/diagram.png" alt="Network Diagram" loading="lazy" />
  <figcaption class="image-caption">Network Diagram</figcaption>
</figure>
```

---

### Example 6: Web Bookmark / Link Embed Page

#### Input Native Anytype Block JSON:
```json
{
  "id": "bookmark_root",
  "children": [
    {
      "id": "bm1",
      "type": "bookmark",
      "fields": {
        "url": "https://anytype.io",
        "title": "Anytype Official Site",
        "description": "Local-first knowledge OS.",
        "icon": "https://anytype.io/favicon.ico"
      }
    }
  ]
}
```

#### Compiled Static HTML Counterpart:
```html
<a href="https://anytype.io" target="_blank" rel="noopener noreferrer" class="block-bookmark-card">
  <div class="bookmark-info">
    <div class="bookmark-title"><img src="https://anytype.io/favicon.ico" class="favicon" /> Anytype Official Site</div>
    <div class="bookmark-desc">Local-first knowledge OS.</div>
  </div>
</a>
```

---

### Example 7: Dataview Table Database Page

#### Input Native Anytype Block JSON:
```json
{
  "id": "table_root",
  "children": [
    {
      "id": "dv1",
      "type": "dataview",
      "fields": { "layout": "table" },
      "rows": [
        { "id": "r1", "name": "Feature A", "status": "Done" },
        { "id": "r2", "name": "Feature B", "status": "Planned" }
      ]
    }
  ]
}
```

#### Compiled Static HTML Counterpart:
```html
<div class="dataview-wrapper">
  <table class="dataview-table">
    <thead>
      <tr><th>Name</th><th>Status</th></tr>
    </thead>
    <tbody>
      <tr><td>Feature A</td><td><span class="badge badge-done">Done</span></td></tr>
      <tr><td>Feature B</td><td><span class="badge badge-planned">Planned</span></td></tr>
    </tbody>
  </table>
</div>
```

---

### Example 8: Kanban Board Page

#### Input Native Anytype Block JSON:
```json
{
  "id": "kanban_root",
  "children": [
    {
      "id": "kb1",
      "type": "dataview",
      "fields": { "layout": "board", "groupBy": "status" },
      "groups": [
        { "title": "To Do", "cards": [{ "title": "Setup CI/CD" }] },
        { "title": "Done", "cards": [{ "title": "Write Docs" }] }
      ]
    }
  ]
}
```

#### Compiled Static HTML Counterpart:
```html
<div class="kanban-board">
  <div class="kanban-column">
    <h3 class="column-title">To Do</h3>
    <div class="kanban-card">Setup CI/CD</div>
  </div>
  <div class="kanban-column">
    <h3 class="column-title">Done</h3>
    <div class="kanban-card">Write Docs</div>
  </div>
</div>
```

---

### Example 9: LaTeX Math Formula Page

#### Input Native Anytype Block JSON:
```json
{
  "id": "latex_root",
  "children": [
    {
      "id": "lx1",
      "type": "latex",
      "text": "E = mc^2"
    }
  ]
}
```

#### Compiled Static HTML Counterpart:
```html
<div class="block-latex-wrapper" data-expr="E = mc^2">
  <span class="katex-display"><span class="katex"><math><semantics><mrow><mi>E</mi><mo>=</mo><mi>m</mi><msup><mi>c</mi><mn>2</mn></msup></mrow></semantics></math></span></span>
</div>
```

---

### Example 10: Collection Container Grid Page

#### Input Native Anytype Block JSON:
```json
{
  "id": "collection_root",
  "children": [
    {
      "id": "col1",
      "type": "collection",
      "items": [
        { "id": "p1", "title": "Design Specs", "icon": "📐" },
        { "id": "p2", "title": "API Reference", "icon": "⚡" }
      ]
    }
  ]
}
```

#### Compiled Static HTML Counterpart:
```html
<div class="collection-grid">
  <a href="/design-specs" class="collection-card">
    <span class="card-icon">📐</span>
    <span class="card-title">Design Specs</span>
  </a>
  <a href="/api-reference" class="collection-card">
    <span class="card-icon">⚡</span>
    <span class="card-title">API Reference</span>
  </a>
</div>
```

---
