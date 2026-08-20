# Anytype Backend API Route Specification & Architectural Report

## 1. Overview & Architectural Context

This document serves as a complete functional and API specification for any backend implementation targeting the Anytype application frontend. Currently, Anytype Desktop / Web connects to a local Go middleware binary (`anytype-heart`) using a gRPC / RPC dispatcher architecture over binary gRPC-Web (`application/grpc-web+proto`) for unary RPCs and text/base64 HTTP event streaming for real-time pushed updates.

If you are developing a new backend in a separate repository using a different architecture (e.g., REST, GraphQL, WebSocket, or gRPC microservices), this document outlines:
1. **The Communication Paradigm & Data Transfer Requirements**
2. **Comprehensive Domain Command Catalog (All ~120+ Backend Routes/RPC Operations)**
3. **Real-time Event Streaming & Subscription Architecture**
4. **Data Models, Protobuf Coercion, and Payload Specifications**
5. **Architectural Recommendations for a Modern Alternative Backend**

---

## 2. Communication Paradigm & Backend Protocols

### Current Architecture (`anytype-heart` + Electron/Browser)
- **Protocol:** gRPC-Web over HTTP/1.1 or HTTP/2.
- **RPC Command Dispatch:** Request-response requests dispatched via `dispatcher.request(commandName, payload, callback)`.
- **Event Streaming:** Persistent event stream initiated via `listenEvents`. The backend continuously pushes state mutation events (e.g., block changes, subscription updates, sync progress, file upload states, chat messages).
- **Serialization:** Google Protobuf (`.proto`) with custom `Struct` and `Value` JSON-like dynamic payload structures for flexible property/relation storage.

### Designing an Alternative Architecture (e.g., REST / WebSocket / GraphQL)
If you build a new backend architecture (e.g., Node.js/Rust/Go microservices with REST/WebSocket or GraphQL):
- **RPC / Endpoints:** Each command listed below translates to an API endpoint (`POST /api/v1/<Domain>/<Action>`) or GraphQL Mutation/Query.
- **Real-time Engine:** WebSockets (`ws://` / `wss://`) or Server-Sent Events (SSE) should replace the gRPC event stream to handle live block updates, chat message streams, and workspace sync events.

---

## 3. Comprehensive Domain Route & Command Catalog

Below is the complete reference of all backend RPC routes organized into **18 functional domains**.

---

### Domain 1: Application & System Initialization

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `InitialSetParameters` | `platform`, `version`, `workdir`, `logLevel`, `doNotSendLogs`, `doNotSaveLogs` | Initializes system environment paths, logging settings, and platform config. |
| `AppShutdown` | `{}` | Gracefully stops backend processes, flushes databases, and closes storage locks. |
| `AppGetVersion` | `{}` | Returns current backend version, commit hash, and build metadata. |
| `AppSetDeviceState` | `deviceState` (Enum: Active, Inactive, Background) | Notifies backend of window focus/blur or device state for power saving. |
| `ProcessCancel` | `id` | Cancels a running background operation (e.g. export, import, heavy sync). |
| `LinkPreview` | `url` | Fetches OpenGraph metadata, title, favicon, and description for a web URL. |

---

### Domain 2: Wallet, Vault & Session Management

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `WalletCreate` | `rootPath` | Generates a new identity seed/mnemonic and creates storage at `rootPath`. |
| `WalletRecover` | `rootPath`, `mnemonic` | Restores account/wallet seed from a 12/24 word secret phrase. |
| `WalletConvert` | `mnemonic`, `entropy` | Converts legacy recovery phrases or raw entropy to modern identity keys. |
| `WalletCreateSession` | `mnemonic` (optional), `appKey` (optional), `token` (optional) | Authenticates session and returns an active access token / encryption keys. |
| `WalletCloseSession` | `token` | Invalidates session keys and locks local encrypted vault. |

---

