# Anytype Backend API Routes & Commands Specification

## 1. Overview & Architectural Context

This specification document outlines all backend API routes, endpoints, and RPC commands required for any alternative backend implementation targeting the Anytype frontend client (`anytype-ts`).

The frontend dispatches gRPC-Web unary calls and listens to base64 event streams (`listenEvents`). An alternative backend implementation (REST, GraphQL, microservices, or WebSockets) must support the payload contracts and behavior of these commands.

---

## 2. Complete Catalog of Backend RPC Commands (18 Domains)

Below is the complete reference of all ~120+ backend RPC commands exported in `src/ts/lib/api/command.ts`.

---

### Domain 1: Application & System Initialization
- `InitialSetParameters(platform, version, workDir, logLevel, doNotSendLogs, doNotSaveLogs)` - Sets system environment paths, logging rules, and platform metadata.
- `AppShutdown()` - Gracefully stops backend services and flushes local storage locks.
- `AppGetVersion()` - Returns current backend version and build metadata.
- `AppSetDeviceState(deviceState)` - Notifies backend of window focus/blur or device power state.
- `ProcessCancel(id)` - Cancels background operations (e.g. export/import).
- `LinkPreview(url)` - Fetches OpenGraph metadata, title, favicon, and description for a web URL.

### Domain 2: Wallet, Vault & Session Management
- `WalletCreate(rootPath)` - Generates identity seed/mnemonic and creates storage at `rootPath`.
- `WalletRecover(rootPath, mnemonic)` - Restores account/wallet seed from recovery phrase.
- `WalletConvert(mnemonic, entropy)` - Converts legacy recovery phrases or raw entropy to identity keys.
- `WalletCreateSession(mnemonic, appKey, token)` - Authenticates session and returns access token / vault encryption keys.
- `WalletCloseSession(token)` - Locks local encrypted vault and clears active session keys.

### Domain 3: Account & Identity Management
- `AccountCreate(name, avatarPath, storePath, icon, mode, networkConfigPath, jsonApiListenAddr, enableMembershipV2)` - Creates new user profile and initializes P2P node connections.
- `AccountRecover()` - Scans local store to recover missing profile metadata.
- `AccountSelect(id, path, mode, networkConfigPath, preferredSpaceId)` - Switches active user profile.
- `AccountPreloadRemainingSpaces()` - Asynchronously preloads background spaces.
- `AccountMigrate(id, path)` - Performs schema/database migrations on account store.
- `AccountMigrateCancel(id)` - Aborts ongoing store migration.
- `AccountStop(removeData)` - Halts active account session, optionally purging data.
- `AccountDelete()` - Flags account for deletion on local and remote sync nodes.
- `AccountRevertDeletion()` - Cancels pending deletion.
- `AccountRecoverFromLegacyExport(path, rootPath, icon)` - Restores account data from backup zip files.
- `AccountLocalLinkNewChallenge(appName)` - Generates auth challenge for external API app connection.
- `AccountLocalLinkSolveChallenge(challengeId, answer)` - Verifies solved challenge and authorizes application key.
- `AccountLocalLinkListApps()` - Lists all authorized external applications.
- `AccountLocalLinkCreateApp(app)` - Registers new API app permissions.
- `AccountLocalLinkRevokeApp(appHash)` - Revokes API access for an application hash.

### Domain 4: Workspaces & Spaces Management
- `WorkspaceCreate(details, usecase)` - Creates isolated space or workspace container.
- `WorkspaceOpen(spaceId)` - Sets current active space context.
- `WorkspaceObjectAdd(spaceId, objectId)` - Links object into space sidebar index.
- `WorkspaceObjectListRemove(objectIds)` - Unlinks objects from space root level.
- `WorkspaceSetInfo(spaceId, details)` - Updates space metadata (name, icon, description).
- `WorkspaceSetHomepage(spaceId, homepage)` - Sets space homepage object.
- `SpaceDelete(spaceId)` - Deletes space and local/synced space records.
- `SpaceSetOrder(spaceViewId, spaceViewOrder)` - Reorders spaces in user navigation bar.
- `SpaceUnsetOrder(spaceViewId)` - Resets space ordering.

