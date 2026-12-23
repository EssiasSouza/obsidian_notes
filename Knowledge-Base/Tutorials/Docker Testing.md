# Docker Desktop and WSL 2: Installation Validation and Container Testing

## 1. Overview

This tutorial documents how to diagnose Docker Desktop availability, verify the Docker Engine, create a test container, validate its functionality, expose an HTTP port, and safely remove the container.

### Environment

| Component | Version / Configuration |
|---|---|
| Operating System | Windows 10 Pro |
| Docker Desktop | 4.103.0 |
| Docker Engine | 29.10.2 |
| Docker CLI | 29.10.2 |
| WSL 2 Kernel | 6.18.58.1 |
| Container Image | nginx:latest |
| Container Name | container-teste |

---

## 2. Diagnose Docker Desktop

### Step 1. Check the Docker CLI version

Open PowerShell and execute:

```powershell
docker --version
```

Expected output:

```text
Docker version 29.10.2, build 57d3ebd
```

This confirms that the Docker CLI is installed.

### Step 2. Check Docker Engine availability

Execute:

```powershell
docker info
```

Initially, the Docker CLI was available, but the Docker Engine was not responding.

The following error was displayed:

```text
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine
```

This indicated that the Docker Desktop Linux Engine was unavailable.

### Step 3. Check whether Docker Desktop is running

Execute:

```powershell
Get-Process -Name "Docker Desktop" -ErrorAction SilentlyContinue
```

No process was returned, indicating that Docker Desktop was not running.

### Step 4. Locate the Docker Desktop installation

The default installation path was not valid.

First, inspect the standard installation directories:

```powershell
Get-ChildItem "C:\Program Files\Docker","C:\Program Files (x86)\Docker" -ErrorAction SilentlyContinue
```

Then inspect the installation directory:

```powershell
Get-ChildItem "$env:LOCALAPPDATA\Programs\DockerDesktop" -Force | Select-Object Name,Mode
```

The correct installation directory was:

```text
C:\Users\<USERNAME>\AppData\Local\Programs\DockerDesktop
```

The executable was located at:

```text
Docker Desktop.exe
```

### Step 5. Check the Docker Desktop installer

The installer was available in the Downloads directory:

```text
Docker Desktop Installer.exe
```

Launch it using:

```powershell
Start-Process "$env:USERPROFILE\Downloads\Docker Desktop Installer.exe" -Verb RunAs
```

The installer reported:

```text
Existing installation is up to date.
```

This confirmed that Docker Desktop 4.103.0 was already installed.

**Important:** The installation was not missing. The issue was that Docker Desktop had not been started.

### Step 6. Start Docker Desktop

Execute:

```powershell
Start-Process "$env:LOCALAPPDATA\Programs\DockerDesktop\Docker Desktop.exe"
```

Wait until Docker Desktop finishes initializing.

### Step 7. Verify Docker Engine

Execute:

```powershell
docker info
```

The Docker Engine eventually became available.

Important information from the successful output:

```text
Server Version: 29.10.2
Storage Driver: overlay2
Kernel Version: 6.18.58.1-microsoft-standard-WSL2
Operating System: Docker Desktop
OSType: linux
Architecture: x86_64
CPUs: 6
Total Memory: 7.678GiB
Name: docker-desktop
```

At this point, Docker Desktop and its WSL 2 backend were operational.

---

## 3. Create and Test a Docker Container

### Step 8. Create the first Nginx container

Execute:

```powershell
docker run -d --name container-teste nginx:latest
```

Explanation:

- `docker run`: Creates and starts a container.
- `-d`: Runs the container in detached mode.
- `--name container-teste`: Assigns a name to the container.
- `nginx:latest`: Specifies the container image.

Docker returned a container ID, confirming successful creation.

### Step 9. Verify container execution

Execute:

```powershell
docker ps
```

Expected result:

```text
CONTAINER ID   IMAGE          COMMAND                  STATUS          PORTS     NAMES
f1a7537da9b4   nginx:latest   "/docker-entrypoint…"   Up 25 seconds   80/tcp    container-teste
```

The `Up` status confirms that the container is running.

### Step 10. Validate Nginx configuration

Execute:

```powershell
docker exec container-teste nginx -t
```

Expected output:

```text
nginx: the configuration file /etc/nginx/nginx.conf syntax is ok
nginx: configuration file /etc/nginx/nginx.conf test is successful
```

This validates the Nginx configuration inside the container.

### Step 11. Test HTTP internally

Execute:

```powershell
docker exec container-teste curl -I http://localhost
```

Expected response:

```text
HTTP/1.1 200 OK
Server: nginx/1.27.3
Content-Type: text/html
```

This confirms that Nginx is responding to HTTP requests inside the container.

---

## 4. Publish the Container Port

### Step 12. Remove the initial container

The first container was created without publishing its port to the Windows host.

Remove it:

```powershell
docker rm -f container-teste
```

The container is removed, but the downloaded image remains available locally.

### Step 13. Create a container with port mapping

Execute:

```powershell
docker run -d --name container-teste -p 8080:80 nginx:latest
```

Port mapping:

| Host | Container |
|---|---|
| Windows port 8080 | Container port 80 |

The `-p` parameter publishes the container port to the host.

The Nginx service is now accessible through:

```text
http://localhost:8080
```

### Step 14. Test HTTP from Windows

Execute:

```powershell
Invoke-WebRequest -Uri http://localhost:8080 -UseBasicParsing
```

Expected result:

```text
StatusCode        : 200
StatusDescription : OK
Content           : <!DOCTYPE html>
                    <html>
                    <head>
                    <title>Welcome to nginx!</title>
```

This confirms that:

1. Docker networking is operational.
2. The container port is correctly published.
3. Windows can communicate with the container.
4. Nginx successfully serves its default HTML page.

---

## 5. Remove the Test Container

### Step 15. Remove the container

Execute:

```powershell
docker rm -f container-teste
```

This command stops the container if necessary and removes it.

The `nginx:latest` image remains stored locally.

### Step 16. Verify remaining containers

Execute:

```powershell
docker ps -a
```

The final output showed:

```text
CONTAINER ID   IMAGE          COMMAND                  CREATED       STATUS                   PORTS     NAMES
36f89053c270   nginx:latest   "/docker-entrypoint.…"   2 years ago   Exited (1) 2 years ago             dev-nginx-1
```

The test container was successfully removed.

An unrelated, previously existing container named `dev-nginx-1` remained stopped.

**Important:** This container was intentionally preserved because it was not part of the current testing procedure.

---

## 6. Final Validation

| Validation | Result |
|---|---|
| Docker CLI installed | Successful |
| Docker Desktop initialized | Successful |
| Docker Engine available | Successful |
| WSL 2 backend operational | Successful |
| Container creation | Successful |
| Container execution | Successful |
| Nginx configuration validation | Successful |
| Internal HTTP test | HTTP 200 OK |
| Port publishing | Successful |
| Windows-to-container HTTP test | HTTP 200 OK |
| Test container removal | Successful |
| Existing unrelated container preserved | Successful |

## 7. Conclusion

The Docker environment was successfully validated using Docker Desktop and WSL 2.

A temporary Nginx container was created, started, tested internally, and exposed through port 8080 on the Windows host.

Both internal and external HTTP tests returned `200 OK`.

Finally, the test container was removed without deleting the local image or affecting the previously existing container.

The environment is now ready for future Docker experiments and container-based development.
