# d3kOS Changelog

All notable changes to d3kOS will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## [v0.9.9.5.4] — OTA Reliability Fix — RELEASED 2026-12-23

This release fixes an OTA delivery issue that prevented some Pis from receiving updates. It also includes all features and fixes from v0.9.9.5.3 (which was built but never released independently).

### Fixed
- **BUG-402: OTA install failures after a stale manifest** — The OTA agent was fetching an unversioned `release.json` from archive.org; a stale CDN copy caused `verify_fail` on install with no auto-retry. The agent now fetches a version-stamped manifest (`d3kos-ota-{ver}-release.json`) so every release is unambiguous and CDN caching cannot cause a mismatch.
- **BUG-313: OTA reload loop on agent restart** — If the agent restarted mid-install, it re-entered `in_progress` and looped. The agent now restores the final install status on restart and does not re-download.
- **BUG-398: Credential sync banner gave no instructions** — The banner now shows step-by-step guidance: "Connect via Wi-Fi → go to Settings → Security → Change Password." The Settings page scrolls directly to the Change Password card when you follow the link.

### Also included from v0.9.9.5.3 (new features)
- **BUG-381: Vessel profile syncs to AtMyBoat.com** — After completing the setup wizard, the Pi sends your vessel details (name, home port, make/model/year, engine specs) to AtMyBoat.com automatically. A manual re-sync is available at `POST /api/vessel-sync`.
- **BUG-382: OTA self-discovery** — The OTA agent now polls for a newer version on each cycle and queues an install automatically. Newly registered devices no longer need a manual push to receive updates.
- **BUG-390: AI Navigation unreachable from the boat's Wi-Fi** — The firewall introduced in v0.9.9.5.2 blocked direct calls from the browser to the Gemini service. AI Navigation now routes through the dashboard's web server. Update step 0021 applies this to Pis that already received v0.9.9.5.2.
- **BUG-379: Registration token expiry shown as raw minutes** — The setup wizard and Settings page now show expiry as `Xh Ym` (e.g. `21h 55m`) instead of `1315 minutes`.
- **BUG-336: Expired session showed a blank page** — The app now redirects to the login page when the server returns a 401.
- **BUG-366: d3kos-set-password could break Node-RED** — The script now preserves file ownership before writing, preventing root:root breakage when run via sudo.
- **BUG-372: Rate-limit rejections are now audit-logged** — Registration rate-limit rejections are recorded in `amboat_registration_audit`.
- **BUG-330a (additional): OTA package now excludes vessel config** — Prevents an update from wiping `vessel.env` and `api-keys.env` on Pis that already received v0.9.9.5.x.
- **BUG-355: forward-watch not delivered to fresh Pis via OTA** — Migration 0012 no longer exits early when the target directory is absent.

### Release details
- Commit: `db85176d`
- OTA sha256: `b573f015f2985f3946ddd565dfc1f5589f3146f975e249346d48c2f5bdc0f093`
- OTA tarball: `https://archive.org/download/d3kos-ota-releases/d3kos-ota-0.9.9.5.4.tar.gz`

---

## [v0.9.9.5.2] — Onboard Network Security · OTA Delivery Fixes · Vessel Online Status · Reference Docs — RELEASED 2026-12-21 (OTA via archive.org)

Security and reliability release. Closes the onboard network gaps found in the November 2026 security review: services that were reachable from the boat Wi-Fi now listen on the Pi only and are reached through the dashboard's web server, Signal K and Node-RED require a login, and a default-deny firewall protects the Pi. Also fixes several cases where an over-the-air update did not deliver a fix that had been made on the test Pi.

### Security

- **BUG-344: No inbound firewall on the Pi** — Added a default-deny firewall. Only the dashboard (port 80), SSH from the local network, the chartplotter data feeds (Signal K NMEA 8375, AIS 10110, AvNav NMEA 34567) and VNC from the local network are allowed in.
- **BUG-343: Internal services reachable from the boat network** — 15 d3kOS services that bound to all network interfaces now listen on the Pi only (127.0.0.1) and are reached through the dashboard web server. AvNav's chart server (8080) now also listens on the Pi only (new update step `0010`).
- **BUG-342: Signal K had security switched off** — Signal K login is now on. Each Pi creates its own Signal K admin and service accounts on first start; d3kOS services sign in with their own token; the dashboard connects to Signal K through the web server. Credentials are removed from release images.
- **BUG-341: Node-RED editor had no login** — The Node-RED editor now requires a login, listens on the Pi only, and is reached at `http://<pi>/nodered/`. Each Pi generates its own admin password on first start; no password ships in the image.
- **BUG-332: Registration link could be generated by anyone on the boat network** — The setup wizard's registration-link endpoint now requires the setup session.

### Single Sign-On (new in this release)

- **BUG-366: d3kOS, Node-RED, and Signal K used different passwords** — All three now share one password. Set it once in the d3kOS setup wizard or the Security page; d3kOS, Node-RED (admin), and Signal K (admin) are all updated. The `d3kos` Linux account uses the same password. Update step `0016` prompts existing Pis to run the one-time credential sync. See user manual v2.10.0 (Single Sign-On section).

### Fixed — over-the-air updates

- **BUG-351: Updates did not contain the nginx and firewall files** — The update package now carries the system configuration files its install steps need.
- **BUG-352: An update would have replaced the dashboard's web server settings with an older copy** — The shipped web server configuration now matches the working configuration.
- **BUG-354: Service setting changes never reached other Pis** — New update step keeps d3kOS service files in step with the release.
- **BUG-353: Three scheduled jobs existed only on the test Pi** — Daily export, voice watchdog and Signal K/Node-RED watchdog timers now ship with the release.
- **BUG-355: Forward Watch updates could not be delivered** — The update now delivers the Forward Watch plugin (v0.3.0) without needing internet access to npm. No node_modules reinstall needed — dependencies are unchanged from v0.2.x.
- **BUG-330a: An update wiped the vessel settings and API keys** — The update now preserves the dashboard configuration folder.
- **SafeHelm service** — Starts with the system Python (the service pointed at a Python environment that is not installed).

### Fixed — other

- **BUG-363: Boat Log page could not show engine entries on the on-screen dashboard** — the web server sent the boat-log entries request to the export service, which has no such route (404). The entries now go to the dashboard. Delivered by update step `0014`.
- **signalk-forward-watch updated to v0.3.0** — Delivered via OTA migration 0012 (no internet access required). Includes multi-class detection improvements and the BUG-328 stall watchdog. Existing node_modules are preserved — no reinstall needed.
- **BUG-328: Forward Watch could stall silently** — A watchdog breaks a stalled detector and raises a Signal K alarm when no camera frames arrive. (Delivered as part of signalk-forward-watch v0.3.0.)
- **BUG-266: Pi clock drift when GPS had no fix** — chrony now uses the Pi's hardware clock as a fallback reference when GPS is unavailable, keeping the system time within a few seconds instead of drifting minutes per hour.
- **BUG-335: d3kOS Devices plugin deactivated after parent theme update** — `d3kos-device-auth.php` is now re-deployed via the HostPapa deploy step after any parent-theme update.

### Added

- **Pi online/offline status on AtMyBoat.com** — The Pi sends a heartbeat to AtMyBoat.com every 5 minutes; the vessel page shows a green "Online" or grey "Offline" badge.
- **Vessel Sync reference doc** — `deployment/docs/VESSEL_SYNC.md` documents the heartbeat endpoint, payload, and retry behaviour.

---

## [v0.9.9.5.1] — Pi Health RSS Alerting · CAN Auto-Detect · issues.db Retention — 2026-10-24

