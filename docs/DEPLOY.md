# Deploy

`ui.korinets.work` is served from `ByteTora`, the Vultr Tokyo host that also
runs the book, the portfolio, and the game. The host reference — accounts,
units, Caddy, DNS — lives in the book repo's
[`docs/INFRASTRUCTURE.md`](https://github.com/yentsun/book/blob/main/docs/INFRASTRUCTURE.md);
this file covers only the design books site.

## What runs

| Item | Value |
|---|---|
| Host | `bytetora`, Vultr `nrt`, `198.13.33.187`, Ubuntu 22.04 |
| Clone | `/srv/ui-design-books`, owned by `ui-design-books` (`750`) |
| Web root | `/srv/ui-design-books/public` |
| Server | Caddy `file_server` — no unit, no listener |
| Public URL | `https://ui.korinets.work` — Caddy terminates TLS and serves the web root |
| Repository | <https://github.com/yentsun/ui-design-books> (public) |
| Deploy key | `/var/lib/ui-design-books/.ssh/id_ed25519`, read-only deploy key titled `ui-design-books@bytetora (design books)` |
| DNS | `ui` `A` `198.13.33.187` in the `korinets.work` Aliyun zone, record `2136037163740524544` |

`caddy` is in the `ui-design-books` group so it can read the clone; the group
change was applied with a Caddy restart because a reload keeps the process's
old supplementary groups.

Legacy `/ui/` and `/ui/<book>/` URLs on `korinets.work` redirect to the same
paths here through a `handle_path /ui*` block in the `korinets.work` Caddy
site.

## Deploy

One command from the workstation:

```sh
ssh qvctuqpngh@198.13.33.187 'sudo -n ui-deploy'
```

The wrapper (`scripts/deploy_ui.sh` in the book repo, installed on the host as
`/usr/local/bin/ui-deploy`) refuses to run as a non-root caller, then pulls
`git@github.com:yentsun/ui-design-books.git` with the service account's
read-only deploy key. There is no install, build, or restart: the pull either
advances the served files or fails and leaves the previous ones in place. Only
commits pushed to `main` deploy: the pull is `--ff-only` and fails if the host
checkout has diverged.

## Caddy

The `ui.korinets.work` site block in `/etc/caddy/Caddyfile`:

```caddyfile
ui.korinets.work {
	encode zstd gzip
	root * /srv/ui-design-books/public
	@revalidate path / /glyph* /industrial-gouache* /little-shop* *.html *.js *.css
	header @revalidate Cache-Control "no-cache"
	file_server
}
```

`file_server` resolves `/` to `public/index.html` and directory URLs such as
`/glyph/` to `public/glyph/index.html`, so no rewrite rules are needed. HTML,
modules, and stylesheets revalidate on every request; fonts and images may be
cached.

## Initial setup (what was done)

1. Created the public GitHub repo `yentsun/ui-design-books` and pushed `main`.
2. On ByteTora: created the system account `ui-design-books` (`/var/lib/ui-design-books`,
   nologin shell), generated `/var/lib/ui-design-books/.ssh/id_ed25519`
   (`ui-design-books@bytetora (design books)`), seeded `known_hosts` from the
   existing `korinets-work` account, and added the public half as a read-only
   deploy key on the repo.
3. Created `/srv/ui-design-books` (`750`) and cloned the repo as
   `ui-design-books` over SSH.
4. Added `caddy` to the `ui-design-books` group.
5. Added the `ui.korinets.work` site block and the `korinets.work` `/ui*`
   redirect, backed up `/etc/caddy/Caddyfile`, validated with `caddy validate`,
   and restarted Caddy.
6. Installed `/usr/local/bin/ui-deploy` from the book repo's
   `scripts/deploy_ui.sh`.
7. Added the `ui` `A` record in the `korinets.work` Aliyun DNS zone.

## Verify

```sh
ssh qvctuqpngh@198.13.33.187 'sudo -n systemctl is-active caddy'
curl -sS -o /dev/null -w '%{http_code} %{ssl_verify_result}\n' https://ui.korinets.work/
curl -sS -o /dev/null -w '%{http_code}\n' https://ui.korinets.work/glyph/
curl -sS -o /dev/null -w '%{http_code}\n' https://ui.korinets.work/industrial-gouache/
curl -sS -o /dev/null -w '%{http_code}\n' https://ui.korinets.work/little-shop/
curl -sS -o /dev/null -w '%{http_code} %{redirect_url}\n' https://korinets.work/ui/glyph/
```

Expected: `active`, `200 0`, `200`, `200`, `200`, and `301` redirecting to
`https://ui.korinets.work/glyph/`.

## Rollback

Revert the offending commit on `main`, push, and run `ui-deploy`; Caddy serves
whatever the clone holds, so there is no build that can fail. If a Caddy change
is at fault, restore the previous site block and reload Caddy.

## When the pull fails

- **`Permission denied (publickey)`** — the deploy key is missing or was
  revoked. Confirm the service account can authenticate:

  ```sh
  ssh qvctuqpngh@198.13.33.187 'sudo -n runuser -u ui-design-books -- ssh -T git@github.com'
  ```

  A working key answers `Hi yentsun/ui-design-books!`. To replace it, generate
  a new keypair for `ui-design-books`, add the public half as a read-only
  deploy key on the repo, and seed `known_hosts` from `ssh-keyscan github.com`.

- **`Not possible to fast-forward`** — the host checkout diverged. Reset it to
  the remote, then deploy again:

  ```sh
  ssh qvctuqpngh@198.13.33.187 'sudo -n runuser -u ui-design-books -- git -C /srv/ui-design-books fetch origin && sudo -n runuser -u ui-design-books -- git -C /srv/ui-design-books reset --hard origin/main'
  ```