### Domain 5: File & Storage System
- `FileDrop(contextId, dropTargetId, position, localFilePaths, style, spaceId)` - Processes drag-and-drop files into document block elements.
- `FileUpload(spaceId, url, localPath, type, details, preloadFileId, preloadOnly, imageKind, createdInContext, createdInContextRef)` - Encrypts and uploads file asset to local store and peer storage nodes.
- `FileDownload(objectId, path)` - Decrypts and exports file asset to disk.
- `FileListOffload(onlyIds, includeNotPinned)` - Clears local cached binary files while keeping metadata.
- `FileNodeUsage()` - Queries disk usage across files, blocks, and databases.
- `FileReconcile()` - Re-indexes file assets and verifies checksums.
- `FileDiscardPreload(fileId)` - Cancels preloaded file buffer.
- `FileSetAutoDownload(enabled, wifiOnly)` - Configures media auto-download policies.
- `FileAutoDownloadSetLimit(sizeLimitMebibytes)` - Sets size threshold for automatic peer downloading.

### Domain 6: Navigation & Document Hierarchy
- `NavigationGetObjectInfoWithLinks(objectId)` - Returns object info, backlinks, and outgoing link graphs.

### Domain 7: Block Engine & Document Editing
- `BlockCreate(contextId, targetId, position, block)` - Inserts new content block.
- `BlockReplace(contextId, blockId, block)` - Replaces block type and payload.
- `BlockSetFields(contextId, blockId, fields)` - Updates key-value attributes on a block.
- `BlockMerge(contextId, firstBlockId, secondBlockId)` - Merges adjacent text blocks.
- `BlockSplit(contextId, blockId, range, style, mode)` - Splits block at text cursor range.
- `BlockSetCarriage(contextId, blockId, range)` - Updates remote cursor position.
- `BlockCopy(contextId, blocks, selectedTextRange, selectedTextRangeLastBlock)` - Serializes blocks to clipboard model.
- `BlockCut(contextId, blocks, selectedTextRange, selectedTextRangeLastBlock)` - Copies blocks and removes from document.
- `BlockPaste(contextId, focusedBlockId, selectedTextRange, isPartOfBlock, selectedBlockIds, textSlot, htmlSlot, anySlot, fileSlot, url)` - Ingests clipboard data into native blocks.
- `BlockListMoveToExistingObject(contextId, targetContextId, blockIds, dropTargetId, position)` - Relocates blocks between pages.
- `BlockListConvertToObjects(contextId, blockIds, objectTypeUniqueKey, templateId, block)` - Converts blocks into standalone Objects/Pages.
- `BlockListDuplicate(contextId, targetContextId, blockIds, targetId, position)` - Clones block subtrees.
- `BlockListTurnInto(contextId, blockIds, style)` - Converts block style (e.g. Paragraph → Heading 1).
- `BlockListDelete(contextId, blockIds)` - Deletes blocks from context tree.
- `BlockListSetBackgroundColor(contextId, blockIds, color)` - Sets background highlight color.
- `BlockListSetAlign(contextId, blockIds, align)` - Sets horizontal alignment.
- `BlockListSetVerticalAlign(contextId, blockIds, verticalAlign)` - Sets vertical alignment.
- Text Blocks: `BlockTextSetText`, `BlockTextSetChecked`, `BlockTextSetIcon`, `BlockTextListSetColor`, `BlockTextListSetMark`, `BlockTextListSetStyle`, `BlockTextListClearStyle`, `BlockTextListClearContent`.
- Divider & Latex: `BlockDivListSetStyle`, `BlockLatexSetText`.
- Links & Embeds: `BlockLinkCreateWithObject`, `BlockLinkListSetAppearance`, `BlockBookmarkFetch`, `BlockBookmarkCreateAndFetch`, `BlockPreview`.
- Tables: `BlockTableCreate`, `BlockTableExpand`, `BlockTableSort`, `BlockTableRowCreate`, `BlockTableRowDuplicate`, `BlockTableRowListFill`, `BlockTableRowListClean`, `BlockTableRowSetHeader`, `BlockTableColumnCreate`, `BlockTableColumnDelete`, `BlockTableColumnMove`, `BlockTableColumnDuplicate`, `BlockTableColumnListFill`.
- File Blocks: `BlockUpload`, `BlockFileCreateAndUpload`, `BlockFileListSetStyle`, `BlockFileSetTargetObjectId`.
- Widgets: `BlockWidgetSetTargetId`, `BlockWidgetSetLayout`, `BlockWidgetSetLimit`, `BlockWidgetSetViewId`, `BlockCreateWidget`.

