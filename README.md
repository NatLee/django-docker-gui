# Django Docker GUI

<p align="center">
  <a href="https://github.com/NatLee/django-docker-gui/actions/workflows/ci.yml"><img src="https://github.com/NatLee/django-docker-gui/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
  <img src="https://img.shields.io/badge/python-3.12-3776AB" alt="Python 3.12">
  <img src="https://img.shields.io/badge/django-5.2_LTS-0C4B33" alt="Django 5.2 LTS">
  <a href="./LICENSE"><img src="https://img.shields.io/github/license/NatLee/django-docker-gui" alt="License: MIT"></a>
</p>

A small web UI for Docker on one machine. Log in and you get your containers and images in a table, with buttons to start, stop, restart and remove them, and a real terminal in the browser for any running container.

<p align="center">
  <img src="docs/images/screenshot-containers.webp" alt="The Containers page: a table with name, image, ID, command and status of each container, and Console, Attach, Restart, Stop, Start and Remove buttons" width="900">
</p>

> **For superusers only.** The app holds the host's Docker socket, which amounts to root on the host, so
> only superuser accounts can log in. Keep it on a trusted machine or network, and don't put it on the
> internet as it is: see [Security](docs/security.md).

## What you can do

- **Containers**: see every one on the host; start, stop, restart or remove it.
- **Console**: open a shell inside a running container, or **Attach** to its own output.
- **Images**: run a new container from one, or remove it.
- **Docker Hub**: search and pull, with the progress as it downloads.
- **Stay up to date**: slow jobs run in the background, and every open page hears when they finish or why they failed.

<table>
  <tr>
    <td width="50%" valign="top">
      <img src="docs/images/gallery/console.webp" alt="A console in the nginx container: nginx -v, uptime, and printf printing 你好 from the container's hostname" width="100%">
      <br><b>Console</b><br>A shell in the nginx container, in a browser tab
    </td>
    <td width="50%" valign="top">
      <img src="docs/images/gallery/docker-hub.webp" alt="The Docker Hub page: a search for redis, with results showing name, description, star count, an Official badge and a Pull button" width="100%">
      <br><b>Docker Hub</b><br>Search, then pull
    </td>
  </tr>
</table>

It is Django with Channels for the WebSockets, RQ for the slow Docker calls, and xterm.js in the browser, all in two containers.

## Quick start

You need Docker with Compose on Linux (or Docker Desktop / WSL), because the app uses the Docker socket.

```bash
git clone https://github.com/NatLee/django-docker-gui.git
cd django-docker-gui

# A secret key for logins: compose refuses to start without one.
cp .env.example .env
sed -i "s|^DJANGO_SECRET_KEY=.*|DJANGO_SECRET_KEY=$(openssl rand -base64 48)|" .env

docker compose up -d --build
bash dev-create-superuser.sh admin 'pick-a-password'
```

Then open http://localhost:8000 and log in. The first start applies the database migrations and
collects the static files, which takes a few seconds. The script creates a superuser, the only kind of
account that can log in. Without arguments it creates `admin` with the password `1234`, which is only
good for a quick try on your own machine.

> **Several people on one machine?** Use [Dev Dock Manager](https://github.com/NatLee/dev-dock-manager) instead: it gives each person their own desktop container rather than the whole Docker daemon.

## Documentation

| Document | What's in it |
|---|---|
| [Using and configuring it](docs/usage.md) | Each page, the `.env` settings, ports, logs, data and login lifetime |
| [Security](docs/security.md) | Why only superusers, and what the app does to stay out of trouble |
| [How it works](docs/how-it-works.md) | Architecture, terminal sessions and background jobs, with diagrams |
| [Upgrading from an older checkout](docs/upgrading.md) | New `.env`, superusers only, Google sign-in removed |
| [Development](docs/development.md) | Tests, helper scripts, where things are |

## Related

[Dev Dock Manager](https://github.com/NatLee/dev-dock-manager) grew out of this project: the same Django
apps and WebSocket terminal, turned into a dashboard that hands out full Linux desktops (one
[dev-dock](https://github.com/NatLee/dev-dock) container per person) with noVNC and SSH. Django Docker GUI
itself started as a refactor of [MahmoudAlyy/docker-django-ui](https://github.com/MahmoudAlyy/docker-django-ui).

## License

[MIT](./LICENSE)
