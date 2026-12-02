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

===================================================
The error open /socconnect/client/root.html: no such file or directory means /socconnect/client/ inside the running container does not contain the compiled webapp files—usually because server/client/ was empty when docker compose build ran, or config.json still has ClientSettings.Directory pointing to a custom local path.
Quick Fix on the Target Machine (192.168.100.115)
You can verify what is inside /socconnect/client right now and copy the compiled webapp files into the container without rebuilding the image.
 1. Check what is inside /socconnect/client
   1 min
   Run this command on the target machine (socconnect@socconnect) to check if root.html exists inside the container:
   sudo docker exec -it socconnect-app ls -la /socconnect/client
   Verification: If root.html is missing from the output, server/client/ was empty when the image was built.
 2. Copy compiled client assets into the container
   2 min
   On your build machine (inference), verify ~/socconnect-docker/server/client/root.html exists, transfer the client folder over to the target machine (192.168.100.115), and inject it into the container:
   * On inference (192.168.100.22):
     scp -r ~/mattermost/server/client socconnect@192.168.100.115:~/socconnect/
   * On target machine (192.168.100.115):
     sudo docker cp ~/socconnect/client/. socconnect-app:/socconnect/client/
     sudo docker exec -u root socconnect-app chown -R 2000:2000 /socconnect/client
   Verification: Re-run sudo docker exec -it socconnect-app ls -la /socconnect/client and confirm root.html and the .js/.css bundles appear.
 3. Restart the container and reload the browser
   1 min
   Restart socconnect-app so Mattermost initializes the static assets cleanly, then open [http://192.168.100.115:8090](http://192.168.100.115:8090) in a private/incognito window:
   sudo docker compose restart socconnect-app
   Verification: The SOCConnect login or initial admin setup page loads in the browser instead of the no such file or directory error.
Make the Fix Permanent in the Docker Image
Once the site loads, update your Dockerfile on inference later when convenient so future container rebuilds keep the files automatically—otherwise docker compose up -d --force-recreate will revert /socconnect/client to the image layer. Ensure ~/socconnect-docker/server/client/ contains all files from ~/mattermost/server/client/ before running docker compose build.

--------------------------------------------
scp -r ~/mattermost/server/client/* socconnect@192.168.100.115:~/socconnect/client_files/

-------
sudo docker cp ~/socconnect/client_files/. socconnect-app:/socconnect/client/
sudo docker exec -u root socconnect-app chown -R 2000:2000 /socconnect/client
--------
cd ~/socconnect
sudo docker compose restart socconnect-app
----------
include client in docker
The socconnect:v1 image missed the client files because ~/socconnect-docker/server/client was empty when the image was built, or root.html was not present in the source directory at build time. Follow these steps to populate the build context on your build server (inference), rebuild the image, and replace it on the target machine (192.168.100.115).
Step 1: Populate the Build Context on inference (192.168.100.22)
Run these commands on your build machine to copy the compiled frontend assets into your Docker build folder:
cd ~/socconnect-docker

# 1. Remove any empty or stale client directory in the build context
rm -rf ./server/client

# 2. Copy the complete compiled client folder from your working server
cp -r ~/mattermost/server/client ./server/client

# 3. Ensure index.html exists alongside root.html for SPA routing
cp -n ./server/client/root.html ./server/client/index.html

Verification: Run ls -la ~/socconnect-docker/server/client/root.html and confirm the file is listed and non-empty.
Step 2: Rebuild the socconnect:v1 Image Without Cache
Rebuild the image using --no-cache so Docker layers the newly populated server/client directory into /socconnect/client:
cd ~/socconnect-docker

# 1. Rebuild socconnect:v1 cleanly
docker compose build --no-cache socconnect-app

# 2. Verify root.html is baked inside the new image
docker run --rm socconnect:v1 ls -la /socconnect/client/root.html

Verification: The temporary container prints -rw-r--r-- ... /socconnect/client/root.html owned by socconnect (UID 2000).
Step 3: Export and Transfer the Updated Image
Save only the updated socconnect:v1 image (no need to re-export postgres:16-alpine) and copy it to the target server:
# 1. Package the updated image into a tar archive
docker save socconnect:v1 -o socconnect-v1-updated.tar

# 2. Transfer the archive to the target machine
scp socconnect-v1-updated.tar socconnect@192.168.100.115:~/socconnect/

Verification: scp completes at 100% without connection or disk space errors.
Step 4: Load and Recreate the Container on Target (192.168.100.115)
On the target machine (192.168.100.115), load the updated image and recreate socconnect-app:
cd ~/socconnect

# 1. Load the updated image into Docker
sudo docker load -i socconnect-v1-updated.tar

# 2. Recreate the app container using the new image (keeps DB and volumes intact)
sudo docker compose up -d --force-recreate socconnect-app

# 3. Clean up the temporary tar archive
rm -f socconnect-v1-updated.tar

Verification: Run sudo docker exec socconnect-app ls -la /socconnect/client/root.html to confirm the file persists across container recreation, then refresh [http://192.168.100.115:8090](http://192.168.100.115:8090) in an Incognito window to confirm the SOCConnect UI loads.
-------


1:35

root.html (and the rest of the compiled webapp files) is currently inside ~/mattermost/server/client on inference, so you can copy that entire client directory directly to the target machine (192.168.100.115) and inject it into the running socconnect-app container.
Step 1: Transfer the client Folder from inference (192.168.100.22)
Run this command on inference@inference to copy the entire compiled client directory over to the target machine:
scp -r ~/mattermost/server/client socconnect@192.168.100.115:~/socconnect/client_files

Verification: scp completes without errors and transfers root.html along with all .js, .css, and static assets.
Step 2: Copy the Files into the Container on the Target Machine (192.168.100.115)
Switch to the terminal on socconnect@socconnect (192.168.100.115) and copy the transferred files into /socconnect/client/ inside the running container:
# 1. Ensure index.html exists alongside root.html for SPA routing
cp -n ~/socconnect/client_files/root.html ~/socconnect/client_files/index.html

# 2. Copy all client assets into the running container
sudo docker cp ~/socconnect/client_files/. socconnect-app:/socconnect/client/

# 3. Fix ownership so the container user (UID 2000) can read them
sudo docker exec -u root socconnect-app chown -R 2000:2000 /socconnect/client

Verification: Run sudo docker exec socconnect-app ls -la /socconnect/client/root.html and confirm root.html is listed.
Step 3: Restart the Container and Test in Browser
Restart socconnect-app so it serves the updated client directory, then test in an Incognito/Private browser window (Ctrl + Shift + N):
cd ~/socconnect
sudo docker compose restart socconnect-app

Verification: Open [http://192.168.100.115:8090](http://192.168.100.115:8090) in your browser and confirm the SOCConnect login or initial setup screen loads properly.
(Note: Because docker cp modifies the running container's filesystem rather than the base image, repeat the docker compose build --no-cache step on inference later when convenient if you want the files baked permanently into socconnect:v1.)