### Domain 3: Account & Identity Management

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `AccountCreate` | `name`, `avatarLocalPath`, `storePath`, `icon`, `networkMode`, `networkCustomConfigFilePath`, `jsonApiListenAddr`, `enableMembershipV2` | Creates new user profile, sets up network sync node connections, and initializes local store. |
| `AccountRecover` | `{}` | Re-scans local store to recover missing account profiles. |
| `AccountSelect` | `id`, `rootPath`, `networkMode`, `networkCustomConfigFilePath`, `jsonApiListenAddr`, `enableMembershipV2`, `preferredSpaceId` | Switches active user profile, loading specified workspace and network config. |
| `AccountPreloadRemainingSpaces` | `{}` | Asynchronously loads secondary/background spaces in multi-space setup. |
| `AccountMigrate` | `id`, `rootPath` | Performs schema/database migrations for an account store. |
| `AccountMigrateCancel` | `id` | Aborts ongoing database migration. |
| `AccountStop` | `removeData` (boolean) | Halts active account session, optionally purging local encrypted data. |
| `AccountDelete` | `{}` | Flags account for deletion and schedules local and remote node purge. |
| `AccountRevertDeletion` | `{}` | Cancels pending account deletion. |
| `AccountRecoverFromLegacyExport` | `path`, `rootPath`, `icon` | Restores account data from legacy `.zip` / `.anytype` backup files. |

#### Local Link / API Token App Integrations:
| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `AccountLocalLinkNewChallenge` | `appName` | Generates auth challenge for third-party client connection. |
| `AccountLocalLinkSolveChallenge` | `challengeId`, `answer` | Verifies solved challenge and authorizes application key. |
| `AccountLocalLinkListApps` | `{}` | Lists all authorized external applications and tokens. |
| `AccountLocalLinkCreateApp` | `app` (AppInfo struct) | Registers new application permissions. |
| `AccountLocalLinkRevokeApp` | `appHash` | Revokes access for specific app hash. |

---

### Domain 4: Workspaces & Spaces Management

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `WorkspaceCreate` | `details` (Struct), `useCase` (Enum) | Creates a new isolated space or workspace container. |
| `WorkspaceOpen` | `spaceId` | Sets current active space context for operations. |
| `WorkspaceObjectAdd` | `spaceId`, `objectId` | Links an existing object into a space sidebar / root index. |
| `WorkspaceObjectListRemove` | `objectIds` | Unlinks objects from space root level. |
| `WorkspaceSetInfo` | `spaceId`, `details` (Struct) | Updates space metadata (name, icon, description). |
| `WorkspaceSetHomepage` | `spaceId`, `homepage` (objectId) | Designates specific object as space homepage. |
| `SpaceDelete` | `spaceId` | Deletes space and all local/peer synced space records. |
| `SpaceSetOrder` | `spaceViewId`, `spaceViewOrder` | Sets custom ordering of spaces in user navigation bar. |
| `SpaceUnsetOrder` | `spaceViewId` | Resets space view ordering to default. |

---

### Domain 5: File & Storage System

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `FileDrop` | `contextId`, `dropTargetId`, `position`, `localFilePaths`, `style`, `spaceId` | Processes drag-and-drop files into document block elements. |
| `FileUpload` | `spaceId`, `url`, `localPath`, `type`, `details`, `preloadFileId`, `preloadOnly`, `imageKind`, `createdInContext`, `createdInContextRef` | Encrypts and uploads file asset to local storage and peer storage nodes. |
| `FileDownload` | `objectId`, `path` | Decrypts and exports file asset to disk. |
| `FileListOffload` | `onlyIds`, `includeNotPinned` | Frees local disk space by clearing local cache for synced files. |
| `FileNodeUsage` | `{}` | Queries total disk usage across local files, blocks, and databases. |
| `FileReconcile` | `{}` | Re-indexes file assets and verifies cryptographic checksums. |
| `FileDiscardPreload` | `fileId` | Cancels preloaded file buffer. |
| `FileSetAutoDownload` | `enabled`, `wifiOnly` | Configures sync settings for media auto-download. |
| `FileAutoDownloadSetLimit` | `sizeLimitMebibytes` | Sets file size threshold for automatic peer downloading. |

