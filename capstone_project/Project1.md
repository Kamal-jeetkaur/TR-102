# Capstone 1: Hosting a Website with Docker (Apache and Nginx)

| | |
|---|---|
| **Date** | 16-07-2026 |
| **Course** | TR-102, Master Class on Cloud Computing and DevOps |
| **Environment** | Windows with Docker Desktop (WSL 2) |
| **Images used** | `httpd` (Apache), `nginx` |
| **Time spent** | About 11:53 AM to 12:30 PM, plus the Nginx exercise afterwards |

---

## 1. Objective

Create and run a web server inside a Docker container, customise the website it serves, inspect the running container from the inside, read its logs, and then repeat the exercise with a second web server image (Nginx).

---

## 2. Concepts Practised

- Pulling and running images from Docker Hub.
- Running containers in **detached mode** and **naming** them.
- **Port mapping** between the host machine and the container.
- Opening a shell inside a running container with `docker exec`.
- Installing extra tools inside a container.
- Inspecting processes, directories and files in a container.
- Viewing container logs.
- Removing a container while keeping its image.

---

## 3. Task: Create the Web Server Container

### Requirements given

| Requirement | Value |
|-------------|-------|
| Container name | `company-webserver` |
| Image | `nginx` (as written in the task sheet) |
| Host port | `9090` |
| Container port | `80` |
| Mode | Detached |

> **Note:** The task sheet listed `nginx` as the image, but this first container was created from the **Apache `httpd`** image. Nginx was run separately later (Section 7).

### Command used (11:58 AM)

```bash
docker run -d --name company-webserver -p 9090:80 httpd
```

### Command breakdown

| Part | Meaning |
|------|---------|
| `docker run` | Create and start a new container |
| `-d` | Detached mode: runs in the background and frees the terminal |
| `--name company-webserver` | Gives the container a readable name instead of a random one |
| `-p 9090:80` | Maps **host port 9090** to **container port 80** (`host:container`) |
| `httpd` | The official Apache HTTP Server image |

The website is now reachable at **http://localhost:9090**. Apache listens on port 80 inside the container, and Docker forwards traffic from port 9090 on the host to it.

---

## 4. Task: Customise the Website (12:01 PM to 12:14 PM)

The default Apache page was replaced with a custom page.

### Final page content

![CS_1](images/CS_1.png)


### Steps

**1. Open a shell inside the running container**

```bash
docker exec -it company-webserver bash
```

| Flag | Meaning |
|------|---------|
| `exec` | Run a command inside an already running container |
| `-i` | Keep input open (interactive) |
| `-t` | Allocate a terminal |
| `bash` | The shell to start |

**2. Explore the Apache directory**

```bash
root@ac9754f05867:/usr/local/apache2# ls
bin  build  cgi-bin  conf  error  htdocs  icons  include  logs  modules
```

Apache lives in `/usr/local/apache2`. The folder `htdocs` is the **document root**, where the website files are served from.

**3. Go to the document root**

```bash
cd htdocs
ls
# index.html
```

`index.html` is the default page that Apache returns (see Day 3: the index file).

**4. Try to edit the file, and install an editor**

```bash
nano --version
# bash: nano: command not found
```

The Docker image is deliberately minimal and does not include an editor, so `nano` was installed:

```bash
apt install -y nano
```

> `-y` automatically answers "yes" to the installation prompt.

**5. Edit the page**

```bash
nano index.html
```

The content was replaced with the custom page above. After saving, refreshing `http://localhost:9090` showed the new page.

![CS_1](images/CS_1.2.png)

## 5. Task 7: Inspect the Running Container (completed 12:30 PM)

### Requirements

Display:
1. Running processes
2. Current working directory
3. List of website files

### Step 1: Open a shell

```bash
C:\Windows\System32> docker exec -it company-webserver bash
```

### Step 2: Current working directory

```bash
root@ac9754f05867:/usr/local/apache2# pwd
/usr/local/apache2
```

### Step 3: Running processes

The first attempt failed because the `ps` command is not included in the image:

```bash
root@ac9754f05867:/usr/local/apache2# ps
bash: ps: command not found
```

The `procps` package provides it, so it was installed:

```bash
apt install -y procps
ps aux
```

Output:

```
USER       PID %CPU %MEM    VSZ   RSS TTY   STAT START TIME COMMAND
root         1  0.0  0.1   6216  4948 ?     Ss   06:27 0:00 httpd -DFOREGROUND
www-data     8  0.0  0.1 1997400 4340 ?     Sl   06:27 0:00 httpd -DFOREGROUND
www-data     9  0.0  0.1 1997456 5064 ?     Sl   06:27 0:00 httpd -DFOREGROUND
www-data    10  0.0  0.1 1997424 4696 ?     Sl   06:27 0:00 httpd -DFOREGROUND
www-data    92  0.0  0.1 1997400 4344 ?     Sl   06:28 0:00 httpd -DFOREGROUND
root       120  0.0  0.0   4328 3748 pts/0  Ss   06:34 0:00 bash
root       129  0.0  0.0   2856 1444 pts/0  S+   06:37 0:00 cat
root       221  0.0  0.0   4328 3748 pts/1  Ss   06:52 0:00 bash
root       313  0.0  0.0   6400 3824 pts/1  R+   06:57 0:00 ps aux
```

