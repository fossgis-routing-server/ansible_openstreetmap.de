# Role `osmbc` — DRAFT (containers)

Runs OSMBC rootless with Podman Quadlets: the app and its own PostgreSQL
in containers, a daily dump, nginx on the host in front. Written by the
OSMBC team for the FOSSGIS repository, modelled on the `mattermost` role;
adapt anything to your conventions.

OSMBC side: [docs/container.md](https://github.com/TheFive/osmbc/blob/master/docs/container.md)
explains every part; `docs/container/` there holds the same units as
generic examples. **This role is the source for the server**: a change to
the units here doesn't flow back, and the other way round.

Checked so far: `ansible-playbook --syntax-check`, `ansible-lint`
(profile production, `nginx_site`/`nginx` mocked), all templates
rendered with example values, the rendered config read by OSMBC's own
config loader together with an editorial file, the rendered units
accepted by Podman's Quadlet generator. Not yet run against a real
server.

## What it does

| Tasks | |
|---|---|
| `podman.yml` | `podman`, `passt`, `aardvark-dns` (container DNS: the app finds the database as `osmbc-db`), `uidmap`, `git`, `acl` from Debian (Podman 5.4 on Debian 13; ≥ 5.0 needed) |
| `user.yml` | ordinary user `osmbc` (only those get `/etc/subuid` ranges), linger, folders |
| `config.yml` | stop if a required setting is missing or `osmbc__extra_config` repeats a template key (all named at once), technical config from the template, check that the editorial config is there, Podman secret with the DB password |
| `image.yml` | `podman build` from the git tag `osmbc__version`, once per version |
| `quadlets.yml` | units into `/etc/containers/systemd/users/<uid>/` (root-owned), timer into the user's systemd folder |
| `database.yml` | start the DB; **new instance**: create tables + first user; **update**: dump first; always: `createdb.js --updateIndex` (adds missing indexes/keys/tables, does nothing otherwise) and, from OSMBC 4.15.0, `migrate-data.js` (one-time data changes of a release, does nothing when done) |
| `start.yml` | start OSMBC, enable the backup timer |
| `main.yml` | the above + nginx site (`osmbc_nginx.conf.j2`, as in the earlier draft) |

Everything that runs as the service user uses `become_user: osmbc` with
`XDG_RUNTIME_DIR=/run/user/<uid>` (needed for `systemctl --user` and
rootless Podman). Generated Quadlet services can't be `enabled`; their
`[Install] WantedBy=default.target` starts them at boot.

Layout:

```text
/srv/osmbc/config/   config.production.yaml (Ansible), config.editorial.yaml (editors)   -> backup
/srv/osmbc/data/     cache, public profiles, mail/export log
/srv/osmbc/db/       PostgreSQL files                                          -> NOT backup
/var/backups/osmbc/  daily osmbc-<time>.dump (pg_dump -Fc) + config.editorial-<time>.yaml, 14 days -> backup
```

`db/` is created 0700 and handed to the image's `postgres` user (uid
999 inside, a sub-uid outside) by `:U`; the database container runs as
`User=postgres`. Look into it with `podman unshare ls -ln /srv/osmbc/db`
as `osmbc`.

## Variables

**Secrets (private/):**

| Variable | Old server config | Note |
|---|---|---|
| `osmbc__db_password` | – | **required**, choose a new random value yourself (e.g. `openssl rand -hex 32`); the role does not generate it; only between the containers |
| `osmbc__session_secret` | `SessionSecret` | keep the old value, else everybody logs in again |
| `osmbc__oauth_client_id` | `auth.openstreetmap_oauth20.clientID` | |
| `osmbc__oauth_client_secret` | `auth.openstreetmap_oauth20.clientSecret` | |
| `osmbc__deepl_auth_key` | `DeeplProConfig.authKey` | |
| `osmbc__anthropic_api_key` | `FirstDraftConfig.apiKey` | Claude |
| `osmbc__api_keys` | `apiKeys` | map key → user/description (API, blog sync) |
| `osmbc__slacktool` | `slacktool` | Mattermost incoming webhooks, name → URL, e.g. `{ mattermost: "https://<server>/hooks/<id>" }`; take the old block 1:1 (the names are referenced by the admin config `slacknotification`) |
| `osmbc__smtp` | `SMTP` | options of nodemailer's `createTransport`, e.g. `{ host: …, port: 465, secure: true, auth: { user: …, pass: … } }`; take the old block 1:1; `{}` = mails only go to the mail log |