---

### Domain 6: Navigation & Document Hierarchy

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `NavigationGetObjectInfoWithLinks` | `objectId` | Returns object details along with incoming backlink and outgoing link graphs. |

---

### Domain 7: Block Engine & Document Editing

The block engine forms the core of Anytype's content model.

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `BlockCreate` | `contextId`, `targetId`, `position`, `block` | Inserts a new content block (Text, Header, Image, Table, Dataview, etc.). |
| `BlockReplace` | `contextId`, `blockId`, `block` | Replaces block type and payload. |
| `BlockSetFields` | `contextId`, `blockId`, `fields` (Struct) | Updates key-value attributes on a block. |
| `BlockMerge` | `contextId`, `firstBlockId`, `secondBlockId` | Merges two adjacent text/content blocks together. |
| `BlockSplit` | `contextId`, `blockId`, `range`, `style`, `mode` | Splits a block into two at the cursor text range. |
| `BlockSetCarriage` | `contextId`, `blockId`, `range` | Updates remote/peer text cursor location. |
| `BlockCopy` | `contextId`, `blocks`, `selectedTextRange`, `selectedTextRangeLastBlock` | Serializes block selections to clipboard data model. |
| `BlockCut` | `contextId`, `blocks`, `selectedTextRange`, `selectedTextRangeLastBlock` | Copies blocks and removes them from context. |
| `BlockPaste` | `contextId`, `focusedBlockId`, `selectedTextRange`, `isPartOfBlock`, `selectedBlockIds`, `textSlot`, `htmlSlot`, `anySlot`, `fileSlot`, `url` | Ingests clipboard HTML/Markdown/Anytype format into native blocks. |
| `BlockListMoveToExistingObject` | `contextId`, `targetContextId`, `blockIds`, `dropTargetId`, `position` | Relocates blocks between different documents/pages. |
| `BlockListConvertToObjects` | `contextId`, `blockIds`, `objectTypeUniqueKey`, `templateId`, `block` | Converts selected blocks into standalone Objects/Pages. |
| `BlockListDuplicate` | `contextId`, `targetContextId`, `blockIds`, `targetId`, `position` | Clones block subtrees. |
| `BlockListTurnInto` | `contextId`, `blockIds`, `style` | Converts block style (e.g. Paragraph → Heading 1, Bullet List). |
| `BlockListDelete` | `contextId`, `blockIds` | Deletes list of blocks from context tree. |
| `BlockListSetBackgroundColor` | `contextId`, `blockIds`, `color` | Sets background highlight color for block selection. |
| `BlockListSetAlign` | `contextId`, `blockIds`, `align` (Enum: Left, Center, Right) | Sets horizontal alignment for blocks. |
| `BlockListSetVerticalAlign` | `contextId`, `blockIds`, `verticalAlign` | Sets vertical alignment for layout/table cells. |

#### Specific Block Sub-Types:
- **Text Blocks:** `BlockTextSetText`, `BlockTextSetChecked`, `BlockTextSetIcon`, `BlockTextListSetColor`, `BlockTextListSetMark`, `BlockTextListSetStyle`, `BlockTextListClearStyle`, `BlockTextListClearContent`.
- **Divider & Layout:** `BlockDivListSetStyle`.
- **LaTeX Math:** `BlockLatexSetText`.
- **Link & Embedded Objects:** `BlockLinkCreateWithObject`, `BlockLinkListSetAppearance`.
- **Bookmarks & Embeds:** `BlockBookmarkFetch`, `BlockBookmarkCreateAndFetch`, `BlockPreview`.
- **Table Blocks:** `BlockTableCreate`, `BlockTableExpand`, `BlockTableSort`, `BlockTableRowCreate`, `BlockTableRowDuplicate`, `BlockTableRowListFill`, `BlockTableRowListClean`, `BlockTableRowSetHeader`, `BlockTableColumnCreate`, `BlockTableColumnDelete`, `BlockTableColumnMove`, `BlockTableColumnDuplicate`, `BlockTableColumnListFill`.
- **File & Media Blocks:** `BlockUpload`, `BlockFileCreateAndUpload`, `BlockFileListSetStyle`, `BlockFileSetTargetObjectId`.
- **Widgets:** `BlockWidgetSetTargetId`, `BlockWidgetSetLayout`, `BlockWidgetSetLimit`, `BlockWidgetSetViewId`, `BlockCreateWidget`.

