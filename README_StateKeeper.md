# StateKeeper

**Detect. Investigate. Recover.**

StateKeeper is a WordPress monitoring and file-recovery plugin. It records a known-good snapshot of important WordPress environment details and monitored files, checks for changes between snapshots, helps investigate findings, and provides a guided workflow to recover selected files.

The plugin is designed to help administrators understand what changed on a WordPress site and respond carefully. A detected change is a finding to investigate, not proof that a site has been compromised.

---

## Screenshots

Replace the image paths below with screenshots captured from your own StateKeeper installation.

### StateKeeper dashboard

![StateKeeper dashboard](assets/screenshots/statekeeper-dashboard.png)

*Overview of monitoring status, latest snapshot, live findings, and recovery status.*

### Live change monitoring

![Live monitoring](assets/screenshots/statekeeper-live-monitoring.png)

*Changes detected between the latest snapshot baseline and the current site state.*

### Snapshot history and investigation

![Snapshot history](assets/screenshots/statekeeper-snapshot-history.png)

*Snapshot records, change summaries, and investigation details.*

### Recovery preview

![Recovery preview](assets/screenshots/statekeeper-recovery-preview.png)

*Review the files that can be restored or removed before running a recovery action.*

### Settings

![StateKeeper settings](assets/screenshots/statekeeper-settings.png)

*Configure snapshot frequency, retention, live monitoring, and email alerts.*

---

## How StateKeeper works

StateKeeper uses three stages:

1. **Detect** — create scheduled or manual snapshots and monitor the site for changes.
2. **Investigate** — review recorded changes, compare the current site with a known-good snapshot, and inspect affected files and environment details.
3. **Recover** — preview recovery actions and restore known-good files, with an emergency snapshot created before a destructive recovery operation.

---

## Features

### Snapshot monitoring

- Create snapshots manually from the dashboard.
- Schedule automatic snapshots at a configurable interval.
- Configure the snapshot interval from **1 to 168 hours**.
- Keep a configurable number of normal snapshots (**2 to 100**).
- View the latest snapshot, next scheduled snapshot, snapshot source, and snapshot health information.
- Retention is enforced when new snapshots are created and when recovery actions complete.

### Live change detection

- Run a lightweight live check every **5 minutes** when live monitoring is enabled.
- Compare the current site against the latest snapshot baseline.
- Check file and folder changes, scheduled WordPress cron events, administrator accounts, and selected important WordPress options.
- Confirm candidate file modifications by hashing files whose size or modification time differs from the baseline.
- Keep findings visible until a new snapshot establishes a new baseline.
- Optionally send email alerts for newly detected **high** and **critical** findings.

The live check is designed as a faster between-snapshot check. The scheduled snapshot performs the broader scan and records a new baseline.

### WordPress environment and integrity records

Snapshots record information including:

- WordPress and PHP versions.
- Site URLs, locale, timezone, memory limit, debug status, and multisite status.
- Installed plugins and themes, including versions and active status.
- WordPress user account details and role information.
- Selected important WordPress option fingerprints.
- WordPress database table structure fingerprints.
- Scheduled cron event information.
- Monitored file and directory information.

Sensitive values such as the administrator email are represented by hashes in the relevant fingerprints rather than being stored as plain values in those records.

### Investigation tools

- Review the changes recorded for each snapshot.
- See summaries of added, modified, or deleted monitored files and folders.
- Inspect recovery analysis for a selected snapshot.
- Review which known-good files are missing or modified.
- Identify files and folders added after the selected snapshot.
- Export an incident summary as a JSON file.

The JSON incident report includes snapshot metadata, change summaries, and recorded findings. It does **not** include full file contents, passwords, or database credentials.

### Controlled file recovery

- Restore missing or modified monitored files from a selected snapshot.
- Choose a recovery scope: all monitored areas, WordPress core, plugins, themes, must-use plugins, or configuration files.
- Optionally remove files and folders added after the selected snapshot.
- Recover an individual file or remove an individual post-snapshot addition from the investigation view.
- Create an emergency safety snapshot before recovery or removal actions.
- Verify the recovery result and report warnings or errors.
- Check archive integrity before recovery; recovery is stopped if the required archive manifest is missing or invalid.

Unchanged files are skipped during restore.

---

## What StateKeeper monitors

StateKeeper scans selected WordPress runtime and configuration files. Monitored file types include PHP-related files and selected script/configuration formats such as PHP, PHTML, PHAR, JavaScript, JSON, INI, XML, YAML, and configuration files, along with selected server configuration filenames.

The scan covers WordPress core and the relevant content areas, including plugins, themes, and must-use plugins.

### Excluded locations

The default exclusions include:

- `wp-content/uploads`
- `wp-content/cache`
- `wp-content/upgrade`
- Common backup directories and backup-plugin locations
- Wordfence logs
- `wp-content/wp-staging`
- `.git`, `node_modules`, and other development/dependency directories

Additional absolute directory paths can be excluded using the `statekeeper_extra_excluded_paths` filter.

**Important:** StateKeeper is not a full website backup plugin. Its recovery archive contains monitored files; it does not back up or restore uploaded media files in `wp-content/uploads`, and it does not restore database content.

