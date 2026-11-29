# Capstone 2: MySQL, Apache and phpMyAdmin with Docker

| | |
|---|---|
| **Date** | 18-07-2026 |
| **Course** | TR-102, Master Class on Cloud Computing and DevOps |
| **Environment** | Windows with Docker Desktop (WSL 2) |
| **Images used** | `mysql:8.0`, `httpd` (Apache), `php:apache`, phpMyAdmin |
| **Time spent** | From about 4:19 PM to after 5:22 PM |


## 1. Objective

Run a database server and a web server in separate Docker containers, host a multi-page portfolio website on Apache, work with MySQL from the command line, and then manage a database through the phpMyAdmin web interface in the mini-project.


## 2. Concepts Practised

- Running a **MySQL** database in a container and configuring it with **environment variables**.
- Hosting a **multi-page website** (with images) in an Apache container.
- Copying files from the host machine into a container with `docker cp`.
- Using the **MySQL command-line client** inside a container.
- Using **phpMyAdmin**, a browser-based database management tool.
- Troubleshooting Docker Desktop connection errors.


## 3. Starting Docker: Troubleshooting (4:19 PM to 4:21 PM)

The first step was to pull the PHP + Apache image:

```bash
docker pull php:apache
```

**Error received:**

```
failed to connect to the docker API at npipe:////./pipe/dockerDesktopLinuxEngine;
check if the path is correct and if the daemon is running:
open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified.
```

**Cause:** the Docker CLI needs the **Docker daemon** (the background engine) to be running. On Windows, that engine is started by **Docker Desktop**, and it had not been opened.

**Solution:** start **Docker Desktop**, wait until it shows that the engine is running, and run the command again. It worked by 4:21 PM.

> **Tip:** whenever Docker commands fail with a "cannot connect to the daemon" message, check that Docker Desktop is running first.


## 4. Task 4: Create and Run a MySQL Container

### Requirements

1. Configure the root password using environment variables.
2. Assign a meaningful container name.
3. Verify that the database container is running successfully.

### Command used

```bash
docker run -d --name mysql-server -e MYSQL_ROOT_PASSWORD=root123 -p 3306:3306 mysql:8.0
```

### Command breakdown

| Part | Meaning |
|------|---------|
| `-d` | Run in detached (background) mode |
| `--name mysql-server` | A meaningful container name |
| `-e MYSQL_ROOT_PASSWORD=root123` | Sets the MySQL **root password** through an environment variable. The MySQL image requires this to start |
| `-p 3306:3306` | Maps the default MySQL port from the host to the container |
| `mysql:8.0` | Image name and version tag (MySQL 8.0) |

> **Security note:** `root123` is acceptable for a practice exercise only. In real projects, use a strong password, keep it out of the command history (for example with Docker secrets or an `.env` file) and avoid exposing port 3306 to the internet.

### Verify it is running

```bash
docker ps
```

The `mysql-server` container should appear with the status `Up`.


## 5. Hosting the Portfolio Website on Apache

### Steps

**1. Create the website pages.** The HTML pages were written on the host machine and organised into a `portfolio` directory (completed at 5:09 PM).

**2. Place the portfolio in Apache's document root.** The pages were moved into:

```
/usr/local/apache2/htdocs/portfolio/
```

Apache serves everything inside `htdocs`, so the site is available at `http://localhost:<host-port>/portfolio/`.

**3. Copy an image into the container.** The website needed an image (`doc.png`) stored on the Windows machine. This is done with `docker cp`:

```bash
docker cp "C:\Users\bhind\Downloads\doc.png" fa7ad1af871a:/usr/local/apache2/htdocs/portfolio/images
```

| Part | Meaning |
|------|---------|
| `docker cp` | Copy files between the host and a container |
| `"C:\Users\bhind\Downloads\doc.png"` | **Source**: file on the Windows host (quoted because the path may contain spaces) |
| `fa7ad1af871a` | **Container ID** of the Apache container (the container name can be used instead) |
| `:/usr/local/apache2/htdocs/portfolio/images` | **Destination** path inside the container |

## 6. Working with MySQL from the Command Line

### Step 1: Open a shell in the MySQL container

```bash
C:\Windows\System32> docker exec -it mysql-server bash
bash-5.1#
```

### Step 2: Log in to MySQL

```bash
bash-5.1# mysql -u root -p
Enter password:
```

After entering the root password, the MySQL monitor opened:

```
Welcome to the MySQL monitor.  Commands end with ; or \g.
Your MySQL connection id is 8
Server version: 8.0.46 MySQL Community Server - GPL
```