---

### Domain  domain 8: Dataviews, Filters, Sorts & Relations

Anytype dataviews power database grids, kanban boards, galleries, calendars, and graph views.

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `BlockDataviewViewCreate` | `contextId`, `blockId`, `view`, `source` | Creates new database view (Table, Board, Gallery, Calendar). |
| `BlockDataviewViewUpdate` | `contextId`, `blockId`, `viewId`, `view` | Modifies view settings (shown relations, column widths). |
| `BlockDataviewViewDelete` | `contextId`, `blockId`, `viewId` | Removes a view tab. |
| `BlockDataviewViewSetPosition` | `contextId`, `blockId`, `viewId`, `position` | Reorders view tabs. |
| `BlockDataviewViewSetActive` | `contextId`, `blockId`, `viewId` | Sets current visible view tab. |
| `BlockDataviewFilterAdd` | `contextId`, `blockId`, `viewId`, `filter` | Adds query filter rule. |
| `BlockDataviewFilterRemove` | `contextId`, `blockId`, `viewId`, `ids` | Removes query filter rule. |
| `BlockDataviewFilterReplace` | `contextId`, `blockId`, `viewId`, `id`, `filter` | Updates existing query filter rule. |
| `BlockDataviewFilterSort` | `contextId`, `blockId`, `viewId`, `ids` | Reorders filter execution order. |
| `BlockDataviewSortAdd` | `contextId`, `blockId`, `viewId`, `sort` | Adds sorting criteria. |
| `BlockDataviewSortRemove` | `contextId`, `blockId`, `viewId`, `ids` | Removes sorting criteria. |
| `BlockDataviewSortReplace` | `contextId`, `blockId`, `viewId`, `id`, `sort` | Updates sorting rule. |
| `BlockDataviewSortSort` | `contextId`, `blockId`, `viewId`, `ids` | Reorders sort precedence. |
| `BlockDataviewViewRelationRemove` | `contextId`, `blockId`, `viewId`, `relationKeys` | Hides relation columns in view. |
| `BlockDataviewViewRelationReplace` | `contextId`, `blockId`, `viewId`, `relationKey`, `relation` | Configures column properties. |
| `BlockDataviewViewRelationSort` | `contextId`, `blockId`, `viewId`, `relationKeys` | Reorders column display order. |
| `BlockDataviewGroupOrderUpdate` | `contextId`, `blockId`, `groupOrder` | Reorders kanban board columns or groups. |
| `BlockDataviewObjectOrderUpdate` | `contextId`, `blockId`, `objectOrders` | Reorders rows/cards manually. |
| `BlockDataviewRelationSet` / `Add` / `Delete` | `contextId`, `blockId`, `relationKeys` | Manages relations present on dataview block. |
| `BlockDataviewSetSource` | `contextId`, `blockId`, `sources` | Configures object query sources (e.g. Types, Sets). |
| `BlockDataviewCreateFromExistingObject` | `contextId`, `blockId`, `targetObjectId` | Links dataview to existing Collection/Set data model. |

---

