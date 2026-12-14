# sortarr for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for sortarr 0.9.0,
packaged unmodified from the official upstream Docker image.
Official site: https://github.com/Jaredharper1/Sortarr
Help / documentation: https://github.com/Jaredharper1/Sortarr/wiki
Source repository: https://github.com/fe2131-art/tos-sortarr
Publisher: fe2131-art

## Package contents

The submitted package (`sortarr-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `sortarr-fe2131art.lang`, `sortarr-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-sortarr#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the MIT licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-sortarr (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: this package sends no telemetry and performs no update checks. Sortarr only contacts the media servers you configure in Setup: Sonarr, Radarr, Plex, Jellyfin, Emby, Tautulli, Tracearr, Jellystat or Streamystats. It sends each server only its own API key and read-only queries about your library (titles, file metadata, playback history); it never sends your media files anywhere and never modifies your media or server settings. All traffic stays between this NAS and the servers you configure (local network unless you point it at a remote server). No analytics service is contacted. First start opens a setup page where you create the Basic Auth login; there are no default credentials. API keys you enter are stored as files under secrets/ in the app data folder. The connection is plain HTTP, so keep port 19216 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Sortarr project (Jared Harper).

## Licence

Upstream licence: MIT
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: this package sends no telemetry and performs no update checks. Sortarr only contacts the media servers you configure in Setup: Sonarr, Radarr, Plex, Jellyfin, Emby, Tautulli, Tracearr, Jellystat or Streamystats. It sends each server only its own API key and read-only queries about your library (titles, file metadata, playback history); it never sends your media files anywhere and never modifies your media or server settings. All traffic stays between this NAS and the servers you configure (local network unless you point it at a remote server). No analytics service is contacted. First start opens a setup page where you create the Basic Auth login; there are no default credentials. API keys you enter are stored as files under secrets/ in the app data folder. The connection is plain HTTP, so keep port 19216 on a trusted LAN only and never expose it directly to the internet. This package is not affiliated with or endorsed by the Sortarr project (Jared Harper).