### Domain 8: Dataviews, Filters & Sorts
- `BlockDataviewViewCreate(contextId, blockId, view, source)` - Creates database view (Table, Board, Gallery, Calendar).
- `BlockDataviewViewUpdate(contextId, blockId, viewId, view)` - Modifies view settings.
- `BlockDataviewViewDelete(contextId, blockId, viewId)` - Removes view tab.
- `BlockDataviewViewSetPosition(contextId, blockId, viewId, position)` - Reorders view tabs.
- `BlockDataviewViewSetActive(contextId, blockId, viewId)` - Sets visible view tab.
- `BlockDataviewFilterAdd`, `BlockDataviewFilterRemove`, `BlockDataviewFilterReplace`, `BlockDataviewFilterSort` - Manages query filter rules.
- `BlockDataviewSortAdd`, `BlockDataviewSortRemove`, `BlockDataviewSortReplace`, `BlockDataviewSortSort` - Manages sorting criteria.
- `BlockDataviewViewRelationRemove`, `BlockDataviewViewRelationReplace`, `BlockDataviewViewRelationSort` - Configures column display properties.
- `BlockDataviewGroupOrderUpdate`, `BlockDataviewObjectOrderUpdate` - Reorders board columns or manual row orders.
- `BlockDataviewRelationSet`, `BlockDataviewRelationAdd`, `BlockDataviewRelationDelete` - Manages relations present on dataview block.
- `BlockDataviewSetSource` - Sets query sources (e.g. Types, Sets).

### Domain 9: Objects, Types & Relations CRUD
- `ObjectCreate(details, internalFlags, templateId, spaceId, objectTypeUniqueKey)` - Creates new page/object.
- `ObjectCreateSet(source, details, templateId, spaceId)` - Creates a Set query object.
- `ObjectCreateFromUrl(details, spaceId, objectTypeUniqueKey, url, addPageContent, templateId)` - Web-clipper creation route.
- `ObjectCreateBookmark(details, spaceId, templateId)` - Creates web bookmark object.
- `ObjectCreateObjectType(details, internalFlags, spaceId)` - Defines custom Object Type schema.
- `ObjectCreateRelation(details, spaceId)` - Defines custom Relation / Property schema.
- `ObjectCreateRelationOption(details, spaceId)` - Creates selectable option for select relations.
- `RelationListRemoveOption(optionIds, checkInObjects)` - Removes tag option from schema and objects.
- `RelationOptionSetOrder(spaceId, relationKey, relationOptionOrder)` - Sets tag option display order.
- `ObjectOpen(objectId, traceId, spaceId)` - Opens object for editing, creates session state and event sub.
- `ObjectShow(objectId, traceId, spaceId)` - Fetches object view for side peek or preview.
- `ObjectClose(objectId, spaceId)` - Terminates active editing session.
- `ObjectUndo(contextId)` / `ObjectRedo(contextId)` - Local undo/redo operations.
- `ObjectSetObjectType(contextId, objectTypeUniqueKey)` - Changes object type schema.
- `ObjectSetSource(contextId, source)` - Modifies set query sources.
- `ObjectListSetDetails(objectIds, details)` - Batch updates properties/relations.
- `ObjectListModifyDetailValues(objectIds, operations)` - Delta modification of object details.
- `ObjectDuplicate(contextId)` - Clones an object.
- `ObjectApplyTemplate(contextId, templateId)` - Applies layout template.
- `ObjectToSet(contextId, source)` - Converts object into a Set query.
- `ObjectToCollection(contextId)` - Converts object into a Collection container.
- `ObjectCollectionAdd(contextId, objectIds)` / `Remove` / `Sort` - Manages items in Collection.
- `ObjectListDuplicate(objectIds)`, `ObjectListDelete(objectIds)` - Batch duplicate/delete.
- `ObjectListSetIsArchived(objectIds, isArchived, skipCascade)` - Moves objects to/from Trash.
- `ObjectListSetObjectType(objectIds, objectTypeUniqueKey)` - Batch type change.
- `ObjectListExport(spaceId, path, objectIds, format, zip, includeNested, includeFiles, includeArchived, isJson)` - Exports objects to Markdown, HTML, JSON, or Protobuf.

