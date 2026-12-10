# Lecture Delivery Reliability / Diagnostics Fix

This patch changes `server.js` only. All existing app layouts and lecture data are unchanged.

## Problems found

1. Bot returned `Error occurred. Please try again.` for all delivery errors, hiding the actual Telegram API reason. For single-file deliveries, it also hid an additional failed storage-channel fallback.
2. New files were assigned a SQLite `_id` that differed from the MongoDB backup `_id`, causing potential discrepancies after sync/restart and for time-bound tracking.
3. MongoDB saves were made in the background, with errors suppressed. A saved message could be reported even if the durable Mongo copy failed.
4. Bot startup didn't wait for MongoDB -> SQLite restore to complete.
5. A single-file code beginning with `B` could be mistakenly interpreted as a bulk batch link.

## Fixes

- MongoDB write is awaited *before* successful save; SQLite/Mongo share the same `_id` for new single and bulk records.
- Bot waits for restore before polling.
- Telegram primary and backup errors are logged with the affected lecture code.
- User sees a more useful failure message with the lecture code.
- Owner can diagnose a specific file with `/checklec CODE` or `/checklec https://t.me/BotName?start=CODE`.
- Single-file codes beginning with `B` use their matching file record, not bulk lookup.

## Diagnose an existing broken lecture

1. Deploy the updated code (retain original .env, MongoDB and storage channel).
2. Send `/checklec CODE` privately to the bot from the OWNER_ID account.
3. `SQLite` and `MongoDB` should both say 'found'. `Backup` should be accessible.
4. Try opening the failing lecture again and inspect the server log for `[Lecture delivery failed]` and `[Lecture delivery backup failed]`.
5. If backup is accessible but the stored file ID is no longer valid, the existing owner-only `/migrate rebind` may repair old IDs; if the backup message was deleted or is inaccessible, you must restore/re-upload that specific lecture.

### Important

A Telegram `file_id` does *not* normally have a simple time-based expiry. This patch does not claim that expiry is the confirmed root cause. The actual API exception from the deployed bot is required to distinguish deleted backup messages, outdated bot-token IDs, Telegram permission errors, and temporary API problems. This patch does not recreate missing videos.

## SQLite-first correction (current build)

The earlier patch incorrectly awaited MongoDB *before* writing new lecture records.
This build corrects the priority:

1. **SQLite writes happen first** for Telegram file links and bulk links. The SQLite transaction also creates a durable pending Mongo backup job.
2. **MongoDB sync is asynchronous and retried** every 15 seconds when connected. A Mongo outage does not cause lecture saves to fail solely due to a Mongo error.
3. **Local SQLite records are authoritative.** When MongoDB connects, it will restore all records only if the SQLite primary has no data; it will not overwrite an already populated SQLite database. Existing SQLite file and batch rows are never overwritten by Mongo import conflicts.
4. File/batch deletions and refreshed Telegram storage metadata are also queued for eventual Mongo synchronization.
5. **Existing `/sync` still syncs broader SQLite app data to MongoDB on demand.** Other features that query Mongo directly (e.g., payments) may still require MongoDB online; the SQLite-first guarantee here specifically covers stored lecture/file records.
6. Do not lose your `bot_cache.db`: use a **persistent SQLite volume** on your host (set `SQLITE_PATH` if needed). On Render's ephemeral filesystem a restart may erase local unmirrored records; no code can guarantee their recovery if MongoDB was unavailable.

Use `/checklec CODE` to diagnose broken lecture links. Existing lecture links and SQLite IDs are retained.
