# Plexyfin

**Your media library, on your own hardware.**

![Plexyfin dashboard showing Continue Watching and Recently Added](docs/assets/plexyfin-dashboard.webp)

*Screenshots from a local Plexyfin instance with fictional demo media.* [Media Library screenshot](docs/assets/plexyfin-library.webp) · [Settings screenshot](docs/assets/plexyfin-settings.webp)

Plexyfin turns folders of movies, shows and music into a browser library with artwork, search and playback. It takes inspiration from Jellyfin’s self-hosting and Plex’s library experience.

[Run locally](#run-locally-with-docker) · [Run without Docker](#run-without-docker) · [Troubleshooting](#troubleshooting) · [Contributing](CONTRIBUTING.md)

| Library | Playback | Households |
| --- | --- | --- |
| Scan local folders and optionally look up artwork with TMDB. | Direct play compatible media, or transcode with FFmpeg when you need a different quality. | Separate accounts, watch history and resume points. |

## Run locally with Docker

You’ll need Docker with Compose and some local media. The steps below bind Plexyfin to your machine for first setup instead of exposing it to your network.

```bash
git clone https://github.com/lori28167/Plexyfin.git
cd Plexyfin
cp .env.docker .env
openssl rand -hex 32
```

1. Set `JWT_SECRET` in `.env` to the random value printed above. Leave `ENABLE_TUNNEL=false`.
2. In [`docker-compose.yml`](docker-compose.yml), replace the example media source paths with your own and keep their `:ro` suffixes. Change the port mapping from `3000:3000` to `127.0.0.1:3000:3000` for first run.
3. Start the server:

   ```bash
   docker compose up -d --build
   ```

4. Open [localhost:3000](http://localhost:3000), sign in with the first-run credentials (`admin` / `admin`), and change the password immediately. In Settings, scan the library if your media hasn’t appeared yet.

> [!CAUTION]
> Keep the instance local until the default password is replaced and a unique `JWT_SECRET` is set. Remote access is optional. Before making the service reachable outside your machine, review access controls and use HTTPS. The project includes a Cloudflare Tunnel Compose profile and optional ngrok integration; leave both disabled until local setup is complete.

## Run without Docker

Install Node.js (the project specifies 18 or newer), npm and FFmpeg. In the repository root, copy `.env.example` to `.env`. Set a unique `JWT_SECRET`, configure `MEDIA_PATHS` with absolute paths separated by commas, and leave tunneling disabled. The native server does not bind exclusively to loopback by default; restrict network access with your host firewall before starting a fresh instance.

```bash
npm run install-all
npm run build
npm start
```

Open [localhost:3000](http://localhost:3000) and change the first-run password as described above.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| Empty library | Check source paths and read permissions, then rescan in Settings. |
| Video won’t transcode | Check FFmpeg and ffprobe availability and free space in the transcode temp directory. |
| No artwork | Check `TMDB_API_KEY` if you enabled metadata lookup. |
| Server not responding | Check `docker compose logs plexyfin` or the native server log. The local health endpoint is `/api/health`. |

## Development

The [React frontend](frontend/) talks to a [Node.js/Express backend](backend/) backed by SQLite. After installing dependencies, run `npm run dev` and `npm run client` in separate terminals. The default database is `data/plexyfin.db`; keep a backup of your data before changing deployments.

The [project summary](PROJECT_SUMMARY.md) has more architecture and roadmap context.

Read the [contribution guide](CONTRIBUTING.md) or [report an issue](https://github.com/lori28167/Plexyfin/issues). Licensed under [MIT](LICENSE).

Made in Italy 🇮🇹