### Domain 9: Objects, Types & Relations CRUD

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `ObjectCreate` | `details` (Struct), `internalFlags`, `templateId`, `spaceId`, `objectTypeUniqueKey` | Creates new page/object instance. |
| `ObjectCreateSet` | `source`, `details`, `templateId`, `spaceId` | Creates a new Set object. |
| `ObjectCreateFromUrl` | `details`, `spaceId`, `objectTypeUniqueKey`, `url`, `addPageContent`, `templateId` | Web-clipper creation route. |
| `ObjectCreateBookmark` | `details`, `spaceId`, `templateId` | Creates web bookmark object. |
| `ObjectCreateObjectType` | `details`, `internalFlags`, `spaceId` | Defines a new custom Object Type schema. |
| `ObjectCreateRelation` | `details`, `spaceId` | Defines a new custom Relation / Property schema. |
| `ObjectCreateRelationOption` | `details`, `spaceId` | Creates selectable Tag / Option for select relations. |
| `RelationListRemoveOption` | `optionIds`, `checkInObjects` | Deletes tag options from schema and objects. |
| `RelationOptionSetOrder` | `spaceId`, `relationKey`, `relationOptionOrder` | Sets tag option order. |
| `ObjectOpen` | `objectId`, `traceId`, `spaceId` | Opens object for editing, creates session state and event sub. |
| `ObjectShow` | `objectId`, `traceId`, `spaceId` | Fetches object view for side peek or preview. |
| `ObjectClose` | `objectId`, `spaceId` | Terminates active editing view session. |
| `ObjectUndo` / `ObjectRedo` | `contextId` | Undoes or redoes local edit operations. |
| `ObjectSetObjectType` | `contextId`, `objectTypeUniqueKey` | Changes type schema of existing object. |
| `ObjectSetSource` | `contextId`, `source` | Modifies set query sources. |
| `ObjectListSetDetails` | `objectIds`, `details` | Sets batch property/relation key-values. |
| `ObjectListModifyDetailValues` | `objectIds`, `operations` (add/set/remove) | Fine-grained delta modification of object details. |
| `ObjectDuplicate` | `contextId` | Clones an object. |
| `ObjectApplyTemplate` | `contextId`, `templateId` | Applies page layout template to object. |
| `ObjectToSet` | `contextId`, `source` | Converts standard object into a Set query. |
| `ObjectToCollection` | `contextId` | Converts object into a Collection container. |
| `ObjectCollectionAdd` / `Remove` / `Sort` | `contextId`, `objectIds` | Manages explicit list items in a Collection. |
| `ObjectListDuplicate` / `ObjectListDelete` | `objectIds` | Batch duplication or deletion of objects. |
| `ObjectListSetIsArchived` | `objectIds`, `isArchived`, `skipCascade` | Moves objects to/from Archive / Trash. |
| `ObjectListSetObjectType` | `objectIds`, `objectTypeUniqueKey` | Batch type change. |
| `ObjectListExport` | `spaceId`, `path`, `objectIds`, `format`, `zip`, `includeNested`, `includeFiles`, `includeArchived`, `isJson` | Exports objects to Markdown, HTML, JSON, or Protobuf. |

#### Object Type & Schema Administration:
- `ObjectTypeRelationAdd`, `ObjectTypeRelationRemove`, `ObjectTypeListConflictingRelations`, `ObjectTypeResolveLayoutConflicts`, `ObjectTypeSetOrder`.

---

### Domain 10: Import & Data Ingestion

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `ObjectImport` | `spaceId`, `snapshots`, `updateExistingObjects`, `type` (Notion, MD, Obsidian, HTML, TXT, CSV, Protobuf), `mode`, `noProgress`, `isMigration`, `isNewSpace`, plus type-specific params | Imports external documents, folders, or databases into Anytype schema. |
| `ObjectImportNotionValidateToken` | `token` | Tests Notion API integration key. |
| `ObjectImportUseCase` | `spaceId`, `useCase` | Ingests starter templates for specific use-case choices. |
| `ObjectImportExperience` | `spaceId`, `url`, `title`, `isNewSpace`, `isAi` | Ingests experience galleries or community packages. |

