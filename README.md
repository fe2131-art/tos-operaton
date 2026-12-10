# operaton for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for operaton 2.2.2,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/operaton/operaton
Help / documentation: https://docs.operaton.org/
Publisher: fe2131-art

## Package contents

The submitted package (`operaton-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `operaton-fe2131art.lang`, `operaton-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package makes no third-party API calls and sends no analytics or telemetry; outbound connections happen only when a process definition you deploy itself calls external services, which is under your control. Root-start exemption: the wrapper must start as root to generate the admin and database passwords in the TOS data folder and chown it to uid 1000; it then drops privileges and Operaton runs as the unprivileged user 1000 (the image's own USER).

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package makes no third-party API calls and sends no analytics or telemetry; outbound connections happen only when a process definition you deploy itself calls external services, which is under your control.