**How to read this output**

- **PID 1** is the main Apache process (`httpd -DFOREGROUND`), run as `root`. In a container, PID 1 is the process the container exists to run. If it stops, the container stops.
- `-DFOREGROUND` keeps Apache in the foreground so the container does not exit immediately.
- The **`www-data`** processes (PIDs 8, 9, 10, 92) are Apache **worker processes** that handle the actual web requests. They run as a low-privilege user for security.
- The `bash` lines are the shells opened with `docker exec`, and `ps aux` shows itself as the last line.
- Process start times are in UTC, which is why they show `06:27` while the local clock showed about 11:58 AM (5 hours 30 minutes ahead).

The alternative command `ps -ef` shows the same information in a different layout.

### Step 4: List the website files

```bash
root@ac9754f05867:/usr/local/apache2# cd htdocs/
root@ac9754f05867:/usr/local/apache2/htdocs# ls -l
total 4
-rw-r--r-- 1 501 staff 327 Jul 16 06:43 index.html
```

The file is 327 bytes with permissions `rw-r--r--` (owner can read/write, everyone else can read), enough for Apache to serve it.

---

## 6. Viewing Logs

To follow a container's logs live:

```bash
docker logs -f company-webserver
```

- `logs` shows everything the container wrote to its output (for Apache, the access and error logs).
- `-f` means *follow*: new lines appear as requests arrive. Press `Ctrl + C` to stop following.

---

## 7. Removing a Container but Keeping the Image

After the container was stopped, it was removed:

```bash
docker rm company-webserver
```

Checking the images afterwards:

```bash
docker images
```

```
IMAGE                ID             DISK USAGE   CONTENT SIZE   EXTRA
hello-world:latest   c3cbe1cc1aa5   25.9kB       9.49kB         U
httpd:latest         305fd8326a27   177MB        47.6MB
ubuntu:latest        651ba3fe3a83   161MB        45.3MB         U
```

(`U` = *In Use* by a container.)

**Key lesson:** removing a container deletes only that container, not the **image**. The `httpd` image is still on the machine, so a new container can be created from it instantly.

| Command | What it removes |
|---------|-----------------|
| `docker rm <container>` | A stopped container |
| `docker rmi <image>` | An image |
| `docker stop <container>` | Nothing, only stops it |

---

## 8. Extra Practice: Running Nginx

### Pull the image

```bash
docker pull nginx
```

Docker downloaded the image in **layers** (each line such as `d26f27cc8c41: Pull complete` is one layer). The `Digest: sha256:...` is the unique fingerprint of the image, and `latest` is the default tag when none is given.

### Run the container

```bash
docker run -d --name server -p 8081:80 nginx
```

This printed the full container ID (`f64a3f9cf774...`).

### Verify

```bash
docker ps
```

```
CONTAINER ID   IMAGE   COMMAND                  CREATED          STATUS          PORTS                                     NAMES
f64a3f9cf774   nginx   "/docker-entrypoint.…"   29 seconds ago   Up 27 seconds   0.0.0.0:8081->80/tcp, [::]:8081->80/tcp   server
```

The `PORTS` column confirms that host port **8081** forwards to container port **80** (for both IPv4 and IPv6).

### Result

Opening **http://localhost:8081** displayed the default page:

![CS_1](images/CS_1.3.png)

---

## 9. Problems Faced and Solutions

| Problem | Cause | Solution |
|---------|-------|----------|
| `nano: command not found` | Minimal image has no text editor | `apt install -y nano` |
| `ps: command not found` | `procps` package not in the image | `apt install -y procps` |

---

## 10. Key Learnings

- Containers can be created from an image with a single `docker run` command.
- `-d`, `--name` and `-p host:container` are the three most-used flags.
- `docker exec -it <name> bash` gives a terminal inside a running container.
- Official images are minimal, so extra tools must be installed when needed.
- PID 1 is the main process of a container, and Apache runs its workers as `www-data`.
- Removing a container does not remove its image.
- Edits inside a container are temporary unless volumes or custom images are used.

---

## 11. Quick Command Reference

```bash
docker pull nginx                                   # download an image
docker run -d --name company-webserver -p 9090:80 httpd   # create and start
docker ps                                           # list running containers
docker ps -a                                        # list all containers
docker exec -it company-webserver bash              # open a shell inside
docker logs -f company-webserver                    # follow the logs
docker stop company-webserver                       # stop the container
docker rm company-webserver                         # remove the container
docker images                                       # list images
```
