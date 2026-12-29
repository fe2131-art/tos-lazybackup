# lazybackup for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for lazybackup v0.11.0,
packaged unmodified from the official upstream Docker image.
Official site: https://lazy.zic.ar
Help / documentation: https://github.com/Ceneka/lazybackup
Source repository: https://github.com/fe2131-art/tos-lazybackup
Publisher: fe2131-art

## Package contents

The submitted package (`lazybackup-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `lazybackup-fe2131art.lang`, `lazybackup-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-lazybackup#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-lazybackup (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package disables the update check (DISABLE_UPDATE_CHECK=true), so the server contacts no external service by default; there is no telemetry and no analytics. SSH servers, S3 destinations, failure webhooks and Bro Space peers are configured by you and only contacted when you use them. It runs as a non-root user (1000:1000). The app password is set by you on first visit (minimum 12 characters); there is no default password. Plain HTTP, trusted LAN only.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package disables the update check (DISABLE_UPDATE_CHECK=true), so the server contacts no external service by default; there is no telemetry and no analytics. SSH servers, S3 destinations, failure webhooks and Bro Space peers are configured by you and only contacted when you use them. It runs as a non-root user (1000:1000). The app password is set by you on first visit (minimum 12 characters); there is no default password. Plain HTTP, trusted LAN only.