| Part | Meaning |
|------|---------|
| `mysql` | The MySQL command-line client |
| `-u root` | Log in as the user `root` |
| `-p` | Prompt for the password (safer than typing it in the command) |

### Step 3: List the databases (and a syntax error)

The first attempt used parentheses:

```sql
mysql> SHOW DATABASES();
ERROR 1064 (42000): You have an error in your SQL syntax; check the manual that
corresponds to your MySQL server version for the right syntax to use near '()' at line 1
```

**Cause:** `SHOW DATABASES` is a **statement**, not a function, so it does not take `()`.

**Corrected command (5:22 PM):**

```sql
mysql> SHOW DATABASES;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
4 rows in set (0.16 sec)
```

These four are MySQL's built-in **system databases**:

| Database | Purpose |
|----------|---------|
| `information_schema` | Metadata about all databases, tables and columns |
| `mysql` | Users, privileges and server settings |
| `performance_schema` | Server performance monitoring data |
| `sys` | Easy-to-read views built on top of the performance data |

Task 4 was now complete: the database container was running, protected by a root password set through an environment variable, and responding to queries.

---

## 7. Mini-Project: Student Database and phpMyAdmin

The mini-project was similar to the capstone tasks but added a user-created database. The following SQL was used to work with it:

```sql
USE studentdb;
SELECT * FROM students;
```

| Statement | Meaning |
|-----------|---------|
| `USE studentdb;` | Select the `studentdb` database to work in |
| `SELECT * FROM students;` | Show every column and row of the `students` table |

### phpMyAdmin

The same database was then opened through **phpMyAdmin** in the browser at **http://localhost:8081**. The page showed `studentdb` (with its `students` table) alongside the system databases in the left-hand panel.

**phpMyAdmin** is a web application, written in PHP, that provides a graphical interface for MySQL: browsing tables, running SQL, importing and exporting data, and managing users, without typing commands in a terminal.

What the dashboard reported:

| Item | Value |
|------|-------|
| Database server | MySQL, version 8.0.46 (Community Server, GPL) |
| Connection | `database` via TCP/IP, logged in as `root@172.18.0.4` |
| Web server | Apache/2.4.68 (Debian) |
| PHP version | 8.3.32 (with `mysqli`, `curl`, `mbstring`, `sodium`) |
| phpMyAdmin | Version 5.2.3 |
| SSL | Not being used for the database connection |

**Observations:**

- The server is reached by the hostname **`database`**, and the user connects from a **172.18.x.x** address. This shows the containers talked to each other over a **Docker network**, where one container can find another by name instead of an IP address.
- Because phpMyAdmin runs on Apache with PHP, this is the **PHP + Apache + MySQL** setup, a common web stack running as separate containers.
- The "SSL is not being used" warning is normal for a local practice environment, but it should be addressed in production.

![CS_1](../images/CS_2.png)


## 8. Problems Faced and Solutions

| Problem | Cause | Solution |
|---------|-------|----------|
| `failed to connect to the docker API ... dockerDesktopLinuxEngine` | Docker Desktop was not running | Start Docker Desktop and retry |
| `ERROR 1064` on `SHOW DATABASES();` | Parentheses added to a SQL statement | Use `SHOW DATABASES;` |
| Needed a local image inside the Apache container | The container cannot see Windows files directly | Use `docker cp` from the host terminal |


## 9. Key Learnings

- The Docker CLI cannot work unless the Docker daemon (Docker Desktop on Windows) is running.
- Environment variables (`-e`) are the standard way to configure containers such as MySQL.
- A database can run in its own container and be managed with `docker exec`, with no separate installation on the host.
- `docker cp` moves files between the host and a container.
- Apache's document root (`htdocs`) can hold several projects in separate folders.
- phpMyAdmin gives a visual interface to the same database that the command line manages.
- Containers on the same Docker network can reach each other by container or service name.


## 10. Quick Command Reference

```bash
# MySQL container
docker run -d --name mysql-server -e MYSQL_ROOT_PASSWORD=root123 -p 3306:3306 mysql:8.0
docker exec -it mysql-server bash
mysql -u root -p

# Copy a file into a container (run on the host)
docker cp "C:\path\to\file.png" <container>:/usr/local/apache2/htdocs/portfolio/images

# Useful SQL
SHOW DATABASES;
USE studentdb;
SHOW TABLES;
SELECT * FROM students;

# Housekeeping
docker ps
docker logs mysql-server
docker stop mysql-server
docker rm mysql-server
```
