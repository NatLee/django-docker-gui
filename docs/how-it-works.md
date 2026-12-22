[Back to the README](../README.md)

# How it works

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/architecture-dark.webp">
    <img src="images/architecture-light.webp" alt="The browser talks to the d-docker-web container on port 8000: HTTP /api/... with a Bearer JWT and WebSockets /ws/... with a token.&lt;base64&gt; subprotocol. Inside, supervisord runs Django runserver on Daphne (pages, REST API, WebSockets) and rqworker default (container actions, run and remove images); the Terminal page is bash on a pty in the same container. The container sends jobs to Redis (d-docker-redis) and gets job events back, and calls the Docker daemon through /var/run/docker.sock, which runs your containers and searches and pulls from Docker Hub" width="900">
  </picture>
</p>

`docker compose up` starts two containers:

- **`d-docker-web`** runs two programs under supervisord: `manage.py runserver` (served by Daphne, so the
  same process answers the pages, the REST API and the WebSockets) and `manage.py rqworker default`, which
  does the Docker calls that can take a while. The host's `/var/run/docker.sock` is mounted into it.
- **`d-docker-redis`** holds the job queue and passes job events from the worker to every open page.

The pages are plain HTML and JavaScript. After you log in, the browser keeps a JWT (a signed login
token) in localStorage and sends it with every API call, and as a WebSocket subprotocol
`token.<base64>` when it opens a socket, because browsers can't add headers to WebSockets.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/terminal-session-dark.webp">
    <img src="images/terminal-session-light.webp" alt="Sequence of a console session: 1 the browser opens /ws/console/ with the subprotocols container.&lt;id&gt; and token.&lt;base64 JWT&gt;, SimpleJWT checks the token and the server accepts with container.&lt;id&gt;; 2 the shell message makes the server call exec_create with sh -c that writes its PID to /tmp/django-docker-gui-&lt;uuid&gt;.pid and becomes bash or sh, then exec_start with tty=True and socket=True for a raw stream; 3 keys go up as pty_input; output bytes are decoded as UTF-8 in order and written to xterm.js; 4 resizing sends pty_resize, which becomes exec_resize; 5 closing the tab runs kill -HUP on that PID, removes the file and shuts the stream down" width="900">
  </picture>
</p>

**Console** starts a shell with `docker exec`: bash, or sh when the image has no bash (Alpine). The shell
writes its PID to a file first, so that closing the tab can end it again; Docker itself has no call for
that, and a shell left behind keeps running. **Attach** connects to the container's main process instead,
the way `docker attach` does: resizing is ignored there because that terminal is shared, and closing the
tab leaves the process alone. **Terminal** is the same kind of session with bash on a pseudo-terminal in
`d-docker-web` itself.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="images/jobs-dark.webp">
    <img src="images/jobs-light.webp" alt="Sequence of a container action: 1 Restart posts to /api/containers/start-stop-remove with id and cmd, the server queues container_action_task on Redis and answers with a task_id, and sends WAITING so the row shows Waiting; 2 rqworker calls container.restart(); 3 RESTARTED arrives on /ws/notifications/ and the page shows a toast and reloads the list, or FAILED with the daemon's reason as a red toast; 4 the Docker Hub page searches through GET /api/browse, which is the daemon's docker search; 5 Pull streams docker pull progress over /ws/pull-image/" width="900">
  </picture>
</p>

Start, stop, restart and remove go through the job queue, so the page answers at once and shows
**Waiting** on that row; the Images page's Run and Remove are jobs too. When the worker is done, every
open Containers or Images page gets the result over `/ws/notifications/`: a toast and a fresh list, or a red toast with
Docker's reason when it failed (removing a running container, say). The Docker Hub page asks the Docker
daemon to search, the same search `docker search` runs, and streams `docker pull` progress into its
dialog.
