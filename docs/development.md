[Back to the README](../README.md)

# Development

```bash
# Unit tests, in the same image the app runs in
docker build -t django-docker-gui .
docker run --rm -e DJANGO_SECRET_KEY=dev-only-secret-of-at-least-32-bytes django-docker-gui \
  sh -c "python manage.py collectstatic --noinput -v 0 && python manage.py test"

# With the stack running: tests against the real Docker daemon and Redis
# (they create and remove their own containers, django-docker-gui-live-*)
docker exec -e LIVE_TESTS=1 d-docker-web python manage.py test xterm.tests.test_live
```

- `bash dev-bash.sh`: a shell in `d-docker-web`.
- `bash dev-supervisorctl.sh`: restart or stop the web server or the worker.
- Set `DJANGO_DEBUG=1` in `.env` while you work on the JavaScript or CSS in `src/static/`; with debug off
  the files are collected once at start.
- CI runs the unit tests, then starts the stack with `docker compose up`, runs the live tests inside it,
  and goes through login, the API and a console session over a real WebSocket.
- The diagrams are HTML in `docs/images/src/`; the comment at the top of each file says how to render it.

Where things are: `src/xterm/` has the pages, the API (`views.py`), the jobs (`task.py`), the WebSocket
consumers (`consumers.py`), their token check (`ws_auth.py`) and the terminal sessions (`terminal.py`).
Who may use the app is `src/backend/access.py`, for every part of it. `src/static/js/` has the page scripts; `terminal-session.js` is the one
terminal all three terminal pages use.
