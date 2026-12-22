[Back to the README](../README.md)

# Security

This is a tool for one person or a small trusted team on one machine.

- **Only superusers can use it, everywhere.** Anyone who can open a Console can open one in
  `d-docker-web`, which has the Docker socket, and from there do anything on the host. So there's no point
  in smaller roles: the login, every API call, every WebSocket, the admin pages and the RQ pages all let in
  active superusers and nobody else. That rule lives in one place, `src/backend/access.py`. Other accounts
  get "No active superuser account found…" at login, the same answer as a wrong password, and someone who
  loses superuser is sent back to the login page with the reason. Only make people superusers if you'd give
  them root on the host.
- **Several people on one machine?** Use [Dev Dock Manager](https://github.com/NatLee/dev-dock-manager)
  instead: it gives each person their own desktop container rather than the whole Docker daemon.
- **Don't put it on the internet as it is.** It serves plain HTTP with Django's development server. If you
  need it from elsewhere, put it behind a reverse proxy with HTTPS and set `DJANGO_ALLOWED_HOSTS`.
- What it does to stay out of trouble: no default secret key, debug off, a superuser's valid token on every
  API call and every WebSocket, no cross-site API access (no CORS), text from
  containers and Docker Hub is escaped before it reaches the page, and every script from a CDN is pinned to
  one version and checked against its hash.
