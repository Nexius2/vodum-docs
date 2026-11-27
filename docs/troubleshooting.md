# Troubleshooting

## First checks

1. Open **Tasks** and identify queued/running/error work.
2. Open **Logs**, filter by source and download anonymized logs if needed.
3. Check `docker compose logs vodum` for entrypoint/startup errors.
4. Confirm database, logs, backups and encryption key are persistent.

## Common symptoms

**Server offline:** verify URL from inside Docker, token/API key, TLS and redirects.

**Access unchanged:** inspect provider jobs, run the relevant worker and then
synchronize the provider to confirm final state.

**Messages not sent:** test channel configuration, inspect Communications
history and verify recipient email/Discord identity.

**Now Playing delayed:** inspect the task queue and monitoring refresh tasks. A
bounded stale fallback is expected while the sequential queue is busy.

**A poster is missing in Now Playing:** search the logs for `Artwork fetch
failed`. `plex_request_queue_busy` means Plex was busy with background work for
the whole wait; an `http_status` value is Plex's own answer for that image. The
poster is retried on the next refresh.

**A server stays unavailable:** after a failed poll, VODUM retries the server
once its 5-minute cooldown ends. If it stays unavailable, check its URL and
token from inside the container.

**Dashboard API errors:** `401` means a missing, unknown or revoked token,
`403` a missing access (or an address blocked by the IP filter), `429` the
60-calls-per-minute limit. See [Dashboard API](api.md#errors).

**Statistics task error `sql_budget_exceeded`:** a statistics view needed more
than the 90-second budget on its own. The previous figures stay visible. See
[Performance](performance.md#persisted-historical-monitoring-statistics).

**Restore fails:** verify archive format, encryption-key compatibility, free
space and ZIP limits. Keep the original backup unchanged.

**Locked out:** use the documented password reset marker from the host and
restart the container; never expose the marker path publicly.

## Slow navigation or a loading section

Use the [performance guide](performance.md) to separate Flask work, SQLite lock
wait, HTTP worker wait and provider calls. The monitoring overview and Plex
suggestions intentionally load some sections after the first document. Inspect
the section result or retry it before interpreting it as an empty dataset.

For queued requests, inspect [media request results](media-requests.md) and the
appropriate [worker lane](tasks.md). Do not replay an uncertain ARR addition
without verifying whether the media was already added.

## Missing growth or collection status

[Library growth](library-growth.md) needs a completed measurement task and can
retain an older snapshot after failure. A collection needs a recorded per-library
synchronization result; absent history is not a successful run. Check the timestamp,
configuration and [collection history](collections/index.md#understand-the-result).