---

## Snapshot archive storage

By default, recovery archives are stored in:

`wp-content/uploads/../statekeeper-archives`

This resolves to the WordPress uploads base directory's `statekeeper-archives` folder.

The archive directory is created with access-protection files for common web server configurations. An absolute custom archive path can be configured with the `STATEKEEPER_ARCHIVE_DIR` constant. The plugin also supports the legacy `WPES_ARCHIVE_DIR` constant.

Make sure the server account running WordPress can write to the archive directory and that your hosting environment prevents public access to stored archives.

---

## Settings

The StateKeeper dashboard provides these settings:

| Setting | Description |
|---|---|
| Automatic Snapshots | Enable or disable scheduled snapshots. |
| Email Alerts | Send email notifications for newly detected high- and critical-severity findings. |
| Live Monitoring | Enable or disable the five-minute live change check. |
| Snapshot Interval | Set automatic snapshots from 1 to 168 hours. |
| Snapshot Retention | Keep between 2 and 100 normal snapshots. |
| Safety Snapshot Retention | Set how many emergency safety snapshots to retain, from 0 to 20. |

Default settings in the plugin code are a 12-hour snapshot interval, 30 normal snapshots, 1 safety snapshot, automatic snapshots enabled, email alerts disabled, and live monitoring enabled.

WordPress scheduled tasks depend on WP-Cron being triggered by site traffic or by a configured server cron. The dashboard displays the next snapshot time when a scheduled event is available.

---

## Installation

1. Download the plugin ZIP or clone this repository.
2. In WordPress, go to **Plugins → Add New Plugin → Upload Plugin**.
3. Upload the ZIP file and select **Install Now**.
4. Activate **StateKeeper**.
5. Open **Tools → StateKeeper**.
6. Review the settings and create a manual snapshot to establish the initial baseline.

For recovery testing, use a staging site and verify that the snapshot archive is available before attempting a restore.

---

## Requirements

- WordPress **6.4 or later**
- PHP **7.4 or later**

---

## Technical implementation

StateKeeper is implemented as a modular WordPress plugin using PHP and the WordPress APIs.

| Component | Responsibility |
|---|---|
| `statekeeper.php` | Plugin bootstrap, constants, loading classes, and lifecycle hooks. |
| `includes/class-statekeeper-admin.php` | WordPress admin dashboard, settings, snapshot actions, investigation, recovery actions, and JSON report export. |
| `includes/class-statekeeper-snapshot.php` | Snapshot creation, state comparison, archive creation, retention, recovery, and verification. |
| `includes/class-statekeeper-live.php` | Scheduled live checks and change-finding status. |
| `includes/class-statekeeper-files.php` | File scanning, path handling, hashing, and file-change comparison. |
| `includes/functions.php` | Shared settings, capability checks, scheduling, and lifecycle helpers. |
| `assets/` | Dashboard CSS and JavaScript. |
| `uninstall.php` | Removes plugin options, scheduled events, and default archive directories when the plugin is deleted. |

The plugin uses WordPress scheduling, options, filesystem handling, capability checks, nonce-protected admin actions, and protected archive manifests.

---

## Permissions and recovery safety

- The dashboard and recovery actions require the capability returned by `statekeeper_capability`.
- By default, this is `manage_options` on a single site and `manage_network_options` on multisite.
- The `statekeeper_capability` filter can customize the required capability.
- Recovery operations create an emergency snapshot first. If a usable safety archive cannot be created, the recovery action is not attempted.
- Archive integrity is checked before files are restored.
- Recovery results are verified and any warnings are surfaced in the dashboard.

Always maintain an independent backup of your WordPress files and database. Test recovery procedures on staging before using them on a production site.

---

## Uninstall behavior

When StateKeeper is deleted through the WordPress Plugins screen, its uninstall routine removes its stored options, scheduled events, transient data, and default StateKeeper archive directories. On multisite, cleanup runs across the site's network.

A custom archive directory configured through `STATEKEEPER_ARCHIVE_DIR` is intentionally left in place.

Deactivating the plugin clears its scheduled events but keeps its stored data.

---

## Project information

- **Plugin:** StateKeeper
- **Version:** 2.7.0
- **Author:** MS Hasan
- **Requires WordPress:** 6.4+
- **Requires PHP:** 7.4+
- **License:** GPL-2.0-or-later
- **Text domain:** `statekeeper`

---

## Repository structure

```text
statekeeper/
├── assets/
│   ├── css/
│   │   └── admin.css
│   └── js/
│       └── admin.js
├── includes/
│   ├── class-statekeeper-admin.php
│   ├── class-statekeeper-files.php
│   ├── class-statekeeper-live.php
│   ├── class-statekeeper-snapshot.php
│   └── functions.php
├── index.php
├── readme.txt
├── statekeeper.php
├── uninstall.php
└── LICENSE.txt
```

---

## Development notes

StateKeeper is intended to support investigation and file-level recovery. It should not be treated as a malware scanner, a security guarantee, or a replacement for complete off-site backups. A detected change can be legitimate—for example, a plugin update or an administrator action—and should be reviewed in context.
