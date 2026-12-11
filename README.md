# lavalink for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for lavalink 4.2.2-alpine,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/lavalink-devs/Lavalink
Help / documentation: https://lavalink.dev/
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

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data, and no data is shared with third parties except as stated in the third-party API disclosure below. Data is retained until the user deletes it in the application or uninstalls with data deletion; users can access, correct and delete their data through the application and the NAS file manager, which is also the deletion channel. Security measures: keep the NAS and this application updated and use it on a trusted network as described above. Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text is in the public source repository (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: enabled audio sources are Bandcamp, SoundCloud, Twitch, Vimeo and Nico; Twitch is contacted at startup for source keys, and playing or searching sends the track identifier or query and the NAS public IP to the chosen service; Discord voice servers are contacted when the bot joins a voice channel. YouTube, HTTP and local-file sources are disabled, Prometheus and Sentry are off and no telemetry is sent. Root-start exemption: the start wrapper must run as root to seed application.yml with a random password into the TOS data folder and chown it to uid 322, then drops privileges with setpriv; the Lavalink server itself runs as the unprivileged lavalink user uid/gid 322

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: enabled audio sources are Bandcamp, SoundCloud, Twitch, Vimeo and Nico; Twitch is contacted at startup for source keys, and playing or searching sends the track identifier or query and the NAS public IP to the chosen service; Discord voice servers are contacted when the bot joins a voice channel. YouTube, HTTP and local-file sources are disabled, Prometheus and Sentry are off and no telemetry is sent.
