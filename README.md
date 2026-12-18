# Unraid templates (sellwanger)

Docker templates for Unraid [Community Applications](https://ca.unraid.net/).

| App | Template | Project |
| --- | --- | --- |
| free-games-claimer | [templates/free-games-claimer.xml](templates/free-games-claimer.xml) | [sellwanger/free-games-claimer](https://github.com/sellwanger/free-games-claimer) |

## Manual install (before or without Community Applications)

1. In Unraid open **Docker → Add Container**.
2. Paste the raw template URL into **Template**:
   `https://raw.githubusercontent.com/sellwanger/unraid-templates/main/templates/free-games-claimer.xml`
   (or copy the XML to `/boot/config/plugins/dockerMan/templates-user/my-free-games-claimer.xml`).
3. Adjust paths and ports, then click **Apply**.

## Notes for maintainers

- One XML per Docker app under `templates/`; `ca_profile.xml` stays in the repo root.
- Each template's `<TemplateURL>` must point at its own raw GitHub URL in this repo.
- After changes, re-run **Validate** and **Scan** at https://ca.unraid.net/submit.

The templates in this repository are MIT-licensed. The apps they install have their own licenses (free-games-claimer: AGPL-3.0).
