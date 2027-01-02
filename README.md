# Media server

## Route media containers through NordVPN

The services in `media-docker-compose.yml` share Gluetun's NordVPN OpenVPN
network connection. Before starting them, copy `.env.example` to `.env` and
fill in the OpenVPN service credentials from your Nord Account (these are not
your regular account login credentials):

```sh
cp .env.example .env
```

`.env` is ignored by Git and must not be committed. Jellyfin remains available
from the LAN on port 8096, published by Gluetun. This does not provide inbound
access through NordVPN's VPN exit.

Every new application service added to `media-docker-compose.yml` must set
`network_mode: "service:gluetun"` and depend on Gluetun with
`condition: service_healthy` so its traffic also uses the VPN. Publish
application ports on the `gluetun` service, not on services sharing its
network namespace.

## Host storage

The media services use bind mounts under `/srv/media-server` on the Docker
host. Before deploying, create/populate the required path
`/srv/media-server/config/yt-dlp/urls`.
The options below can be overridden with Compose environment variables; when
unset, the defaults shown are used.

## Using yt-dlp

The `yt-dlp` service reads download URLs from
`/srv/media-server/config/yt-dlp/urls`, one URL per line. Create this file on
the Docker host, optionally by copying the repository's
`config/yt-dlp/urls.exemple` template there.

Add the video or playlist URLs you want to download to `urls`. Lines beginning with `#`, `;` or `]` are treated as comments and ignored.

The optional yt-dlp environment variables and their defaults are:

| Variable | Default |
| --- | --- |
| `YTDLP_DATE_AFTER` | `20261201` |
| `YTDLP_PLAYLIST_END` | `30` |
| `YTDLP_DURATION_MIN` | `180` seconds |
| `YTDLP_DURATION_MAX` | `10800` seconds |
| `YTDLP_OUTPUT_TEMPLATE` | `/library/youtube/%(uploader)s/%(title)s [%(id)s].%(ext)s` |

The duration bounds are combined with the existing live/upcoming video filters.
Thumbnail writing and marking videos as watched are always enabled.

Start the container from the repository root:

```sh
docker compose -f media-docker-compose.yml up -d --build yt-dlp
```

The container reads the URL list on startup and again every hour. To process an updated list immediately, restart the service:

```sh
docker compose -f media-docker-compose.yml restart yt-dlp
```

Downloads are saved under `library/youtube/`. The `config/yt-dlp/download_history.txt` archive prevents previously downloaded videos from being downloaded again. Both `urls` and `download_history.txt` are local files ignored by Git.

Follow the container output with:

```sh
docker compose -f media-docker-compose.yml logs -f yt-dlp
```

## Using sdm for music

The `sdm` service keeps the CLI available for manual downloads. Run a download,
choosing the folder name in the output path:

```sh
docker compose -f media-docker-compose.yml exec sdm sdm download "https://album-url" --output "/library/Artist - Year - Album"
```

This stores the album under
`/srv/media-server/library/music/Artist - Year - Album` on the Docker host.
Use `docker compose -f media-docker-compose.yml exec sdm sdm sync "/library/Artist - Year - Album"`
to update an existing download.
