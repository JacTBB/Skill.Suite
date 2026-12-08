# SETUP.md - Run a full Skill Suite demo on a fresh Debian VM

Step-by-step commands to go from a blank Debian VM (Proxmox) to a working demo: platform, Gitea, Postgres,
SQL Server, Traefik, the judge images, and a judged submission you can watch in the UI.

Everything runs in Docker. The only things installed on the host are Docker, git, and the .NET 9 SDK (the judge
image scripts run `dotnet pack` on the host; the platform itself is built inside Docker).

> This file was written from the repository's compose files, scripts and READMEs. The commands are not yet
> verified on a clean VM - treat the first run as the test, and see **Troubleshooting** at the end.

Approximate time: 45-75 minutes, most of it image builds and downloads.

---

## 0. What you are building

```
 your workstation (browser)                    Debian VM (Docker)
 ┌───────────────────────┐   hosts file    ┌──────────────────────────────────────────────┐
 │ http://suite.skills.local ──────────────▶│ traefik :80  ──▶ skill-suite  :8080  (app)   │
 │ http://git.skills.local   ──────────────▶│              ──▶ gitea        :3000  (git)   │
 │ mssql.skills.local,1433   ──────────────▶│ traefik :1433 ─▶ mssql        :1433          │
 └───────────────────────┘                  │ postgres :5432   (platform + gitea DBs)      │
                                            │ app spawns judge containers via docker.sock  │
                                            └──────────────────────────────────────────────┘
```

Two compose stacks, started in this order, sharing the external network `skill-suite`:

| Stack | File | Services |
|---|---|---|
| Infra | `infra/compose.yaml` | postgres, traefik, gitea, mssql (+ optional dnsmasq, act-runner) |
| App | `compose.yaml` + `compose.override.yaml` (merged automatically) | skill.suite |

The demo uses the **development** stack (`compose.override.yaml`). It seeds a known admin login, accepts unsigned
webhooks (needed by the scripted end-to-end test) and mounts the sample session packages. Do not expose it to an
untrusted network. The production overlay is covered in section 12.

---

## 1. Create the VM (Proxmox)

Recommended:

| Setting | Value | Why |
|---|---|---|
| OS | Debian 12 (bookworm) or 13 (trixie), netinst, "SSH server" + "standard system utilities" only | |
| vCPU | 4 or more | .NET builds, SQL Server and judge containers run side by side |
| RAM | 12 GB (minimum 8 GB) | SQL Server container is capped at 3 GB; judge containers are capped at 4 GB each (`Webhook__JudgeMemoryLimit`) |
| Disk | 80 GB (minimum 50 GB) | .NET SDK images, judge images and the Gitea/Postgres/SQL Server volumes |
| **CPU type** | **`host`** | The Proxmox default (`kvm64`) lacks instruction sets SQL Server 2022 and .NET need. SQL Server crash-loops on it. |
| Network | bridged (vmbr0), so your workstation can reach it | |

You need outbound internet access: Docker Hub, `mcr.microsoft.com`, `ghcr.io`, nuget.org and github.com.

---

## 2. Base packages and Docker

Log in as a sudo-capable user (or `su -` to root first, and drop the `sudo`s). Docker comes from Docker's official apt
repository, because Debian's `docker.io` package lacks the compose v2 and buildx plugins.

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl gnupg git jq unzip libicu-dev
```

```bash
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/debian/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
```

```bash
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/debian $(. /etc/os-release && echo "$VERSION_CODENAME") stable" \
  | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
```

```bash
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

Let your user run docker without sudo. Log out and back in afterwards, or run `newgrp docker`:

```bash
sudo usermod -aG docker "$USER"
newgrp docker
```

Check it:

```bash
docker version
docker compose version
docker run --rm hello-world
```

> The app container mounts `/var/run/docker.sock` and spawns judge containers on the VM's daemon. Anyone who can
> reach the app's admin UI can therefore run containers on this VM. Keep the VM on a private network.

---

## 3. Install the .NET 9 SDK on the host

`judging/build-images.sh` runs `dotnet pack` on the host to produce the offline NuGet packages that the judge
images restore from. `judging/global.json` pins SDK `9.0.202` with `rollForward: latestFeature`, so any 9.0.2xx or
newer 9.0.x SDK works. The platform's own .NET 10 SDK is not needed on the host.

