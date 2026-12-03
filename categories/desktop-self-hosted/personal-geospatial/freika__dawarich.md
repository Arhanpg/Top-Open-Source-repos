---
repository: freika/dawarich
url: https://github.com/Freika/dawarich
category: desktop-self-hosted
subcategory: personal-geospatial
source_report: Global Open-Source Discovery and Engineering Intelligence Report: Batch 1
audit_status: batch2_verified
audit_date: 2026-12-03
verification_scope: README, Gemfile, AGPL-3.0 LICENSE and self-hosting/update notices inspected
---

# freika/dawarich

**GitHub:** [https://github.com/Freika/dawarich](https://github.com/Freika/dawarich)  
**Category:** Desktop and self-hosted software / personal location-history archive  
**Default branch:** `master`  
**Audit status:** Manual static review of the location-history application, Rails/PostGIS dependency stack, import sources and license. No location data was imported or shared.

## Technology stack

- **Language/framework:** Ruby on Rails 8.1.3.
- **Spatial database:** PostgreSQL with PostGIS adapter and geospatial Ruby libraries.
- **Background jobs/cache:** Sidekiq and Redis.
- **Frontend/UI:** Rails-based web app with map, timeline, trip and statistics views.
- **Integrations:** Google Maps Timeline, OwnTracks, GPX, GeoJSON and geotagged photo services such as Immich/Photoprism are described in the README.
- **License:** GNU Affero General Public License v3.0 (AGPL-3.0).

## Core features

- Self-hostable alternative to Google Timeline/Location History.
- Imports and stores location history from supported apps and file formats.
- Displays history on an interactive map and timeline.
- Supports trip organization, travel statistics and family location sharing.
- Integrates geotagged photographs to place travel photos on a map.
- Provides a separate managed Dawarich Cloud option, while the repository is the self-hostable application source.

## Why and how it is useful

Dawarich is useful for users who want to own and explore a long-term location-history archive rather than depend entirely on a single cloud vendor. It can combine location records from different sources and link them to trips and geotagged photographs.

## Evidence and verification status

- [Upstream README](https://github.com/Freika/dawarich/blob/master/README.md)
- [Gemfile](https://github.com/Freika/dawarich/blob/master/Gemfile)
- [AGPL-3.0 LICENSE](https://github.com/Freika/dawarich/blob/master/LICENSE)
- [Backup and restore documentation](https://dawarich.app/docs/tutorials/backup-and-restore)
- Verified: Rails 8.1.3 and PostGIS stack, import formats, map/trip/sharing features, cloud-vs-self-hosted boundary and AGPL-3.0 license.
- **Maintenance/update caveat:** README says Dawarich is under active development, may introduce breaking changes and explicitly advises against automatic updates. Back up the database and original imported location data before upgrading.
- **Privacy caveat:** Location history is highly sensitive. Restrict access to the instance, use trusted sharing contacts, secure backups and review any external maps/photo/authentication integrations.
- **License caveat:** AGPL-3.0 applies to the server application; review its network-use source obligations when operating modified versions as a service.
- Not verified: location accuracy, import completeness, geospatial performance, backup/restore, sharing permissions or production security.
