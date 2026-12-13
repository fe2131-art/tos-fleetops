# fleetops for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for fleetops 1.11.0,
packaged unmodified from the official upstream Docker image.
Official site: https://fleetops.run
Help / documentation: https://github.com/pravinbanjade/fleetops
Source repository: https://github.com/fe2131-art/tos-fleetops
Publisher: fe2131-art

## Package contents

The submitted package (`fleetops-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `fleetops-fe2131art.lang`, `fleetops-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-fleetops#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 (Community build; Enterprise features off without a paid key) licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-fleetops (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: FleetOps sends no telemetry or analytics and checks licenses offline. As packaged it contacts outside systems only for things you configure or trigger yourself, such as the Kubernetes API of a cluster whose kubeconfig you paste, git repositories and webhooks of stacks you define, Helm chart repositories, or SMTP and single-sign-on providers if you configure them. Agents you enrol dial in to this server; nothing is sent to the FleetOps project or this package's publisher. The web UI at http://<NAS>:18990/ is plain HTTP: create the administrator account within 10 minutes of first start (setup then locks until restart), and no Docker socket is passed in, so this package does not manage this NAS's own containers; it manages remote Docker hosts, Swarms and Kubernetes clusters you connect. Keep the port on a trusted LAN only and never expose it to the internet. Healthcheck exemption: the distroless image ships no shell or probe tool and the binary has no probe mode; service start is verified by the live boot check instead.

## Licence

Upstream licence: Apache-2.0 (Community build; Enterprise features off without a paid key)
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: FleetOps sends no telemetry or analytics and checks licenses offline. As packaged it contacts outside systems only for things you configure or trigger yourself, such as the Kubernetes API of a cluster whose kubeconfig you paste, git repositories and webhooks of stacks you define, Helm chart repositories, or SMTP and single-sign-on providers if you configure them. Agents you enrol dial in to this server; nothing is sent to the FleetOps project or this package's publisher. The web UI at http://<NAS>:18990/ is plain HTTP: create the administrator account within 10 minutes of first start (setup then locks until restart), and no Docker socket is passed in, so this package does not manage this NAS's own containers; it manages remote Docker hosts, Swarms and Kubernetes clusters you connect. Keep the port on a trusted LAN only and never expose it to the internet.
