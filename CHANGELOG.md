# Changelog

All notable changes to this integration are listed here. Versions follow [Semantic Versioning](https://semver.org/).

## 1.2.1

### Fixes
- The `v1.2.0` release was built from an older commit, so installing it from HACS ran the 1.1.x code: counts stopped at Max Results (100 by default), sensors had no unit (dashboards drew them as timelines instead of line graphs), and sensors came back under new entity IDs with a `_2`/`_3` suffix. This release ships the intended 1.2.0 code.

### Upgrading from v1.2.0
- After updating and restarting, your original sensors come back under their original entity IDs, with their history. The duplicate `_2`/`_3`/`_4` sensors that v1.2.0 created show as unavailable. You can delete them from **Settings → Entities**.

## 1.2.0

### Highlights
- **Correct issue counts.** Sensors now show the real number of matching issues. Before, the count stopped at the Max Results setting (100 by default).
- **Long-term statistics.** Filter sensors now have the unit `issues` and are measurements, so Home Assistant keeps long-term statistics and you can graph them over weeks and months.
- **One refresh action.** `jira_filters.refresh` refreshes a single connection or all of them, and runs straight away.

### Fixes
- Counts are no longer capped at Max Results. The integration uses Jira's approximate-count endpoint; the old `/rest/api/3/search` calls, which Jira has removed, are gone.
- A filter that fails to update now shows as **unavailable** instead of `0`, so "count dropped to 0" automations no longer fire on Jira errors.
- If Jira is unreachable when Home Assistant starts, setup is retried automatically instead of giving up.
- A wrong API token now says "Invalid authentication" instead of "Unable to connect".
- Connection names with hyphens (for example `my-company`) no longer produce an invalid refresh action.
- The settings screens show proper labels instead of raw translation keys.
- The Connection Name field no longer disappears when the server settings form shows an error.
- The same filter ID on two Jira sites no longer clashes.

### Changes
- Adding the same Jira site and email twice is now blocked ("already configured"), and so is adding a filter that's already set up.
- Requires Home Assistant 2025.1.0 or newer.
- The integration's icon now ships with the integration (Home Assistant 2026.3+).
- The README has been rewritten for the HACS store.

### Upgrading from 1.1.x
- **Nothing to do for most users.** Existing sensors keep their entity IDs, so dashboards and automations keep working. Their internal IDs are migrated automatically on first start.
- **Refresh actions:** the per-connection actions (`jira_filters.refresh_<name>`) still work but are deprecated. Switch automations to `jira_filters.refresh`. Names with hyphens now use underscores, for example `refresh_my_company`.
- **Statistics start fresh:** long-term statistics begin when you upgrade; there is no history from before. Short-term history (10 days by default) is unchanged.
- **Unavailable instead of 0:** if you have automations or templates that treat `0` as "Jira had a problem", check them; a failed filter is now `unavailable`.

## 1.1.0
- See the [GitHub release](https://github.com/dotelpenguin/ha-integration-jirafilters/releases/tag/v1.1.0-HACS).
