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

## Using yt-dlp

The `yt-dlp` service reads download URLs from `config/yt-dlp/urls`, one URL per line. If the file does not exist, copy the reference template:

```sh
cp config/yt-dlp/urls.exemple config/yt-dlp/urls
```

Add the video or playlist URLs you want to download to `urls`. Lines beginning with `#`, `;` or `]` are treated as comments and ignored.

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
