# Nextcloud (Minimal File-Sync Setup)

Lightweight Nextcloud (`35.0.4-apache`) + PostgreSQL (`17-alpine`) deployment managed with Docker Compose, configured for file storage behind a reverse proxy (Caddy).

## Architecture & Storage

* **Database (`db`):** PostgreSQL 17 stored locally on the Docker host at `./postgres` (must remain on local storage rather than a network share to prevent file-locking and permission issues).
* **Application (`app`):** Nextcloud Apache listening on `${BIND_IP}:${NEXTCLOUD_PORT}` (defaults to `127.0.0.1:8080`) and persisted at `./data_mount/nextcloud`.
* **Networking:** Services communicate over the default Compose project network (`nextcloud_default`). External HTTPS termination is handled by Caddy.

## Prerequisites

1. Docker and Docker Compose plugin installed.
2. TrueNAS share mounted at `./data_mount` (e.g., via `/etc/fstab`) before starting the stack.
3. Reverse proxy (Caddy) forwarding your domain to `127.0.0.1:8080`.

## Setup

0. **Data mount present:**

Fstab mount with correct user permissions for container:

```
//192.168.0.234/nextcloud /home/axi92/composes/nextcloud/data_mount cifs vers=3.1.1,credentials=/home/axi92/.smbcred_nextcloud,uid=33,forceuid,gid=33,forcegid,file_mode=0660,dir_mode=0770 0 0
```

1. **Create `.env` from `.env.example`:**
   ```bash
   cp .env.example .env
   ```

2. **Fill in the required values in `.env`:**
   ```dotenv
   POSTGRES_DB=nextcloud
   POSTGRES_USER=nextcloud
   POSTGRES_PASSWORD=your-strong-db-password

   NEXTCLOUD_ADMIN_USER=admin
   NEXTCLOUD_ADMIN_PASSWORD=your-strong-admin-password
   NEXTCLOUD_TRUSTED_DOMAINS=cloud.yourdomain.com

   BIND_IP=127.0.0.1
   NEXTCLOUD_PORT=8080
   TRUSTED_PROXIES=172.16.0.0/12
   ```

3. **Create folder structure and permissions:**

```bash
mkdir -p data_mount/nextcloud-data
sudo chown -R 33:33 ./data_mount/nextcloud-data
sudo chmod 0770 ./data_mount/nextcloud-data
```

3. **Validate and start the stack:**
   ```bash
   docker compose config
   docker compose up -d
   ```

4. **Verify container health:**
   ```bash
   docker compose ps
   ```
   Confirm `db` reports `healthy` and `app` reports `running`.

## Caddy Reverse Proxy

```caddyfile
cloud.yourdomain.com {
    reverse_proxy 127.0.0.1:8080
}
```

## Post-Install: Strip Down Unused Apps

List apps:

```bash
docker compose exec -u www-data app php occ app:list
```

Disable non-essential bundled apps so Nextcloud runs purely as a minimal file-sync server:

```bash
docker compose exec -u www-data app php occ app:disable \
  activity \
  admin_audit \
  app_api \
  circles \
  comments \
  contactsinteraction \
  dashboard \
  encryption \
  federation \
  files_external \
  files_reminders \
  firstrunwizard \
  nextcloud_announcements \
  office \
  photos \
  privacy \
  recommendations \
  related_resources \
  sharebymail \
  support \
  survey_client \
  suspicious_login \
  systemtags \
  twofactor_nextcloud_notification \
  updatenotification \
  user_ldap \
  user_status \
  weather_status \
  webhook_listeners
```

Verify enabled vs. disabled apps:

```bash
docker compose exec -u www-data app php occ app:list
```

## Maintenance & Operations

* **Run any `occ` command:**
  ```bash
  docker compose exec -u www-data app php occ status
  ```
* **View logs:**
  ```bash
  docker compose logs -f app
  ```
* **Backup database:**
  ```bash
  docker compose exec db pg_dump -U nextcloud nextcloud > nextcloud_db_$(date +%F).sql
  ```

## Git Hygiene

Ensure `.gitignore` excludes runtime data and secrets while keeping `compose.yaml`, `.env.example`, and `README.md` tracked:

```gitignore
.env
postgres/
data_mount/
*.sql
```