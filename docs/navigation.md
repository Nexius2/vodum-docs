# Find your way around

The documentation follows VODUM's administration menu. Open the same group in
the application and in these guides. Page names below use the English interface;
translated installations keep the same grouping. The member portal has its own
navigation and does not give access to administration.

## Administration menu

| In VODUM | What you can do | Guide |
| --- | --- | --- |
| **Dashboard** | Check users, servers, collections, playback and recent activity | [Dashboard](dashboard.md) |
| **Monitoring** | Follow live streams, history, locations, library growth and stream rules | [Monitoring](monitoring.md) |
| **Users → Users** | Manage people, linked media accounts, access and invitations | [Users](users.md) |
| **Users → Subscriptions** | Set plans, expiration rules and gifts | [Subscriptions](subscriptions.md) |
| **Users → Communications** | Inbox, campaigns, templates, delivery history and channel settings | [Communications](communications.md) |
| **Users → User portal** | Enable the portal, choose sign-in methods, permissions and requests | [Portal settings](user-portal.md) |
| **Servers → Servers & libraries** | Connect Plex/Jellyfin and request services; configure libraries and routes | [Servers & libraries](servers-libraries.md) |
| **Servers → Compliance** | Compare server settings with reference profiles and review changes | [Compliance](server-configuration.md) |
| **Servers → Migrations** | Move supported users and access between servers | [Migrations](migrations.md) |
| **Media → Collections** | Create collections, manage lists, preview and schedule publication | [Collections](collections/index.md) |
| **Media → Curation** | Find and fix posters, ratings, matches and duplicates | [Curation](curation.md) |
| **VODUM → Settings** | General, security, system and API options | [Settings](settings.md) |
| **VODUM → Backup & Import** | Back up, restore and import Tautulli history | [Backup & import](backup.md) |
| **VODUM → Tasks** | Run background work and review schedules and results | [Tasks](tasks.md) |
| **VODUM → Logs** | Diagnose failures and download anonymized logs | [Logs](logs.md) |
| **VODUM → Documentation / About** | Open these guides or check the installed version | [About](about.md) |

**Referrals** is inside the Users workspace, not a separate sidebar item.
**Libraries** is a tab of Servers & libraries. Collections has its own tabs for
**Catalog**, **My collections**, **Lists**, **History** and **Configuration**.
Some options only appear when their service is enabled, such as the
Communications inbox and the Monitoring tab for portal usage.

## Which settings page?

| You want to change… | Open… |
| --- | --- |
| Application language, time zone, administrator sign-in or scheduler | **VODUM → Settings** |
| Expiration behavior or subscription defaults | **Users → Subscriptions → Settings** |
| SMTP, Discord or notification timing | **Users → Communications → Settings** |
| Portal address, sign-in, visible sections or request limits | **Users → User portal** |
| TMDb/MyAnimeList keys or collection inventory | **Media → Collections → Configuration** |
| Library display language or Sonarr/Radarr route | **Servers → Servers & libraries → Libraries** |
| Server reference settings | **Servers → Compliance** |

## Start with a task

- **Install or update:** [Unraid and Docker Compose](getting-started.md).
- **Share a library:** [connect the server](servers-libraries.md), then [manage user access](users.md).
- **Organize films and shows:** [choose a collection model](collection-sources.md).
- **Repair metadata:** [analyze and curate your media](curation.md).
- **Let members request titles:** [configure portal requests](media-requests.md).
- **Understand something waiting:** [background tasks](tasks.md) and [troubleshooting](troubleshooting.md).

On a phone, use the bottom navigation and its full menu. Within a workspace,
tabs may scroll horizontally; an action can open a full-screen side panel.

## Member portal

Members open `/portal` and see only the sections you enable: their profile,
subscription, requests, system status, personal monitoring and support.
Configure these from **Users → User portal** in administration. See
[what members see](user-portal.md#what-users-see) and
[portal permissions](user-portal-permissions.md).