### Domain 10: Import & Data Ingestion
- `ObjectImport(spaceId, snapshots, updateExistingObjects, type, mode, noProgress, isMigration, isNewSpace, ...params)` - Imports Notion, Markdown, Obsidian, HTML, TXT, CSV, or Protobuf data.
- `ObjectImportNotionValidateToken(token)` - Validates Notion integration token.
- `ObjectImportUseCase(spaceId, useCase)` - Ingests starter use-case templates.
- `ObjectImportExperience(spaceId, url, title, isNewSpace, isAi)` - Ingests experience galleries.

### Domain 11: Search, Subscription & Real-Time Sync
- `ObjectSearch(spaceId, filters, sorts, fullText, offset, limit, keys)` - Synchronous search query.
- `ObjectSearchWithMeta(spaceId, filters, sorts, fullText, offset, limit, keys)` - Search query with metadata and total counts.
- `ObjectSearchSubscribe(spaceId, subId, filters, sorts, offset, limit, keys, source, afterId, beforeId, noDepSubscription, collectionId)` - Opens live query subscription.
- `ObjectCrossSpaceSearchSubscribe(subId, filters, sorts, keys, source, noDepSubscription, collectionId)` - Cross-space live query subscription.
- `ObjectGroupsSubscribe(spaceId, subId, relationKey, filters, source, collectionId)` - Subscribes to grouped results (e.g. Kanban columns).
- `ObjectSubscribeIds(spaceId, subId, ids, keys, noDepSubscription)` - Subscribes to specific object IDs.
- `ObjectSearchUnsubscribe(subIds)` - Cancels live subscriptions.
- `ObjectGraph(spaceId, filters, limit, objectTypeFilter, keys, collectionId, setSource, includeTypeEdges)` - Generates node graph topology for graph view.

### Domain 12: History, Version Control & Audit
- `HistoryGetVersions(objectId, lastVersionId, limit)` - Returns version commit timeline.
- `HistoryShowVersion(objectId, versionId)` - Retrieves read-only snapshot at historical version.
- `HistorySetVersion(objectId, versionId)` - Reverts object to selected past version.
- `HistoryDiffVersions(objectId, spaceId, currentVersion, previousVersion)` - Computes delta diff between revisions.
- `ObjectCleanupSuggestions(spaceId, keys)` - Identifies orphaned objects.
- `ObjectCleanupSuggestionIgnore(objectIds, ignored)` - Ignores/unignores cleanup suggestions.
- `ObjectDeletionAudit(spaceId, keys, offset, limit)` - Audit log of deleted objects, types, and properties.

### Domain 13: Chat, Messaging & Discussions
- `ObjectChatAdd(objectId)` - Initializes chat channel on page/object.
- `ObjectAddDiscussion(objectId)` - Creates inline discussion thread.
- `ChatAddMessage(chatObjectId, message)` - Posts new message.
- `ChatEditMessageContent(chatObjectId, messageId, editedMessage)` - Edits existing message.
- `ChatToggleMessageReaction(chatObjectId, messageId, emoji)` - Toggles emoji reaction.
- `ChatDeleteMessage(chatObjectId, messageId)` - Deletes message.
- `ChatGetMessages(chatObjectId, beforeOrderId, afterOrderId, limit, includeBoundary)` - Paginated message fetching.
- `ChatGetMessagesByIds(chatObjectId, messageIds)` - Fetches specific messages.
- `ChatReadMessages(chatObjectId, beforeOrderId, afterOrderId, lastStateId, type)` - Updates read receipt cursor.
- `ChatUnreadMessages(chatObjectId, afterOrderId)` - Marks messages unread.
- `ChatReadReactions(chatObjectId, orderId)` - Clears reaction unread counter.
- `ChatReadAll()` - Marks all messages read.
- `ChatSubscribeLastMessages(chatObjectId, limit, subId)` - Live stream for channel messages.
- `ChatSubscribeToMessagePreviews(subId)` - Live stream for chat previews.
- `ChatUnsubscribe(chatObjectId, subId)` - Unsubscribes from chat live stream.
- `ChatSearch(spaceId, chatId, fullText, offset, limit, sorts)` - Search within chat threads.
- `ChatSetPinnedMessages(chatObjectId, messageIds, pinned)` / `GetPinnedMessages` - Manages pinned messages.

