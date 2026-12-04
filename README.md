# htop-web — htop in your browser, read-only

htop-web shows the processes, CPU, memory, disk I/O and network of a Linux server in a web page — the screen you
know from `htop`, without an SSH session. It only reads: nothing on the page can stop or change a process.

![htop-web, htop view with the process tree](media/htop-tree.png)

- **Website:** https://htop-web-site.jambocheck.com
- **Live demo:** https://htop-web-demo.jambocheck.com
- **Source code:** https://github.com/jambotronwp-cell/htop-web (MIT)
- **Docker image:** https://hub.docker.com/r/jambotron/htop-web

## Try it

Take [`docker-compose.standalone.yml`](https://github.com/jambotronwp-cell/htop-web/blob/main/docker-compose.standalone.yml)
as `docker-compose.yml` on the server you want to watch:

```bash
docker compose up -d     # then http://127.0.0.1:8088
```

The page shows every process of the host with its command line and has no login: keep the port on `127.0.0.1`, or
put a reverse proxy with a login and HTTPS in front of it.

This repository is a copy of the htop-web site, also served by GitHub Pages.
Made by [Jambotron](https://jambotron.com).
