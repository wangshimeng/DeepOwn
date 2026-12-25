# Revision History and Concurrent Edits

In a multi-device application, the same record may be edited independently on different devices.

When those devices synchronize later, their local versions may contain different changes.

A synchronization system needs to handle this situation carefully. Simply replacing one version with another can silently discard user edits.

DeepOwn uses revision history to preserve independently created versions and give users control over which version they want to restore.

## 1. Why Revision History Matters

Consider a user who edits the same card on two devices.

The user changes the card on a computer while the phone is offline. Later, the user also edits the same card on the phone.

When the two devices reconnect, they may have different versions of that card.

If synchronization simply overwrites the older version with the newer one, some changes could be lost.

Instead of treating a card as a single mutable version, DeepOwn keeps a history of its revisions.

This allows independently created versions to coexist rather than silently replacing one another.

## 2. Creating Revisions

Every save operation creates a new revision, preserving the saved state of the card at that point in time.

This applies to all save operations, not only edits that produce visibly different content.

Instead of keeping only the latest version, DeepOwn maintains the card's revision history so that previous saved states remain available.

## 3. Identifying Revisions

In a multi-device environment, different devices may independently create revisions for the same card.

A Revision ID alone is not sufficient to identify the origin of a revision across devices.

DeepOwn uses a combination of:

- Revision ID
- Device ID

Together, these identifiers distinguish revisions created by different devices.

The Device ID identifies the device that created the revision, while the Revision ID identifies the revision itself.

This is important when multiple devices independently modify the same card before synchronization.

## 4. Handling Concurrent Edits

Consider the following scenario:

Device A has a card and creates a new revision after saving an edit.

Device B independently saves changes to the same card before receiving Device A's update.

Device B creates its own revision.

Later, the two devices reconnect and synchronize.

Both devices have created revisions independently.

DeepOwn preserves both revisions rather than silently overwriting one with the other.

During synchronization, each device receives the revisions it does not already have. After synchronization, both devices retain the complete revision history, including revisions created by all participating devices.

DeepOwn does not automatically merge the contents of concurrent revisions or decide which version should replace the other.

Instead, all revisions remain available for the user to inspect and restore.

## 5. Displaying Revision History

DeepOwn provides a revision history view for cards.

Users can browse the available revisions and identify previous saved states.

Revisions are displayed in descending timestamp order, with the newest timestamp shown first.

Timestamps are used for display and ordering. They are not used to determine which independently created revision should win during synchronization.

This distinction matters because two devices may edit the same card independently, and their local timestamps do not necessarily establish a reliable order of causality.

The revision history is intended to help users understand and recover previous states, not to automatically resolve every editing conflict.

## 6. Restoring Previous Revisions

DeepOwn allows users to restore previous revision history.

When a revision history is restored, the complete history is restored, including all revisions. The currently displayed content is determined by the most recent revision in that history.

Restoring a revision history does not create a new revision. It restores existing revision records rather than adding another entry to the history.

This keeps the revision history consistent and avoids introducing artificial revisions during restoration.

## 7. Attachments and Revision History

Attachments are managed separately from card revisions.

Each attachment has its own Attachment ID.

Card revisions can reference attachment IDs, allowing multiple revisions to refer to the same attachment without duplicating the underlying attachment file.

This separation is useful because a card's content and its associated files do not necessarily change together.

An attachment's identity is therefore independent of the revision that references it.

## 8. Design Considerations

Several design principles guide this approach:

**Preserve independent changes**

When multiple devices edit the same card independently, their revisions should remain available rather than being silently overwritten.

**Separate identity from time**

Revision ID and Device ID identify revisions. Timestamps are used for chronological display, not as the sole mechanism for resolving concurrent edits.

**Keep recovery under user control**

Users can inspect previous revisions and decide which version to restore instead of relying on automatic merging.

**Separate attachments from card revisions**

Attachment IDs allow files to be referenced independently by multiple card revisions without unnecessary duplication.

## Conclusion

Revision history is an important part of a local-first data management system.

When devices operate independently, changes may happen without immediate synchronization. Preserving independently created revisions helps prevent silent data loss when those devices reconnect.

DeepOwn takes a preservation-first approach: retain separate revisions, make previous states available, and let users decide when to restore an earlier version.

The goal is not to automatically resolve every concurrent edit, but to ensure that independent changes are not silently discarded.