### Domain 14: Space Sharing, Collaboration & Permissions
- `SpaceInviteGenerate(spaceId, inviteType, permissions, shareWithinSpace)` - Generates space invitation ticket.
- `SpaceInviteChange(spaceId, permissions)` - Modifies space invite permissions.
- `SpaceInviteView(inviteCid, inviteFileKey)` - Inspects invitation ticket prior to joining.
- `SpaceInviteRevoke(spaceId)` - Revokes active invite links.
- `SpaceInviteGetCurrent(spaceId)` - Returns current active invite ticket.
- `SpaceStopSharing(spaceId)` - Disconnects remote peers and unshares space.
- `SpaceMakeShareable(spaceId)` - Converts local space into shared network space.
- `SpaceJoin(networkId, spaceId, inviteCid, inviteFileKey)` - Joins remote space and syncs data.
- `SpaceJoinCancel(spaceId)` - Aborts pending space join request.
- `SpaceRequestApprove(spaceId, identity, permissions)` / `Decline` - Manages entry requests.
- `SpaceParticipantPermissionsChange(spaceId, changes)` - Adjusts participant roles.
- `SpaceParticipantRemove(spaceId, identities)` - Ejects participant from space.
- `SpaceParticipantsAddList(spaceId, identities, permissions)` - Batch adds participants.
- `SpaceChangeOwnership(spaceId, newOwnerIdentity)` - Transfers space ownership key.

### Domain 15: Public Web Publishing
- `PublishingCreate(spaceId, objectId, uri, joinSpace)` - Publishes object snapshot to public web gateway / IPFS.
- `PublishingRemove(spaceId, objectId)` - Unpublishes object from web gateway.
- `PublishingList(spaceId)` - Lists all published documents in space.
- `PublishingResolveUri(uri)` - Resolves public URI slug to internal spaceId and objectId.
- `PublishingGetStatus(spaceId, objectId)` - Checks publishing sync status.

### Domain 16: Push Notifications & Account Preferences
- `PushNotificationSetSpaceMode(spaceId, mode)` - Sets notification rules for space.
- `PushNotificationSetForceModeIds(spaceId, chatIds, mode)` - Overrides notification rules for specific channels.
- `PushNotificationResetIds(spaceId, chatIds)` - Resets channel notification settings to defaults.
- `NotificationList(includeRead, limit)` - Returns notification activity inbox.
- `NotificationReply(ids, actionType)` - Marks notification read or executes quick action.

### Domain 17: External Integrations & Services
- `UnsplashSearch(query, limit)` - Queries Unsplash photo API.
- `UnsplashDownload(spaceId, pictureId, createdInContext, createdInContextRef)` - Ingests Unsplash image into space media store.
- `GalleryDownloadIndex()`, `GalleryDownloadManifest(url)` - Browses template and icon gallery catalog.
- `MembershipCodeGetInfo(code)`, `MembershipCodeRedeem(code, name)` - Validates and redeems plan coupon codes.
- `MembershipV2GetPortalLink()`, `MembershipV2CartUpdate()`, `MembershipV2GetStatus()`, `MembershipV2GetProducts()`, `MembershipV2AnyNameIsValid()`, `MembershipV2AnyNameAllocate()`, `MembershipV2SubscribeToUpdates()` - Handles billing and account tiers.

### Domain 18: Diagnostics & Debugging
- `DebugTree(treeId, path, unanonymized)` - Exports raw CRDT/block tree structure.
- `DebugExportLocalstore(path, docIds)` - Dumps database state to JSON/binary.
- `DebugSpaceSummary(spaceId)` - Returns diagnostic metrics (block count, storage size).
- `DebugStackGoroutines(path)` - Dumps backend thread stack trace.
- `DebugStat()` - Returns CPU, RAM, and database metrics.
- `DebugNetCheck(clientYml)` - Verifies P2P network connectivity.
- `DebugExportLog(path)`, `DebugExportReport(dir, full)`, `DebugCleanupReport(ts)` - Diagnostic reporting tools.

---