Variable names are lower case like `mattermost__…`. During the test phase
leave `osmbc__slacktool` and `osmbc__smtp` empty and
`osmbc__transition_enabled: false`.

The old config's `slack` block is **not** taken over: OSMBC 4.14.0 and
later refuse to start when the config holds it (Mattermost collecting
was removed). There is no `osmbc__slack` any more.

**Settings OSMBC requires** (it refuses to start without them; take the
values from the old server's `config.production.yaml`):

| Variable | Old server config | Default |
|---|---|---|
| `osmbc__app_name` | `AppName` | – (required) |
| `osmbc__feature_image_base_url` | `"Feature Image Base URL"` | – (required) |
| `osmbc__media_folder` | `"media folder"` (`local`, `remote`, `externally mirrored`) | – (required) |
| `osmbc__user_agent` | `User-Agent` | `OSMBC/<version> (+<url>)`; take the old value: some sites refuse unknown agents, a new one can change link check results |
| `osmbc__log_info_template` | `logInfoTemplate` | access log format incl. `[:response-time]` |
| `osmbc__maillog_prefix` | `maillog_prefix` | `maillog%DATE%.log` |
| `osmbc__maillog_dateformat` | `maillog_dateformat` | `YYYY-MM-DD` |

**Other keys of the old config** (`EmailSender`, `cookieMaxAge`,
`style`, `MattermostUserNotification`, `CalendarPlaceCache`, …) go 1:1
into `osmbc__extra_config`. Don't repeat a key the template sets
(`serverport`, `postgres`, `auth`, `AppName`, `User-Agent`, …, full list
in `tasks/config.yml`): OSMBC refuses duplicate keys, the role stops and
names them. Leave out `slack`. Take `SessionName`
and `limitValues` from the old config into `osmbc__session_name` /
`osmbc__limit_values`.

**Editorial config:** not in Ansible. It is data like the database:
the editors keep `/srv/osmbc/config/config.editorial.yaml` on the
server, the backup job copies it next to every dump
(`config.editorial-<time>.yaml`), and it is restored together with the
dump. The role only stops if it is missing. The technical config is
not in the backup on purpose: it holds the secrets and is generated
from this role and private/.

## Renovate

The two versions in `defaults/main.yml` carry a `# renovate:` comment.
Add to `renovate.json`:

```json
{
  "customManagers": [
    {
      "customType": "regex",
      "managerFilePatterns": ["/(^|/)roles/osmbc/defaults/main\\.yml$/"],
      "matchStrings": [
        "# renovate: datasource=(?<datasource>\\S+) depName=(?<depName>\\S+)\\s+\\w+:\\s*\"(?<currentValue>[^\"]+)\""
      ]
    }
  ],
  "packageRules": [
    {
      "description": "a new PostgreSQL major needs dump + restore",
      "matchDepNames": ["docker.io/library/postgres"],
      "matchUpdateTypes": ["major"],
      "enabled": false
    }
  ]
}
```

(`managerFilePatterns` is the newer name of `fileMatch`.) A new OSMBC
GitHub Release then opens a merge request that raises
`osmbc__version`; the next role run builds that tag, dumps the database,
runs `--updateIndex` and the data migrations, and restarts OSMBC.

## Moving from the old server

1. Run the role: without the editorial config it stops at "is
   missing" (step 3 first), with an empty database at "The database is
   empty" (because `osmbc__init_admin_user` is empty).
2. Stop OSMBC on the old server, dump it, restore here (as `osmbc`,
   `XDG_RUNTIME_DIR=/run/user/$(id -u osmbc)`):

   ```sh
   gunzip -c osmbc.pgdump.gz | podman exec -i osmbc-db psql -q -U osmbc -d osmbc
   ```

   `role "pm2" does not exist` errors are harmless (the tables stay with
   `osmbc`).
3. Copy the editorial config (`/srv/osmbc/config.editorial.yaml` there
   → `/srv/osmbc/config/config.editorial.yaml`, root:osmbc 0640) and the
   public profiles (`/srv/osmbc/git/public/profile` there →
   `/srv/osmbc/data/profile`, owner osmbc).
4. Run the role again: `--updateIndex` adds the primary key the old
   database lacks (`usert`) and the table `link`, then OSMBC starts.

Check after the first start: `ss -ltn | grep 8087` shows only
`127.0.0.1:8087`.

## PostgreSQL major update

Not automatic (Renovate rule above): dump, stop `osmbc-db`, move
`/srv/osmbc/db` aside, raise `osmbc__postgres_version`, run the role
(starts an empty database), restore the dump, run the role again. See
docs/container.md "Updating".