---

### Domain 11: Search, Subscription & Real-Time Sync

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `ObjectSearch` | `spaceId`, `filters`, `sorts`, `fullText`, `offset`, `limit`, `keys` | Synchronous search query. |
| `ObjectSearchWithMeta` | `spaceId`, `filters`, `sorts`, `fullText`, `offset`, `limit`, `keys` | Synchronous search query with extra metadata and total counts. |
| `ObjectSearchSubscribe` | `spaceId`, `subId`, `filters`, `sorts`, `offset`, `limit`, `keys`, `source`, `afterId`, `beforeId`, `noDepSubscription`, `collectionId` | Live query subscription. Backend streams additions, updates, and removals as live state changes. |
| `ObjectCrossSpaceSearchSubscribe` | `subId`, `filters`, `sorts`, `keys`, `source`, `noDepSubscription`, `collectionId` | Cross-space query subscription. |
| `ObjectGroupsSubscribe` | `spaceId`, `subId`, `relationKey`, `filters`, `source`, `collectionId` | Subscribes to grouped results (e.g. Kanban columns). |
| `ObjectSubscribeIds` | `spaceId`, `subId`, `ids`, `keys`, `noDepSubscription` | Subscribes to specific object ID list changes. |
| `ObjectSearchUnsubscribe` | `subIds` | Cancels live subscriptions. |
| `ObjectGraph` | `spaceId`, `filters`, `limit`, `objectTypeFilter`, `keys`, `collectionId`, `setSource`, `includeTypeEdges` | Generates node graph topology (nodes + links) for visual graph rendering. |

---

### Domain 12: History, Version Control & Audit

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `HistoryGetVersions` | `objectId`, `lastVersionId`, `limit` | Returns version commit timeline for an object. |
| `HistoryShowVersion` | `objectId`, `versionId` | Retrieves read-only snapshot of an object at historical version. |
| `HistorySetVersion` | `objectId`, `versionId` | Reverts object to selected past version commit. |
| `HistoryDiffVersions` | `objectId`, `spaceId`, `currentVersion`, `previousVersion` | Computes delta diff between two document revisions. |
| `ObjectCleanupSuggestions` | `spaceId`, `keys` | Identifies orphaned objects for space maintenance. |
| `ObjectCleanupSuggestionIgnore` | `objectIds`, `ignored` | Ignores/unignores cleanup suggestions. |
| `ObjectDeletionAudit` | `spaceId`, `keys`, `offset`, `limit` | Audit log listing recently deleted objects, types, and properties. |

---

### Domain 13: Chat, Messaging & Discussions

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `ObjectChatAdd` | `objectId` | Initializes chat channel on page/object. |
| `ObjectAddDiscussion` | `objectId` | Creates inline discussion thread. |
| `ChatAddMessage` | `chatObjectId`, `message` (ChatMessage struct) | Posts new message to chat thread. |
| `ChatEditMessageContent` | `chatObjectId`, `messageId`, `editedMessage` | Edits existing chat message. |
| `ChatToggleMessageReaction` | `chatObjectId`, `messageId`, `emoji` | Toggles emoji reaction on message. |
| `ChatDeleteMessage` | `chatObjectId`, `messageId` | Deletes message. |
| `ChatGetMessages` | `chatObjectId`, `beforeOrderId`, `afterOrderId`, `limit`, `includeBoundary` | Paginated message fetching. |
| `ChatGetMessagesByIds` | `chatObjectId`, `messageIds` | Fetches specific messages. |
| `ChatReadMessages` | `chatObjectId`, `beforeOrderId`, `afterOrderId`, `lastStateId`, `type` | Updates read receipt cursor. |
| `ChatUnreadMessages` | `chatObjectId`, `afterOrderId` | Marks messages unread. |
| `ChatReadReactions` | `chatObjectId`, `orderId` | Clears reaction unread counter. |
| `ChatReadAll` | `{}` | Batch marks all messages read across threads. |
| `ChatSubscribeLastMessages` | `chatObjectId`, `limit`, `subId` | Live stream for channel messages. |
| `ChatSubscribeToMessagePreviews` | `subId` | Live stream for chat channel list previews. |
| `ChatUnsubscribe` | `chatObjectId`, `subId` | Unsubscribes from chat live stream. |
| `ChatSearch` | `spaceId`, `chatId`, `fullText`, `offset`, `limit`, `sorts` | Search within chat threads. |
| `ChatSetPinnedMessages` / `GetPinnedMessages` | `chatObjectId`, `messageIds`, `pinned` | Manages pinned channel messages. |