```bash
curl -fsSL https://dot.net/v1/dotnet-install.sh -o /tmp/dotnet-install.sh
chmod +x /tmp/dotnet-install.sh
/tmp/dotnet-install.sh --channel 9.0
```

```bash
echo 'export DOTNET_ROOT=$HOME/.dotnet' >> ~/.bashrc
echo 'export PATH=$PATH:$HOME/.dotnet' >> ~/.bashrc
echo 'export DOTNET_CLI_TELEMETRY_OPTOUT=1' >> ~/.bashrc
source ~/.bashrc
dotnet --version        # expect 9.0.x
```

---

## 4. Clone the repository

```bash
cd ~
git clone https://github.com/BenceLakos/Skill.Suite.git
cd Skill.Suite
git status -sb          # expect: ## main...origin/main
```

If the repository is private, git asks for a username and password. Use a GitHub personal access token with
`repo` read scope as the password, or clone over SSH after adding a key to your GitHub account.

All remaining commands run from this folder (`~/Skill.Suite`) unless a step says otherwise.

```bash
chmod +x judging/build-images.sh judging/tools/*.sh judging/verification/verify.sh \
         judging/verification/e2e/*.sh infra/runner-token.sh scripts/*.sh
find judging -name '*.sh' -exec chmod +x {} +
```

---

## 5. Choose the hostname scheme and configure `.env` files

The stack's URLs are `git.<DOMAIN>`, `suite.<DOMAIN>`, `traefik.<DOMAIN>` and `mssql.<DOMAIN>`. Use a fixed
`DOMAIN` so your workstation's browser reaches Gitea under the same name Gitea writes into its clone URLs. With the
default `localhost`, `git.localhost` resolves only on the VM itself, and Gitea's login redirects would send your
browser to the wrong place.

This guide uses `DOMAIN=skills.local`. Set the VM's IP once:

```bash
export VM_IP=$(hostname -I | awk '{print $1}')
echo "VM IP: $VM_IP"
```

### 5.1 `infra/.env`

Two values are mandatory. Compose refuses to start any infra service without them, even just
`postgres gitea`, because it interpolates the whole file.

```bash
cp infra/.env.example infra/.env
```

Generate the Traefik dashboard credential (user `admin`, password `DemoPass-123`). The hash is single-quoted
because it contains `$`:

```bash
HASH=$(docker run --rm httpd:2.4-alpine htpasswd -nbB admin 'DemoPass-123')
sed -i "s|^TRAEFIK_DASHBOARD_USERS=.*|TRAEFIK_DASHBOARD_USERS='${HASH}'|" infra/.env
```

Set the SQL Server `sa` password (8+ characters, three of upper/lower/digit/symbol; a weak one makes SQL Server
restart-loop with the reason visible only in `docker logs`). It is applied on first boot only:

```bash
sed -i "s|^MSSQL_SA_PASSWORD=.*|MSSQL_SA_PASSWORD='Sa-Demo-Passw0rd!'|" infra/.env
```

Set the domain and the LAN IP (only used by the optional DNS profile, but harmless):

```bash
sed -i "s|^DOMAIN=.*|DOMAIN=skills.local|" infra/.env
sed -i "s|^HOST_LAN_IP=.*|HOST_LAN_IP=${VM_IP}|" infra/.env
```

Check the three lines you edited. They must not be empty:

```bash
grep -E '^(DOMAIN|TRAEFIK_DASHBOARD_USERS|MSSQL_SA_PASSWORD)=' infra/.env
```

### 5.2 Root `.env` (for the app stack)

The development app stack needs only the domain, so that Traefik routes `suite.skills.local` to the app. The
`SKILLSUITE_*` values in `.env.example` belong to the production overlay and are not needed here.

```bash
echo 'DOMAIN=skills.local' > .env
```

### 5.3 Name resolution

On the **VM** (so `curl` and scripts resolve the names):

```bash
echo "127.0.0.1 git.skills.local suite.skills.local traefik.skills.local mssql.skills.local" | sudo tee -a /etc/hosts
```

On your **workstation** (so your browser resolves them), add one line using the VM's IP:

- Linux/macOS: `/etc/hosts`
- Windows: `C:\Windows\System32\drivers\etc\hosts` (edit as Administrator)

