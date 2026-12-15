# lavalink for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for lavalink 4.2.2-alpine-1,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/lavalink-devs/Lavalink
Help / documentation: https://lavalink.dev/
Source repository: https://github.com/fe2131-art/tos-lavalink
Publisher: fe2131-art

## Package contents

The submitted package (`lavalink-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `lavalink-fe2131art.lang`, `lavalink-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-lavalink#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-lavalink (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: enabled audio sources are Bandcamp, SoundCloud, Twitch, Vimeo and Nico; Twitch is contacted at startup for source keys, and playing or searching sends the track identifier or query and the NAS public IP to the chosen service; Discord voice servers are contacted when the bot joins a voice channel. YouTube, HTTP and local-file sources are disabled, Prometheus and Sentry are off and no telemetry is sent.

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: enabled audio sources are Bandcamp, SoundCloud, Twitch, Vimeo and Nico; Twitch is contacted at startup for source keys, and playing or searching sends the track identifier or query and the NAS public IP to the chosen service; Discord voice servers are contacted when the bot joins a voice channel. YouTube, HTTP and local-file sources are disabled, Prometheus and Sentry are off and no telemetry is sent.