---

### Domain 14: Space Sharing, Collaboration & Permissions

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `SpaceInviteGenerate` | `spaceId`, `inviteType`, `permissions`, `shareWithinSpace` | Generates peer-to-peer or server space invitation credentials. |
| `SpaceInviteChange` | `spaceId`, `permissions` | Modifies space invite permissions. |
| `SpaceInviteView` | `inviteCid`, `inviteFileKey` | Inspects invitation code prior to joining. |
| `SpaceInviteRevoke` | `spaceId` | Revokes active invite links. |
| `SpaceInviteGetCurrent` | `spaceId` | Returns current active invite ticket. |
| `SpaceStopSharing` | `spaceId` | Cuts remote peer sync and unshares space. |
| `SpaceMakeShareable` | `spaceId` | Converts local space into shared space node. |
| `SpaceJoin` | `networkId`, `spaceId`, `inviteCid`, `inviteFileKey` | Connects to remote peers and syncs space data. |
| `SpaceJoinCancel` | `spaceId` | Aborts pending space join request. |
| `SpaceRequestApprove` / `Decline` | `spaceId`, `identity`, `permissions` | Manages participant entry requests. |
| `SpaceParticipantPermissionsChange` | `spaceId`, `changes` | Adjusts participant roles (Owner, Writer, Reader). |
| `SpaceParticipantRemove` | `spaceId`, `identities` | Ejects participant from space. |
| `SpaceParticipantsAddList` | `spaceId`, `identities`, `permissions` | Batch adds participants. |
| `SpaceChangeOwnership` | `spaceId`, `newOwnerIdentity` | Transfers space ownership key. |

---

### Domain 15: Publishing & Public Web Hosting

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `PublishingCreate` | `spaceId`, `objectId`, `uri`, `joinSpace` | Publishes object to public web / IPFS domain. |
| `PublishingRemove` | `spaceId`, `objectId` | Unpublishes object from public web. |
| `PublishingList` | `spaceId` | Lists all published documents in space. |
| `PublishingResolveUri` | `uri` | Resolves public URI to object ID. |
| `PublishingGetStatus` | `spaceId`, `objectId` | Checks publishing sync status. |

---

### Domain 16: Push Notifications & Account Preferences

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `PushNotificationSetSpaceMode` | `spaceId`, `mode` (Enum: Mute, All, Mentions) | Sets notification rules for space. |
| `PushNotificationSetForceModeIds` | `spaceId`, `chatIds`, `mode` | Sets notification overrides for specific channels. |
| `PushNotificationResetIds` | `spaceId`, `chatIds` | Resets channel notification settings to space defaults. |
| `NotificationList` | `includeRead`, `limit` | Returns notification activity inbox. |
| `NotificationReply` | `ids`, `actionType` | Marks notification read or executes quick action. |

---