```
<VM_IP>  git.skills.local suite.skills.local traefik.skills.local mssql.skills.local
```

Containers do not need this. Traefik holds the same names as network aliases inside Docker.

---

## 6. Build the judge images

The platform runs judge containers with `docker run` and **no `--pull`**. The images must already exist on the VM's
daemon, or runs fail with exit code 125/127.

Minimum for the demo: the base image, the smoke image (fixed output, proves the wiring), the test fixture, and the
Fibonacci sample session (a real judge).

```bash
judging/build-images.sh base smoke fixture fibonacci
```

This builds, in order:

| Image | Purpose |
|---|---|
| `skill-suite-judge-base:9.0` | shared judge shell contract; its self-test runs as part of the build |
| `skill-suite-judge-smoke:1` | fixed event stream, ignores the submission |
| `judge-fixture:1` | verification kit, white-box |
| `fibonacci-judge:1` | worked example white-box session |

Expect 10-20 minutes the first time. For everything, including the slow black-box fixture and its mutation
testing, run `judging/build-images.sh` with no arguments. `judging/build-images.sh list` shows the targets.
`SKIP_TESTS=1` skips the per-image self-tests.

Confirm:

```bash
docker images | grep -E 'judge'
```

Optional acceptance gate: runs the fixture image against every persona (honest, broken, malicious) and diffs the
results against the expected output. No platform needed. Takes a few minutes:

```bash
judging/verification/verify.sh fixture
```

---

## 7. Start the infrastructure

Start only the services the demo needs. `act-runner` (Gitea Actions CI) is deliberately left out. It restart-loops
until it has a registration token, and the demo does not use CI.

```bash
docker compose -f infra/compose.yaml up -d postgres traefik gitea mssql
```

Wait for healthy status. Gitea takes about a minute; SQL Server up to about two:

```bash
docker compose -f infra/compose.yaml ps
```

Checks:

```bash
docker exec skill-suite-postgres pg_isready -U skillsuite -d skillsuite     # accepting connections
curl -sf http://localhost:3000/api/healthz && echo " gitea ok"
docker inspect --format '{{.State.Health.Status}}' skill-suite-mssql        # healthy
```

If `skill-suite-mssql` never becomes healthy, see Troubleshooting (CPU type, memory, weak password).

---

## 8. Set up Gitea

### 8.1 Installer page

Open <http://git.skills.local> from your workstation. If Gitea shows the **Initial Configuration** page, scroll down and
click **Install Gitea**. The database and URL fields are already filled in from the compose environment, so don't
change anything. If it goes straight to a normal landing page, skip this.

### 8.2 Admin user and token

The platform needs a Gitea administrator's credential in order to create organisations, repositories and webhooks.
Create the admin from the CLI:

```bash
docker exec -u git skill-suite-gitea gitea admin user create \
  --admin --username giteaadmin --password 'Gitea-Demo-123!' \
  --email giteaadmin@example.invalid --must-change-password=false
```

Generate a personal access token for it, for the platform's Credentials page. Save the printed value:

```bash
docker exec -u git skill-suite-gitea gitea admin user generate-access-token \
  --username giteaadmin --token-name skill-suite --scopes all --raw
```

The platform's credential secret format is `username:token`, so you will enter it as:

```
giteaadmin:<the token printed above>
```

---

## 9. Start the platform

```bash
docker compose up -d --build skill.suite
```

This merges `compose.yaml` with `compose.override.yaml` automatically. The first build downloads the .NET 10 SDK
and restores everything, so allow 5-10 minutes. Watch it come up:

```bash
docker compose logs -f skill.suite
```

Look for `Seeded admin user admin` and `TestRunWorker started with 2 concurrent slot(s)`. Stop following with
Ctrl+C. EF migrations are applied on boot. Then:

```bash
curl -sf -o /dev/null -w '%{http_code}\n' http://localhost:8080/Account/Login     # expect 200
curl -sf -o /dev/null -w '%{http_code}\n' http://suite.skills.local/Account/Login # expect 200 via Traefik
```

Open <http://suite.skills.local> (or `http://<VM_IP>:8080` as the direct fallback) and sign in:

| | |
|---|---|
| Username | `admin` |
| Password | `Admin1234!` |

