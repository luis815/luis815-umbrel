# Luis815 Umbrel Community App Store

Pure config repo (YAML manifests, Docker Compose, shell hooks) with no build, test or lint tooling.
Store ID is `luis815-umbrel` (`umbrel-app-store.yml`, only `id` and `name`).
Default branch is `master`; raw GitHub icon/gallery URLs point at it and resolve only after a push.

## Target: umbrelOS 2.x only

- Use `manifestVersion: 2.0`; no 1.x compatibility. The official guide defaults to `1`; this store deliberately does not.
- For anything not covered here, read the official guide:
  https://github.com/getumbrel/umbrel-apps/blob/master/.agents/skills/umbrel-package-app/SKILL.md

## Layout

- One top-level folder per app. Folder name == manifest `id` == `luis815-umbrel-<app>`.
- Required: `umbrel-app.yml`, `docker-compose.yml`. Optional: icon, gallery images, `hooks/`, `exports.sh`, `*.template`, `data/<dir>/.gitkeep`.
- umbrelOS silently drops apps without the store ID prefix or with unparseable manifests. It does not fully validate the rest, so check fields by hand.

## Manifest (`umbrel-app.yml`)

- Field order: `manifestVersion`, `id`, `storage`, `folderAccess`, `environment`, `category`, `name`, `icon`, `version`, `tagline`, `description`, `releaseNotes`, `developer`, `website`, `dependencies`, `permissions`, `repo`, `support`, `port`, `gallery`, `path`, `defaultUsername`, `defaultPassword`, `backupIgnore`, `submitter`, `submission`. Omit unused optional blocks.
- `storage` is exactly `dataRoot: data`.
- `category` is one of: `ai`, `automation`, `bitcoin`, `crypto`, `developer`, `files`, `finance`, `media`, `networking`, `social`.
- `version` is the quoted upstream version. Package-only changes append `-patch.N`.
- `icon` and `gallery` are full URLs (`gallery: []` if none). `submission` is this repo's URL.
- `description` and `releaseNotes` use `>-`: two blank lines between paragraphs, one between list items. Use `releaseNotes: ""` for a new app.
- `defaultUsername`/`defaultPassword` are display only; they configure nothing.

## Compose (`docker-compose.yml`)

- No top-level `version:` or `networks:`, no `build:`, no Docker socket.
- `app_proxy` has `environment` only; nothing may `depends_on` it.
- `APP_HOST` is `<app-id>_<service>_1`. `APP_PORT` is the container port; manifest `port` is the unique host port. Avoid 80, 443, 2000 and 40000-49999.
- Leave Umbrel auth on. Prefer a narrow `PROXY_AUTH_WHITELIST` over `PROXY_AUTH_ADD: "false"`.
- Pin images as `tag@sha256:<multi-arch index digest>` with amd64 and arm64 support, never `latest`. Check with `docker buildx imagetools inspect <image>:<tag>`.
- `restart: on-failure`. Use `user: "1000:1000"` (or `PUID`/`PGID`) if the image supports it.
- Persist only to `${APP_DATA_DIR}/data/...`: directory mounts, no named volumes, `.gitkeep` for empty source directories.
- Shared Downloads: mount `${UMBREL_ROOT}/data/storage/downloads` (umbrelOS rewrites this path) and add `permissions: [STORAGE_DOWNLOADS]`.
- GPU: add `permissions: [GPU]`; don't map `/dev/dri`.
- Per-install secrets come from `APP_SEED`, `APP_PASSWORD` or `derive_entropy`; never hardcode them.

## Updates

- Installed apps only receive changes when `version` changes. Change image tag and digest together.
- Never change `id` or remove `storage`.
- Updates don't copy new `data/` directories to existing installs; create them with an idempotent `hooks/pre-start`.

## Verification

- Parse YAML: `ruby -ryaml -e 'Dir["**/*.yml"].each { |f| YAML.load_file(f) }'`
- Run `bash -n` on each hook.
- Apps can't be run locally. Give the user steps to install, restart, confirm data persists, and update on a real umbrelOS device.
