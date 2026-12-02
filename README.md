# Work
~/socconnect-docker/
├── Dockerfile
├── docker-compose.yml
├── .env
├── config.json
└── server/
    ├── bin/mattermost
    ├── client/
    ├── fonts/
    ├── i18n/
    ├── prepackaged_plugins/
    └── templates/
    # 1. Create the main Docker build workspace and subdirectories
mkdir -p ~/socconnect-docker/{server,volumes/app/{data,logs,plugins,client/plugins},volumes/db/var/lib/postgresql/data}

# 2. Move into the workspace
cd ~/socconnect-docker

# 3. Copy your compiled binary, rebranded client assets, and config from your working server
cp -r ~/mattermost/server/{bin,client,fonts,i18n,templates,prepackaged_plugins} ./server/
cp ~/mattermost/server/config/config.json ./config.json

# 4. Set ownership to UID/GID 2000 so the non-root container user can read/write them
sudo chown -R 2000:2000 config.json volumes/app

----------
Dockerfile
FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive \
    TZ=Asia/Kolkata \
    PATH="/socconnect/bin:${PATH}"

# Install CA certificates, curl (for healthchecks), and timezone data
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    curl \
    tzdata \
    && rm -rf /var/lib/apt/lists/*

# Create non-root user and group (UID/GID 2000)
RUN groupadd -g 2000 socconnect && \
    useradd -u 2000 -g 2000 -m -s /bin/bash socconnect

WORKDIR /socconnect

# Copy compiled server binary and static/rebranded assets
COPY --chown=2000:2000 server/bin /socconnect/bin
COPY --chown=2000:2000 server/client /socconnect/client
COPY --chown=2000:2000 server/fonts /socconnect/fonts
COPY --chown=2000:2000 server/i18n /socconnect/i18n
COPY --chown=2000:2000 server/templates /socconnect/templates
COPY --chown=2000:2000 server/prepackaged_plugins /socconnect/prepackaged_plugins

# Create runtime directories for mounted volumes
RUN mkdir -p /socconnect/config /socconnect/data /socconnect/logs /socconnect/plugins /socconnect/client/plugins && \
    chmod +x /socconnect/bin/mattermost && \
    chown -R 2000:2000 /socconnect

USER socconnect

EXPOSE 8090

HEALTHCHECK --interval=30s --timeout=10s --start-period=20s --retries=3 \
    CMD curl -fs http://localhost:8090/api/v4/system/ping || exit 1

CMD ["/socconnect/bin/mattermost", "server", "--config=/socconnect/config/config.json"]


--------
.env
# Image version
SOCCONNECT_IMAGE=socconnect:v1

# PostgreSQL Credentials
POSTGRES_USER=mmuser
POSTGRES_PASSWORD=mostest
POSTGRES_DB=mattermost_test

# SOCConnect Network & URL Settings
APP_PORT=8090
MM_SERVICESETTINGS_SITEURL=http://192.168.100.22:8090
MM_SERVICESETTINGS_LISTENADDRESS=:8090
-------
docker compose 
services:
  socconnect-db:
    image: postgres:16-alpine
    container_name: socconnect-db
    restart: unless-stopped
    environment:
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}
      POSTGRES_DB: ${POSTGRES_DB}
      TZ: Asia/Kolkata
    volumes:
      - ./volumes/db/var/lib/postgresql/data:/var/lib/postgresql/data
    networks:
      - socconnect-net
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U ${POSTGRES_USER} -d ${POSTGRES_DB}"]
      interval: 10s
      timeout: 5s
      retries: 5

  socconnect-app:
    build:
      context: .
      dockerfile: Dockerfile
    image: ${SOCCONNECT_IMAGE}
    container_name: socconnect-app
    restart: unless-stopped
    depends_on:
      socconnect-db:
        condition: service_healthy
    ports:
      - "${APP_PORT}:8090"
    environment:
      TZ: Asia/Kolkata
      MM_SQLSETTINGS_DRIVERNAME: postgres
      MM_SQLSETTINGS_DATASOURCE: postgres://${POSTGRES_USER}:${POSTGRES_PASSWORD}@socconnect-db:5432/${POSTGRES_DB}?sslmode=disable&connect_timeout=10
      MM_SERVICESETTINGS_LISTENADDRESS: ${MM_SERVICESETTINGS_LISTENADDRESS}
      MM_SERVICESETTINGS_SITEURL: ${MM_SERVICESETTINGS_SITEURL}
      MM_LOGSETTINGS_ENABLECONSOLE: "true"
      MM_LOGSETTINGS_CONSOLELEVEL: INFO
    volumes:
      - ./config.json:/socconnect/config/config.json
      - ./volumes/app/data:/socconnect/data
      - ./volumes/app/logs:/socconnect/logs
      - ./volumes/app/plugins:/socconnect/plugins
      - ./volumes/app/client/plugins:/socconnect/client/plugins
    networks:
      - socconnect-net

networks:
  socconnect-net:
    driver: bridge


-------
build commands 
# 1. Create host volume directories and set UID 2000 ownership so container can write config/logs/uploads
mkdir -p volumes/app/{data,logs,plugins,client/plugins} volumes/db/var/lib/postgresql/data
sudo chown -R 2000:2000 config.json volumes/app

# 2. Build the custom Docker image
docker compose build

# 3. (Optional) Test locally on inference first (stop systemd service first if port 8090 is in use)
# sudo systemctl stop socconnect.service
# docker compose up -d
-------
docker save socconnect:v1 postgres:16-alpine -o socconnect-bundle.tar
scp -r ~/socconnect-docker/docker-compose.yml ~/socconnect-docker/.env ~/socconnect-docker/config.json ~/socconnect-docker/socconnect-bundle.tar user@<TARGET_IP>:~/socconnect/
-------
cd ~/socconnect
docker load -i socconnect-bundle.tar
mkdir -p volumes/app/{data,logs,plugins,client/plugins} volumes/db/var/lib/postgresql/data
sudo chown -R 2000:2000 config.json volumes/app
docker compose up -d