These come from `Skill.Suite/appsettings.Development.json` (`Seed:Admin`). `judging/verification/e2e/MANUAL.md` says
there is no default admin and tells you to add one to the override. That is outdated for this stack, because
`compose.yaml` runs the app in `Development` and the seed above applies.

---

## 10. Prove the chain end to end (scripted)

`run-e2e.sh` provisions a Gitea org, repository and webhook, inserts a competitor and an Active session with SQL,
pushes a commit, waits for the judged run, and asserts on the results.

### 10.1 Smoke judge (proves platform wiring)

```bash
judging/verification/e2e/run-e2e.sh skill-suite-judge-smoke:1 alice
```

A pass ends with a green summary: run `Completed`, fixtures present, unit results, aspects, and the log download.
Re-running is safe.

### 10.2 Real white-box judge (Fibonacci, partial submission)

```bash
E2E_PERSONA=judging/samples/fibonacci-session/submissions/partial \
  judging/verification/e2e/run-e2e.sh fibonacci-judge:1 fibonacci-alice
```

Expect about **16 of 20** tests passing for the `partial` submission and exit 0. In a white-box session red tests are
a result, not a failed run. For `submissions/complete`, expect 20/20.

Other personas to try with `judge-fixture:1`:

```bash
ls judging/verification/personas/fixture/
E2E_PERSONA=judging/verification/personas/fixture/red \
  judging/verification/e2e/run-e2e.sh judge-fixture:1 bob
```

Then open <http://suite.skills.local>, sign in as `admin`, and open **Test runs** to see these runs.

---

## 11. Walk through the real flow in the UI

This is the path the scripts skip: credentials, session Start provisioning organisations/repositories/webhooks
with **signed** hooks, and the competitor's own login and view. The menu names are from the source tree
(Credentials, Docker images, Competitors, Sessions, Starter packages, Test runs); labels may differ slightly.

Sign in as `admin` at <http://suite.skills.local>.

1. **Credentials**
   - Add a credential of kind **Gitea**, with secret `giteaadmin:<token from 8.2>`.
   - Optional: add a **Microsoft SQL Server** credential for `sa` / `Sa-Demo-Passw0rd!` (the password from 5.1).
     It lets the Competitors page create SQL logins. The app reaches the server at `mssql,1433` on the Docker network.
2. **Docker images**: add the judge image record. Source **Pull**, image name `fibonacci-judge:1`, exactly as
   tagged locally. The session's judgement-image field is a dropdown fed from these records, even for a local image.
3. **Starter packages**: the dev stack mounts `judging/samples` read-only at `/starter-packages`, so uploads fail
   here by design. Browse it and confirm `fibonacci-session/competitor-start` is listed.
4. **Competitors**: create one, e.g. username `carol`. Creating a competitor also creates its Gitea user (via the
   Gitea credential) and a platform login. Note the generated or entered password.
5. **Sessions**: create a session.
   - Judgement image: the record from step 2.
   - Git credential: the Gitea credential from step 1.
   - Template folder: `/starter-packages/fibonacci-session/competitor-start`
   - Starts at in the past, ends in the future.
   - Make sure it is the **only Active session**. The webhook picks the earliest-started Active one. If the
     scripted E2E session from section 10 is still Active, close it first.
   - Press **Start**. This creates the Gitea organisation, the template repository, one repository per
     competitor, and a signed push webhook. Errors are shown on the page. Re-pressing Start is the documented
     repair and is idempotent.
6. **Push a submission** as the competitor. Use the clone URL shown in the UI or Gitea (`http://git.skills.local/...`):

   ```bash
   git clone http://git.skills.local/<org>/<competitor>.git /tmp/carol && cd /tmp/carol
   cp -R ~/Skill.Suite/judging/samples/fibonacci-session/submissions/partial/. .
   git add -A && git -c user.name=carol -c user.email=carol@competitors.local commit -m "first submission"
   git push origin HEAD:main
   ```

   Git asks for the competitor's Gitea credentials. Look up the password you set in step 4.
7. **Observe**
   - As admin, **Test runs**: the run moves Cloning, Running, Completed (live-refreshing). Open it for fixtures,
     per-test results, aspects and the staff `events.jsonl` download.
   - Sign out and sign in as the competitor: they see a score **bucket**, never the raw judge output or numbers.
