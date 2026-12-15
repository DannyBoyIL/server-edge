# server-edge

The front door of the demo server: one Caddy that serves HTTPS for every app on it and forwards each
hostname to its app. The apps are separate projects and know nothing about each other or about this
one, except the name of the shared Docker network.

```
visitor ──HTTPS──▶ Caddy :443 (this project, ~/edge)
                     ├─ TALLY_DOMAIN      ──▶ tally:3000       (~/tally,      github.com/DannyBoyIL/Tally)
                     ├─ CROSSCHECK_DOMAIN ──▶ crosscheck:8000  (~/crosscheck, github.com/DannyBoyIL/Crosscheck)
                     └─ CULPRIT_DOMAIN    ──▶ culprit:8080     (~/culprit,    github.com/DannyBoyIL/Culprit)
                         Docker network "edge"
```

Why a project of its own: only one process can hold ports 80 and 443. When Caddy lived inside
Tally's compose file, adding a second app meant writing that app's hostname into Tally's settings.
Here each app only joins the `edge` network under its name, and adding an app is one block in the
[Caddyfile](Caddyfile).

## Setup (once, on the server)

```bash
docker network create edge
mkdir -p ~/edge                     # then copy compose.yml and Caddyfile here
cp .env.example .env && nano .env && chmod 600 .env
docker compose up -d
```

## Adding an app

1. In the app's compose file: join the external `edge` network with a name (a network alias).
2. Here: a block in the Caddyfile and its domain in `.env` and `compose.yml`.
3. `docker compose up -d` (a changed Caddyfile needs `docker compose restart caddy`).

## Operating it

```bash
docker compose logs -f caddy      # in ~/edge: certificates, upstream errors
docker compose restart caddy      # after editing the Caddyfile
```

Changes are rare, so they are deployed by hand: copy the changed file to `~/edge` and run the
command above.

## Moving Caddy out of Tally (once, December 2026)

Caddy used to run inside Tally's compose project. The order below never leaves Tally's deploy
pointing at a network that doesn't exist, and keeps the downtime to the seconds between steps 4a
and 4b. Run on the server unless marked "local".

1. The network, harmless on its own: `docker network create edge`
2. Local, from this repository: `scp -i <key.pem> compose.yml Caddyfile .env.example ubuntu@<ip>:edge/`
   (after `ssh ... 'mkdir -p edge'`), then on the server `cd ~/edge && cp .env.example .env && chmod 600 .env`
   and check the two domains in it.
3. Local, from Tally's branch that drops its Caddy: `scp -i <key.pem> deploy/compose.yml ubuntu@<ip>:tally/`
4. The switch, as one line:
   `cd ~/tally && docker compose up -d --remove-orphans && cd ~/edge && docker compose up -d`
   (a) Tally's app joins `edge` and its old Caddy is removed; (b) this Caddy takes ports 80 and 443
   and gets a new certificate within seconds.
5. Check: `curl -sI https://<TALLY_DOMAIN>` answers 200, and `docker compose logs caddy` in `~/edge`
   shows the certificate obtained. Crosscheck's site answers 502 until Crosscheck is deployed.
6. Merge Tally's pull request: its deploy copies the same compose file again, a no-op.
7. Later, the old certificate volumes: `docker volume rm tally_caddy-data tally_caddy-config`

To undo before step 6: in `~/edge` run `docker compose down`, then restore Tally's previous compose
file and Caddyfile (`git show main:deploy/compose.yml` and `main:deploy/Caddyfile` in Tally) to
`~/tally` and run `docker compose up -d` there.
