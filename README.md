# Docker on Linux with WSL2

Lab notes for setting up Linux on Windows 11 through WSL2 and running Docker containers inside Ubuntu. This is coursework material based on a Docker tutorial; the full step-by-step guide is in [docker_linux_wsl2_guide.md](docker_linux_wsl2_guide.md).

## What the Guide Covers

1. Enabling Linux on Windows 11 with `wsl --install` (Ubuntu by default) and creating the UNIX user
2. Updating Ubuntu with `apt update` and `apt upgrade`
3. Installing Docker Engine from Docker's official APT repository (`docker-ce`, `docker-ce-cli`, `containerd.io`, `docker-buildx-plugin`, `docker-compose-plugin`)
4. Running Docker without `sudo` by adding the user to the `docker` group
5. Testing the installation with `docker run hello-world`
6. Listing containers with `docker ps` and `docker ps -a`
7. Running an nginx container, mapping it to port 8082 and stopping it
8. Running a MySQL container, opening a shell in it with `docker exec` and connecting with the `mysql` client
9. Bonus: a `docker-compose.yml` that runs MySQL together with phpMyAdmin, including how to create the file with `nano` and start it with `docker compose up -d`

## Quick Reference

```bash
# Install WSL2 with Ubuntu (from Windows PowerShell)
wsl --install

# Inside Ubuntu: verify Docker
docker run hello-world

# nginx on http://localhost:8082
docker run -d -p 8082:80 nginx

# MySQL container
docker run -d --name my-mysql -e MYSQL_ROOT_PASSWORD=<your-password> -p 3306:3306 mysql
docker exec -it my-mysql bash

# MySQL + phpMyAdmin with Docker Compose (phpMyAdmin on http://localhost:8081)
docker compose up -d
```

## Files

- `docker_linux_wsl2_guide.md`: the complete guide with every command, the Docker Compose file and the phpMyAdmin login steps