### Domain 17: External Integrations & Services (Unsplash, Gallery, Memberships)

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `UnsplashSearch` | `query`, `limit` | Queries Unsplash photo API for cover images. |
| `UnsplashDownload` | `spaceId`, `pictureId`, `createdInContext`, `createdInContextRef` | Ingests selected Unsplash image into space media store. |
| `GalleryDownloadIndex` / `DownloadManifest` | `url` | Browses template and icon gallery catalog. |
| `MembershipCodeGetInfo` / `Redeem` | `code`, `name` | Validates and redeems plan coupon codes. |
| `MembershipV2GetPortalLink` / `CartUpdate` / `GetStatus` / `GetProducts` / `AnyNameIsValid` / `AnyNameAllocate` / `SubscribeToUpdates` | Various | Handles billing, custom Any-Name registration, and account tiers. |

---

### Domain 18: Diagnostics, Debugging & Storage Tools

| Route / Command Name | Parameters / Input Payload | Description & Expected Action |
| :--- | :--- | :--- |
| `DebugTree` | `treeId`, `path`, `unanonymized` | Exports raw CRDT / block tree structure for analysis. |
| `DebugExportLocalstore` | `path`, `docIds` | Dumps internal database state to JSON/binary. |
| `DebugSpaceSummary` | `spaceId` | Returns diagnostic metrics (block count, relation count, storage size). |
| `DebugStackGoroutines` | `path` | Dumps backend thread / runtime stack trace. |
| `DebugStat` | `{}` | Returns CPU, RAM, and database metrics. |
| `DebugNetCheck` | `clientYml` | Verifies P2P network connectivity and port forwarding. |
| `DebugExportLog` / `DebugExportReport` / `DebugCleanupReport` | `dir`, `full`, `ts` | Diagnostic reporting tools. |

---

## 4. Real-time Event Streaming Architecture

The backend must maintain a bi-directional or server-push channel to update the frontend state seamlessly.

### Event Stream Payload Categories
The backend emits event objects containing `{ type, data }` which the frontend dispatcher (`dispatcher.ts`) consumes:

1. **`BlockSetChildrenIds` / `BlockAdd` / `BlockRemove` / `BlockSetFields`**: Live block tree mutations (triggered when collaborating or performing undo/redo).
2. **`ObjectView`**: Pushed whenever object metadata or blocks are re-indexed.
3. **`SubscriptionAdd` / `SubscriptionPosition` / `SubscriptionRemove`**: Incremental updates for active search or dataview queries.
4. **`ChatMessageAdd` / `ChatMessageEdit` / `ChatMessageDelete`**: Real-time chat messages.
5. **`SyncStatus` / `Progress`**: Real-time progress updates for file uploads, workspace downloads, or imports.

---

## 5. Blueprint & Recommendations for a New Alternative Backend

If you are writing a new backend in another repository (e.g. Node.js/TypeScript, Rust, Go, Python, or Elixir) with a different architecture (such as PostgreSQL/SQLite + WebSockets/REST or GraphQL):

1. **Storage Layer Recommendation:**
   - Use an append-only event-sourcing or CRDT model (or relational schema with strong block nesting models like SQLite/PostgreSQL) to handle block trees (`BlockCreate`, `BlockReplace`, `BlockSplit`).
2. **Real-time Engine:**
   - Implement WebSockets (`ws://`) or SSE (`/api/v1/events`) to stream state mutation events directly into MobX stores on the frontend.
3. **Schema Flexibilty (`Struct` / `Value`):**
   - Object detail properties and block fields use flexible key-value dynamic maps. PostgreSQL `jsonb` or SQLite `JSON1` are ideal for storing `details` and relation values.
4. **Gradual Implementation Strategy:**
   - **Phase 1:** Core Authentication, Account & Workspace management (`AccountSelect`, `WorkspaceOpen`).
   - **Phase 2:** Object & Document CRUD (`ObjectCreate`, `ObjectOpen`, `BlockCreate`, `BlockTextSetText`).
   - **Phase 3:** Dataview & Search Engine (`ObjectSearchSubscribe`, `BlockDataviewViewCreate`).
   - **Phase 4:** Chat, File Handling & Collaboration (`FileUpload`, `SpaceJoin`, `ChatAddMessage`).

---