8. **Extra checks** (details in `judging/verification/e2e/MANUAL.md`, section 7):
   - **Supersede**: push twice quickly. The first run ends `Cancelled`.
   - **Judge again / Cancel / Reprocess** buttons on a run.
   - **Timeout**: use the `slow` persona and expect `Failed` with a timeout reason.
   - **Parallel judging**: two competitors pushing at once with `Webhook__MaxConcurrentRuns=2`.

---

## 12. Optional extras

### 12.1 Run the unit tests

Judging layer (host SDK 9, run from `judging/` because `global.json` resolves from the current directory):

```bash
cd ~/Skill.Suite/judging && dotnet test -c Release
```

Platform tests (.NET 10, in a container so no host SDK is needed):

```bash
cd ~/Skill.Suite
docker run --rm -v "$PWD":/src -w /src mcr.microsoft.com/dotnet/sdk:10.0 dotnet test Skill.Suite.sln -c Release
```

### 12.2 Rehearse the production configuration

The production overlay is used **instead of** `compose.override.yaml`. It sets `Production`, seeds the admin from `.env`,
requires webhook signatures (the scripted E2E will stop working because it creates unsigned sessions), caps judge
resources, adds a healthcheck and log rotation, and publishes only 8080.

Start from a **fresh database**, or delete the dev `admin` account. Seeding is first-boot-only, so the published
`admin` / `Admin1234!` pair survives in an existing volume.

```bash
cp .env.example .env
# edit .env: DOMAIN=skills.local, SKILLSUITE_ADMIN_USER, SKILLSUITE_ADMIN_PASSWORD
#   (12+ chars, upper, lower, digit, symbol, 4 distinct)
docker compose down
docker compose -f compose.yaml -f compose.production.yaml up -d --build
```

Starter packages then live in the `skill-suite-starter-packages` volume. Fill it from the **Starter packages** page, or:

```bash
scripts/starter-packages.sh push judging/samples/fibonacci-session
```

### 12.3 Backup and restore drill

Backs up Postgres, the DataProtection key ring (without it a restored database cannot decrypt any credential or
webhook secret) and optionally the workdir:

```bash
scripts/backup.sh --help
scripts/restore.sh --help
```

### 12.4 Gitea Actions CI (publishing the platform image from Gitea)

Not needed for the demo. The bootstrap order is: Gitea up and admin created, then `infra/runner-token.sh`, then
`docker compose -f infra/compose.yaml up -d`. `.gitea/workflows/publish-image.yml` documents the secrets and
variables it needs, and `scripts/gitea-push.sh` mirrors this checkout into Gitea and stores them.

### 12.5 DNS for other machines on the network

To make competitor laptops resolve `*.skills.local` without hosts-file edits, set `HOST_LAN_IP` (done in 5.1) and run
`docker compose -f infra/compose.yaml --profile dns up -d`. This takes over port 53 on the VM. On Debian with
`systemd-resolved`, set `DNS_BIND=${VM_IP}` in `infra/.env` first.

---

## 13. Stop, reset, tear down

Stop but keep data:

```bash
cd ~/Skill.Suite
docker compose down
docker compose -f infra/compose.yaml down
```

Full reset. This **deletes** the database, Gitea, SQL Server data and the DataProtection keys, which is the most
honest way to re-test from scratch:

```bash
docker compose down -v
docker compose -f infra/compose.yaml down -v
docker volume rm skill-suite-workdir skill-suite-keys 2>/dev/null || true
```

Always reset the database and the key volume together. A database with encrypted rows but a fresh key ring fails
at startup with "key not found in the key ring".

Start again later (no rebuild needed):

```bash
docker compose -f infra/compose.yaml up -d postgres traefik gitea mssql
docker compose up -d
```

Ports in use on the VM: 80 (Traefik), 1433 (SQL Server via Traefik), 3000 (Gitea), 2222 (Gitea SSH), 5432
(Postgres), 8080/8081 (app).

