[Back to the README](../README.md)

# Using and configuring it

## Using it

- **Containers**: every container on the host, running or not. Console and Attach open a terminal in a
  new tab; Start, Stop, Restart and Remove run as jobs (see [How it works](how-it-works.md)). The dot next to the title is green
  while the page is connected for job events.
- **Images**: every image with its size. Run starts a new container from it in the background (with a
  TTY); Remove deletes the image.
- **Docker Hub**: search, then Pull with an optional version (empty means `latest`).
- **Terminal**: a shell in `d-docker-web` itself, the container with the Docker socket.

<p align="center">
  <img src="images/screenshot-console.webp" alt="A console in the nginx container: nginx -v, uptime, and printf printing 你好 from the container's hostname" width="900">
</p>

<p align="center">
  <img src="images/screenshot-docker-hub.webp" alt="The Docker Hub page: a search for redis, with results showing name, description, star count, an Official badge and a Pull button" width="900">
</p>

In a terminal, Ctrl+C copies when you've selected text (Cmd+C on a Mac) and is sent to the shell
otherwise. The terminal follows the size of the window.

## Configuration

Everything is set in `.env` next to `docker-compose.yml` (see `.env.example`):

| Variable | Default | What it does |
|---|---|---|
| `DJANGO_SECRET_KEY` | none, required | Signs sessions and login tokens. Anyone who knows it can log in as anyone. |
| `DJANGO_DEBUG` | `0` | `1` shows Django's debug pages and serves edited static files without a restart. |
| `DJANGO_ALLOWED_HOSTS` | `*` | Host names the site answers to, comma-separated. WebSockets must come from a page on one of them. |

`docker-compose.yml` also sets `REDIS_URL` (`redis://redis:6379`). The app finds Docker the way the Docker
CLI does (`DOCKER_HOST` and friends, otherwise `/var/run/docker.sock`).

Good to know:

- **Port**: 8000 on all interfaces. To keep it to this machine, change the mapping in
  `docker-compose.yml` to `"127.0.0.1:8000:8000"`.
- **Logs**: `docker logs d-docker-web` shows the web server, the WebSocket consumers and the worker.
- **Data**: `./src` is mounted into the container (handy for hot reload), so the SQLite database with the
  users ends up in `src/db.sqlite3`.
- **Admin pages** (superusers, like everything else): Django admin at `/api/__hidden_admin/`, the RQ queue at
  `/api/__django-rq/`, the API docs at `/api/__hidden_swagger` and `/api/__hidden_redoc`.
- **Logins** last 60 hours (refresh token: 1 day). Changing `DJANGO_SECRET_KEY` logs everyone out.
