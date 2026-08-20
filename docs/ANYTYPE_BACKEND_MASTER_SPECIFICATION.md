# Anytype Master Backend API, Synchronization & Publishing Specification

## 1. Executive Summary & Architectural Overview

This document provides a comprehensive, unified master specification for any backend service aiming to serve as a compatible drop-in replacement or alternative backend for the Anytype Desktop/Web client (`anytype-ts`).

### 1.1 Existing Architecture vs. New Alternative Architecture
- **Existing Production Architecture (`anytype-heart`):**
  - **Runtime:** Go binary running locally (`anytypeHelper`).
  - **Protocol:** gRPC-Web over HTTP/1.1 or HTTP/2 using binary framing (`application/grpc-web+proto`) for unary RPC calls and base64 HTTP event streaming (`listenEvents`) for real-time pushed updates.
  - **Data Engine:** Client-side zero-knowledge encryption with CRDT block trees over `any-sync` network protocol.

- **Requirements for an Alternative Backend (REST / GraphQL / WebSocket / Microservices):**
  - **Endpoint Compatibility:** Must handle all ~120+ RPC commands listed across 18 functional domains.
  - **Real-Time Push Transport:** Replace base64 HTTP event streams with WebSockets (`ws://` / `wss://`) or Server-Sent Events (SSE).
  - **Dynamic Schema Storage:** Support protobuf `Struct` and `Value` dynamic key-value encoding (e.g. PostgreSQL `jsonb` or SQLite `JSON1`).

---

## 2. Dynamic Data Serialization (`Struct` & `Value` Model)

Anytype uses dynamic key-value structures for document properties, relation attributes, and block fields.

### 2.1 Coercion & Wire Rules
- `undefined` values must be coerced to `null` on encoding.
- `Decode` operations preserve native Primitive types (Strings, Numbers, Booleans, Arrays, and Nested Objects).

---

## 3. Exhaustive Command Catalog Across 18 Functional Domains

Below is the complete catalog of all backend RPC commands supported by `src/ts/lib/api/command.ts`.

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

## 4. Real-time Event Stream State Machine

The backend pushes real-time events over the active event stream (`listenEvents`).

### Key Push Events:
1. **`BlockSetChildrenIds` / `BlockAdd` / `BlockRemove` / `BlockSetFields`**: Live block tree updates.
2. **`ObjectView`**: Object metadata or block tree re-indexed event.
3. **`SubscriptionAdd` / `SubscriptionPosition` / `SubscriptionRemove`**: Incremental updates for active search or dataview queries.
4. **`ChatMessageAdd` / `ChatMessageEdit` / `ChatMessageDelete`**: Chat stream updates.
5. **`SyncStatus` / `Progress`**: Real-time progress updates for file transfers, imports, and background P2P sync.

---

## 5. Public Web Publishing Pipeline: Local Compile vs Cloud Gateway

1. **Local Compilation Phase:** Client/local backend decrypts local block CRDT trees and compiles them into static HTML/CSS/JSON bundles.
2. **Cloud Gateway Deployment Phase:** Bundle is uploaded via `PublishingCreate` to the remote publishing gateway or IPFS node for hosting on public URLs.

---