---

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| `required variable TRAEFIK_DASHBOARD_USERS is missing` or `MSSQL_SA_PASSWORD` | `infra/.env` not created or values empty (5.1). It applies to every infra command, even `up postgres`. |
| Traefik dashboard returns 401 for the right password | The htpasswd hash lost its single quotes, so compose mangled the `$` characters. Re-run the `sed` from 5.1. |
| `skill-suite-mssql` restarting or unhealthy | Check `docker logs skill-suite-mssql`. Usually (a) Proxmox CPU type is `kvm64`: change to `host` and reboot the VM; (b) too little RAM; (c) `sa` password fails the complexity policy. Changing the password after first boot does nothing to the server. Remove the `mssql-data` volume to re-initialise. |
| `range of CPUs is from 0.01 to 2.00, as there are only 2 CPUs available` | The VM has fewer CPUs than `MSSQL_CONTAINER_CPUS` (default 4). Set `MSSQL_CONTAINER_CPUS` to the VM's CPU count in `infra/.env`. On a small VM also lower `MSSQL_CONTAINER_MEMORY` (e.g. `2g`; keep it above `MSSQL_MEMORY_LIMIT_MB`). |
| `network skill-suite declared as external, but could not be found` | The infra stack was not started first (section 7). |
| `docker compose up --build` is slow or fails restoring packages | Needs internet access to `mcr.microsoft.com` and nuget.org. Retry. |
| App starts but `suite.skills.local` gives 404 from Traefik | The root `.env` is missing `DOMAIN=skills.local` (5.2). Recreate with `docker compose up -d`. Direct `http://<VM_IP>:8080` still works. |
| Browser can't open `git.skills.local` | Hosts entry missing on your workstation (5.3), or the VM firewall blocks port 80. |
| Gitea login redirects to `git.localhost` | `DOMAIN` was not set in `infra/.env` when Gitea first booted. Fix `infra/.env`, then `docker compose -f infra/compose.yaml down -v` and redo section 7. |
| Cannot log in as `admin` | Check `docker compose logs skill.suite \| grep -i seed`. The password must satisfy the dev policy (10+ characters, symbol). If the database was first created by a Production run, the dev seed never ran. |
| Run `Failed`, "container exited with code 125/127" | The judge image is not on the VM's daemon, because `docker run` never pulls. Rebuild it (section 6). |
| Webhook returns 409, no run created | No Active session, or several, and the earliest-started one is not yours. |
| Run created but no competitor attached | The repository name must equal `Competitor.Username` exactly (last path segment, `.git` stripped). |
| Webhook never arrives | The webhook target must be `http://skill-suite:8080/webhooks/git` (the container name), never `localhost`. Gitea's allow-list already permits it. |
| Webhook returns 400 `InvalidSignature` | Expected in Production for an unsigned push. Only the dev override sets `Webhook__AllowUnsignedPushes=true`. |
| Run `Completed` with zero fixtures | Reported as `Failed` ("produced no test results"). The submission usually does not compile. |
| `pack-contracts.sh`: `dotnet: command not found` or SDK 9.0.2xx not found | Section 3 not done, or the shell was not reloaded. Run `source ~/.bashrc`. |
| `NU1101` while building a session image | `pack-contracts.sh` has not run. `build-images.sh` runs it for you. |
| `permission denied` on `/var/run/docker.sock` | Run `newgrp docker` or log out and in after `usermod -aG docker` (section 2). |
| Port 80 or 1433 already in use | Set `TRAEFIK_HTTP_PORT` / `MSSQL_PORT` in `infra/.env`. Then the URLs need the port, e.g. `http://suite.skills.local:8088`. |
| act-runner restarting | Expected if started without a token. It isn't part of the demo, so leave it off (section 7 starts named services only). |

Useful logs:

```bash
docker compose logs -f skill.suite
docker logs -f skill-suite-gitea
docker logs -f skill-suite-traefik
docker logs skill-suite-mssql
```

## Reference documents

| Document | What it covers |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Architecture, conventions and commands for the platform |
| [`judging/README.md`](judging/README.md) | Judging layer, event protocol, session authoring |
| [`judging/verification/e2e/README.md`](judging/verification/e2e/README.md) | Scripted end-to-end kit |
| [`judging/verification/e2e/MANUAL.md`](judging/verification/e2e/MANUAL.md) | Manual walkthrough and the "things that will bite you" table |
| [`judging/samples/fibonacci-session/README.md`](judging/samples/fibonacci-session/README.md) | Worked white-box session |
| [`judging/docker/judge-base/README.md`](judging/docker/judge-base/README.md) | Judge environment contract and exit codes |
| [`docs/readiness.md`](docs/readiness.md) | Known gaps before a real competition |
| `infra/.env.example` | Every infra setting, documented inline |
| `.env.example` | Production overlay settings |
