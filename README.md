# infra-configs

Config templates I copy between servers. None of them are meant to be used
as-is: read the comments, change the names, then deploy.

| Path | What |
| --- | --- |
| `nginx/reverse-proxy.conf` | TLS termination + proxy headers for a single upstream |
| `nginx/websocket.conf` | WebSocket upgrade with a long idle timeout |
| `docker/compose-postgres.yml` | Postgres with a healthcheck and a persistent volume |
| `docker/compose-redis.yml` | Redis with password, LRU ceiling and AOF persistence |
| `systemd/app.service` | Hardened unit for a statically linked Go binary |
| `logrotate/app` | Rotation policy that plays well with the unit above |

## Conventions

- Placeholders are written `CHANGEME` so a grep finds them all.
- No secrets in the files. Use `EnvironmentFile=` or a docker secret.
- Every file has a comment explaining the non-obvious directive.

## Applying

```bash
sudo cp nginx/reverse-proxy.conf /etc/nginx/conf.d/app.conf
sudo nginx -t && sudo systemctl reload nginx
```

Always run the syntax check before reloading. A bad nginx config that passes
`nginx -t` is rare; a bad one that fails is common.

## License

MIT
