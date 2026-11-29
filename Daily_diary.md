# TR-102 Daily Diary

A day-by-day learning log for the TR-102 training programme covering Cloud Computing, Linux, Web Hosting, AWS, Git, Docker, CI/CD and Jenkins.


---

## Day 1 — 30-06-2026

**Topics:** Cloud and hosting, DevOps, project management tools, types of computing

### 1. How an application reaches a user

When someone opens a website or app, the request travels through several layers:

```
User
  ⬇
Internet
  ⬇
Cloud (server)
  ⬇
Application
  ⬇
Database
```

- The **user** sends a request from a browser or mobile app.
- The **internet** carries that request to the right machine.
- The **cloud/server** is the computer (owned by a provider) that runs everything.
- The **application** contains the business logic: it decides what to do with the request.
- The **database** stores and returns the data (users, orders, posts and so on).

The response then travels back along the same path to the user.

### 2. Cloud and hosting

**Hosting** means renting space on someone else's always-on, internet-connected computer so your website or application is reachable by everyone. Earlier, one company would sell you a fixed slice of a single server. **Cloud** grew out of hosting: instead of one fixed machine, resources (processing power, storage, networking) come from a huge pool of servers and can be created, resized or deleted in minutes, and you pay only for what you use.

Popular cloud platforms:

| Platform | Notes |
|----------|-------|
| **Vercel** | Developer-friendly platform for deploying front-end and full-stack web apps quickly |
| **AWS** (Amazon Web Services) | Largest cloud provider, hundreds of services |
| **GCP** (Google Cloud Platform) | Google's cloud, strong in data and AI |
| **Azure** | Microsoft's cloud, strong in enterprise integration |
| **Jio Cloud** | Indian provider |

### 3. DevOps

**DevOps = Development + Operations.** Traditionally, developers wrote the code and a separate operations team ran it on servers, which caused friction and delays. DevOps is a culture and set of practices that joins the two so software is built, tested, released and monitored as one continuous flow.

The classic problem it solves: **"It works on my machine, but not on yours."** Code behaves differently on different systems because of differing operating systems, library versions and settings. DevOps tools make environments reproducible so the same code runs identically everywhere.

- **GitHub** became popular because it stores code centrally with its full history, so any machine can fetch exactly the same version.
- There is **no need to set up the architecture again and again**: the environment is defined as code and rebuilt automatically.
- The promise of DevOps: **one click to go live and one click to revert**. We will see how this works through the rest of the course (CI/CD, Docker, Jenkins).

### 4. Project management tools

Teams need a place to track tasks, bugs and communication. Common tools:

- **Slack**: team chat; many teams also manage tickets here through integrations.
- **Asana**: task and project tracking.
- **Atlassian** products: **Jira** (issue and sprint tracking) and **Bitbucket** (code hosting, similar to GitHub).
- **GitLab**: code hosting with built-in CI/CD.

> **Interview tip:** If asked "Which medium do you use for project communication / project management?", a safe and common answer is **Slack** (along with Jira for ticketing).

### 5. Types of computing

#### a) Standalone computing
A single system contains every component it needs: memory, processor and hard disk. It is **not connected to the internet** and needs no network to function.
- **Advantages:** very high security because nothing can reach it remotely.
- **Disadvantages:** poor scalability. To get more power you must physically upgrade or replace the machine.
- **Examples:** Raspberry Pi models used offline; defence and government computers permanently disconnected from the internet.

#### b) Client-server computing
There are two roles. The **client** (browser, app) sends a request and the **server** processes it and sends back a response.
- **Centralized:** the server holds the data and logic.
- Uses protocols such as **HTTP/HTTPS** and **FTP**.
- **Example:** opening a website in your browser.
- **Limitation:** if the central server goes down, everyone is affected.

#### c) Distributed computing
Multiple **autonomous systems** are connected over a network and cooperate so they **appear as one single system** to the user.
- **Decentralized:** no single machine does all the work, and resources are shared.
- Lower expenses, and failure of one node need not stop the system.
- **Example:** a blockchain network, with thousands of independent computers connected over a network.

#### d) Cloud computing
An **on-demand services model** where computing power, storage and software are hosted on remote servers and delivered over the internet.
- **Highly scalable:** add or remove resources as needed.
- **Pay as you go:** billed for usage, not for owning hardware.
- **Example:** AWS.

| Model | Connected? | Control | Scalability | Example |
|-------|-----------|---------|-------------|---------|
| Standalone | No | Local only | Low | Offline defence PC |
| Client-server | Yes | Centralized | Medium | Website |
| Distributed | Yes | Decentralized | High | Blockchain |
| Cloud | Yes | Provider-managed | Very high | AWS |

---

## Day 2 — 01-07-2026

**Topics:** Software distribution types, Linux installation types, file systems, Linux directory layout, hypervisor, SSH, Linux user types, cron jobs, user and group management

### Part A: Foundations

#### 1. Types of software distribution

| Type | Meaning | Example |
|------|---------|---------|
| **Open source** | Source code is public; anyone can read, modify and share it (under a licence) | Linux, Firefox |
| **Freeware** | Free to use, but the source code is hidden and you cannot modify it | Adobe Reader, Skype |
| **Proprietary** | Owned by a company; you must buy a licence and cannot see or change the code | Windows, Microsoft Office |

#### 2. Ways of installing Linux

- **Bare-metal installation:** Linux is installed directly on the physical hardware and is the only OS controlling it. Gives best performance but ties the hardware to one OS.
- **Virtualization:** Linux runs as a *virtual machine* (VM) inside another OS using software such as VirtualBox, VMware or a hypervisor. Safe for practice because you can create, break and delete VMs without touching the real system.

#### 3. Hypervisor

A **hypervisor** is software that creates and manages virtual machines by sharing the physical hardware (CPU, RAM, disk) among them.
- **Type 1 (bare-metal):** runs directly on hardware. Examples: VMware ESXi, Microsoft Hyper-V, KVM. Used in data centres and cloud providers.
- **Type 2 (hosted):** runs on top of a normal OS. Examples: VirtualBox, VMware Workstation. Used on personal computers.

#### 4. File systems and partition tables

- **FAT32:** old, simple file system with wide compatibility, but a 4 GB maximum file size.
- **NTFS:** Windows file system with large file support, permissions and journaling.
- **MBR (Master Boot Record):** older partition scheme, supports disks up to 2 TB and 4 primary partitions.
- **GPT (GUID Partition Table):** modern scheme, supports very large disks and many partitions, used with UEFI.

*(Linux itself commonly uses ext4, which is another file system.)*

#### 5. Linux directory structure

Linux has **no C: drive**. Everything sits in a single tree that starts at the **root directory `/`**. Other disks and devices are *mounted* into this tree.

| Directory | Purpose |
|-----------|---------|
| `/` | Root of everything |
| `/home` | Personal folders of normal users |
| `/root` | Home folder of the superuser |
| `/etc` | Configuration files (e.g. `/etc/group`) |
| `/var` | Variable data such as logs and web content (`/var/www`) |
| `/bin`, `/usr/bin` | Common commands/programs |
| `/tmp` | Temporary files |

> **Open question: why doesn't Windows have A and B drives?** Drive letters A and B were reserved in the DOS era for floppy disk drives, so hard disks start at **C**. Windows kept that convention even though floppy drives are now obsolete.

#### 6. SSH

**SSH (Secure Shell)** lets you securely log in to and run commands on another machine over the network. All traffic is encrypted.

```bash
ssh username@server-ip
```

#### 7. Types of users in Linux

- **Normal user:** limited permissions; can work only in their own home directory and with files they have been granted access to.
- **Superuser (root):** unrestricted access to the entire system. Normal users borrow this power with `sudo`.

#### 8. Cron jobs

A **cron job** is a task scheduled to run automatically at set times, handled by the `cron` service. Edit your schedule with:

```bash
crontab -e      # edit your cron jobs
crontab -l      # list them
```

Each line has five time fields followed by the command:

```
# ┌ minute (0-59)
# │ ┌ hour (0-23)
# │ │ ┌ day of month (1-31)
# │ │ │ ┌ month (1-12)
# │ │ │ │ ┌ day of week (0-7, Sun = 0 or 7)
# * * * * *  command
  30 2 * * *  /home/kamal/backup.sh     # every day at 2:30 AM
```

**Why user and group permissions matter for cron:** a cron job runs *as the user who owns it*, so it can only read, write or execute what that user is allowed to. Access to `crontab` can also be controlled with `/etc/cron.allow` and `/etc/cron.deny`. If a script is not executable (`chmod +x`) or the user lacks permission on a directory, the job will silently fail.

### Part B: User and group permissions

#### 1. Add a user

```bash
sudo useradd -m kamal
```

`-m` creates the home directory. Ubuntu may create it automatically, but some Linux distributions do not. Without a home directory, a remote login can fail with an error like *"home directory doesn't exist"*. Using `-m` is the safe option.

#### 2. Remove a user

```bash
sudo userdel kamal
```

This removes the account but **not** the files. `ls -l /home` still shows `kamal`'s folder, now owned only by an old user ID. To remove the files too:

```bash
sudo rm -rf /home/kamal
```

(Or use `sudo userdel -r kamal` to delete the account and home together.)

#### 3. See which files a user owns

```bash
sudo ls -la /home/kamal
```

#### 4. Work as that user

```bash
su - kamal
```

This switches into kamal's account (with her environment) so any file you create is owned by kamal.

#### 5. Add a user to a group

Create the group first:

```bash
sudo addgroup catnip
```

Add the user as a **secondary** member:

```bash
sudo usermod -aG catnip kamal
```

- `-G` = supplementary (secondary) groups.
- `-g` = **primary** group.
- `-a` = *append*. If you forget `-a`, Linux **removes** the user from all other secondary groups and leaves only `catnip`.
- A user has exactly **one primary group** and any number of **secondary groups**. By default the primary group has the same name as the user.

| Goal | Command |
|------|---------|
| Create a new user with a primary group | `sudo useradd -m -g catnip Emily` |
| Change an existing user's primary group | `sudo usermod -g catnip kamal` |
| Make a user a secondary member of their own group | `sudo usermod -aG kamal kamal` |

#### 6. Display groups

```bash
cat /etc/group                 # all groups
grep "^catnip:" /etc/group     # only one group
getent group catnip            # only one group
groups kamal                   # groups kamal belongs to
id kamal                       # user ID, group ID and all groups of kamal
```

#### 7. Who can create a group?

Only the **superuser** can create groups.

#### 8. Find the admin of a group

```bash
grep "^catnip:" /etc/gshadow
```

The `gshadow` file lists the group's password field, administrators and members.

#### 9. Make someone a group admin

If the root user does not want to manage every task, they can delegate it:

```bash
sudo gpasswd -A kamal catnip
```

> A `!` in the password field of `gshadow` means no group password is set. Group passwords were used in legacy systems and are not needed today.

#### 10. Admin adds users to the group

```bash
gpasswd -a cat1 catnip            # -a = add
```

Add several at once with a loop:

```bash
for user in cat2 cat3 cat4 cat5; do gpasswd -a $user catnip; done
```

To remove users, change the flag to `-d`:

```bash
gpasswd -d cat1 catnip
```

#### 11. Find orphaned files

An **orphaned file** is one whose owner no longer exists (for example after `userdel`).

```bash
sudo find / -nouser 2>/dev/null
```

| Part | Meaning |
|------|---------|
| `find` | Command |
| `/` | Where to look (start from root) |
| `-nouser` | What to look for (files with no valid owner) |
| `2>/dev/null` | What to do with errors: send them to the "black hole" |

**Why `2`?** When a program runs, Linux opens three data channels:

| Number | Name | Meaning |
|--------|------|---------|
| 0 | stdin | Data flowing *into* the program (keyboard) |
| 1 | stdout | Successful output (results) |
| 2 | stderr | Standard error messages |

By redirecting channel **2** to `/dev/null`, we discard the "Permission denied" errors and only see useful results.

#### 12. Assign orphaned files to a new user

Example: give the orphaned files of `cat3` to `cat2`.

**a) Files all in one place**

```bash
sudo chown -R cat2:cat2 /home/cat3
```

Now you can log in as `cat2`, go to `/home/cat3` and use those files. Doing this every time is tiring, so create a **shortcut (symbolic link)**:

```bash
ln -s /home/cat3 /home/cat2/cat3_files
```

A simple `ls` in cat2's home folder now shows `cat3_files`.

**b) Files scattered all over the system**

```bash
sudo find / -uid 1005 -exec chown cat2:cat2 {} + 2>/dev/null
```

This finds every file owned by user ID 1005 anywhere and changes its owner to `cat2`.

---

## Day 3 — 02-07-2026

**Topics:** The index file, chmod, chown, rwx permissions, 403 and 404 errors

### 1. The index file

When you visit a website, the web server looks inside the requested folder for a default file called **index** (for example `index.html` or `index.php`). That file is what gets sent to the browser.
- The browser receives the **rendered output**; the original **source code stays on the server**.
- If the main file is **not named according to the server's index convention**, the server cannot find a default page and returns a **404 Not Found** error.

### 2. Linux permission model

Every file and folder has three kinds of users:

| Category | Who it applies to |
|----------|------------------|
| **Owner (u)** | The user who owns the file |
| **Group (g)** | Members of the file's group |
| **Others (o)** | Everyone else |

Each category can have three permissions:

| Symbol | Permission | Number | On a file | On a directory |
|--------|-----------|--------|-----------|----------------|
| `r` | Read | 4 | View contents | List contents |
| `w` | Write | 2 | Modify contents | Create/delete files inside |
| `x` | Execute | 1 | Run as a program | Enter (`cd`) the folder |

`ls -l` shows them, for example `-rwxr-xr--`:

```
-   rwx   r-x   r--
│    │     │     └── Others: read only
│    │     └──────── Group: read + execute
│    └────────────── Owner: read + write + execute
└─────────────────── File type (- file, d directory)
```

### 3. chmod: change permissions

```bash
chmod 755 index.html          # numeric: owner 7 (rwx), group 5 (r-x), others 5 (r-x)
chmod 644 index.html          # owner rw-, group r--, others r--
chmod u+x script.sh           # symbolic: add execute for the owner
chmod -R 755 /var/www/html    # apply recursively to a folder
```

### 4. chown: change ownership

```bash
sudo chown kamal file.txt             # change owner
sudo chown kamal:catnip file.txt      # change owner and group
sudo chown -R www-data:www-data /var/www/html
```

### 5. How wrong permissions cause errors

- **403 Forbidden:** the file exists, but the web server's user does not have permission to read it (for example `chmod 600` on a page, or no `x` on a parent folder).
- **404 Not Found:** the file or folder is missing, misnamed or in the wrong location (for example no `index` file).

### 6. SmartFTP

**SmartFTP** is an FTP/SFTP client used to upload files to a server. It can also be used to view and set file permissions, and to grant access to **new users** on the server.

---

## Day 4 — 03-07-2026

**Topics:** Reading and writing data on a server, SSH, DNS, HTTP, HTTPS and SSL/TLS, Vercel, FTP/SFTP accounts, search tricks

### 1. Reading and writing data on a server

A server stores files and data on its disk. A **read** operation fetches data (for example, a browser requests a web page). A **write** operation changes data (for example, a form submission or a file upload). Permissions decide which users may do each.

### 2. SSH

Used for **secure remote login and command execution** on another machine. Unlike older tools such as Telnet, SSH encrypts the connection.

```bash
ssh user@192.168.1.10
```

### 3. DNS (Domain Name System)

Computers find each other by **IP address** (like `142.250.190.78`), but people remember names (like `google.com`). **DNS** (name servers) maps a **domain name to the server's IP address**, like a phone book of the internet.

Basic flow: browser asks DNS for `example.com` → DNS replies with the IP → browser connects to that IP.

### 4. HTTP and HTTPS

- **HTTP** (HyperText Transfer Protocol) enables communication between web browsers and web servers using requests and responses. Data travels as plain text, so it can be read or altered by anyone in between.
- **HTTPS** is HTTP over an encrypted connection. It is preferred today because it protects passwords and personal data and verifies the identity of the website.

### 5. SSL/TLS certificates

An **SSL/TLS certificate**, issued by a trusted Certificate Authority, proves the website is genuine and enables **encrypted** communication. The browser shows a padlock when it is valid. SSL is the older name; the modern protocol is TLS.

### 6. Vercel hands-on

**Vercel** is a platform for deploying web projects. Steps practised:

```bash
npm install -g vercel     # install the CLI
vercel login              # log in through the terminal
vercel                    # deploy the local project
```

After deployment Vercel gives a public URL where the project is live.

### 7. FTP/SFTP accounts

Explored services that support creating **multiple FTP/SFTP accounts**, so different people can upload files to a server with their own login. **SFTP** is the secure version (runs over SSH).

### 8. Search tricks

- **Sitemaps:** a `sitemap.xml` lists the pages of a website, useful to discover its structure (for example `example.com/sitemap.xml`).
- **`site:` operator:** restricts Google results to one website, e.g. `site:example.com login`.

---

## Day 5 — 06-07-2026

**Topics:** Web server, PHP vs JavaScript, Apache, localhost, public IP, self-hosting

### 1. What is a web server?

A **web server** is software (and the machine running it) that receives HTTP requests from clients, finds the requested content and sends it back. Examples: **Apache**, **Nginx**.

### 2. PHP vs JavaScript

- **PHP** is a **server-side** language. It executes on the server and only its *output* (HTML) is sent to the browser.
- **JavaScript** is normally **client-side**. The code is sent to the browser and runs there.
- Therefore the **browser never sees the PHP source code**, only the rendered HTML.

### 3. Apache and `/var/www`

Apache serves its websites from `/var/www` (commonly `/var/www/html`). **Multiple projects** can be hosted by creating separate folders inside it.

```bash
sudo apt install apache2
sudo systemctl status apache2
```

### 4. Accessing projects

- On the same machine: `http://localhost/project-name`
- From another device on the network: `http://<server-ip>/project-name`

### 5. DNS and public IP

DNS maps a domain name to the server's **public IP address**, which is how people on the internet reach it.

### 6. Self-hosting

A website can be hosted without any third-party hosting provider if the machine has a **public IP** and the **network is configured properly** (for example port forwarding for ports 80 and 443, firewall rules, and a domain pointing at the IP). It is possible, but you become responsible for uptime, security and updates.

### 7. Hands-on

Created a **portfolio webpage** and hosted it on Apache for practice: placed the HTML file in `/var/www/html`, ensured it was named `index.html` with correct permissions, and opened it via localhost and the server IP.

---

## Day 6 — 07-07-2026

**Topics:** Service-oriented architecture, client computing architecture, cloud service models

### 1. Service-oriented architecture (SOA)

An approach where an application is built from independent **services**, each doing one job (for example payment, login, notifications), and these communicate over a network using standard interfaces (such as APIs). Benefits: services can be reused, updated and scaled separately, and different teams can own different services.

### 2. Client computing architecture

Describes how the client side and the server side share work.
- **Thin client:** the client only displays information and the server does most of the work (a web browser).
- **Thick (fat) client:** the client does a lot of processing itself (a desktop application).
- Often described in tiers: 1-tier, 2-tier (client + server) and 3-tier (client + application server + database).

### 3. Cloud service models

The models differ by **how much the provider manages for you**.

| Model | Full form | You manage | Provider manages | Example |
|-------|-----------|-----------|------------------|---------|
| **IaaS** | Infrastructure as a Service | OS, runtime, apps, data | Servers, storage, networking | AWS EC2 |
| **PaaS** | Platform as a Service | Application and data | Everything below, including OS and runtime | Heroku, Vercel, Elastic Beanstalk |
| **SaaS** | Software as a Service | Just use the software | Everything | Gmail, Google Docs, Slack |
| **FaaS** | Function as a Service | Individual functions (code) | All servers, scaling and runtime | AWS Lambda |

**Analogy (pizza):** IaaS is like buying ingredients and cooking at home; PaaS is like takeaway where you add the sides; SaaS is like dining out where everything is served; FaaS is like paying only for each slice eaten.

---

## Day 7 — 08-07-2026

**Topics:** Cloud infrastructure and services, virtualization, middleware, RDS, AWS billing, AWS global infrastructure

### 1. Cloud infrastructure and services

Cloud infrastructure means the physical data centres, servers, storage and networks that a provider runs, plus the **services** built on top (compute, storage, databases, networking, security). The user accesses them via a console, CLI or API.

### 2. Virtualization

**Virtualization is the layer that connects hardware to software (the OS).** It splits one physical server into many isolated virtual machines, each with its own OS, so hardware is used efficiently. It is the technology that makes cloud providers able to rent servers to thousands of customers.

### 3. Middleware

**Middleware** sits between the operating system and the runtime environment provided to the user. It supplies the tools applications need to run (for example a **C++ compiler**, a Java runtime or a web server runtime).

Layering, bottom to top: **Hardware → Virtualization → Operating System → Middleware → Runtime environment → Application**.

### 4. Amazon RDS

**RDS (Relational Database Service)** is AWS's managed database service. AWS handles installation, backups, patching and scaling for databases such as MySQL, PostgreSQL, MariaDB, Oracle and SQL Server.

### 5. How AWS makes (and charges) money

Three main billing areas:
1. **Compute:** time and size of servers you use (e.g. EC2 hours).
2. **Storage:** data you store (e.g. S3 GBs).
3. **Data transfer:** data moving out of AWS to the internet.

### 6. AWS global infrastructure

| Term | Meaning |
|------|---------|
| **Region** | A geographic area containing multiple data-centre clusters (e.g. Mumbai `ap-south-1`) |
| **Availability Zone (AZ)** | One or more isolated data centres within a region; use several AZs for high availability |
| **Local Zone** | An extension of a region placed closer to a large city for very low latency |
| **Data center** | The actual building holding the servers, power and cooling |

---

## Day 8 — 09-07-2026

**Topics:** EC2, instances, key pairs, connecting to a server, installing Nginx

### 1. Amazon EC2

**EC2 (Elastic Compute Cloud)** lets you **rent virtual servers** by the hour or second instead of buying physical hardware. You choose the OS, CPU, memory and storage.

### 2. Instances

An **instance** is one virtual server. Key choices when launching:
- **AMI** (Amazon Machine Image): the OS template (Ubuntu, Amazon Linux, Windows).
- **Instance type:** the size, such as `t2.micro` (free-tier eligible).
- **Storage, network and security group** (firewall rules, e.g. allow SSH on port 22 and HTTP on port 80).

### 3. Key-pair login (the two keys)

EC2 uses **public-key cryptography** instead of passwords:
- The **public key** is stored by AWS on the instance.
- The **private key** (a `.pem` file) is downloaded **once** and kept safe by you.

Only someone holding the matching private key can log in. If it is lost, you cannot log in with that pair.

### 4. Connecting to the server

| Your OS | Method |
|---------|--------|
| **Windows 10 or higher** | Built-in OpenSSH client from PowerShell/CMD |
| **Windows 9 or lower** (older) | Use **PuTTY**; convert the `.pem` key to `.ppk` with PuTTYgen |
| **Linux / macOS** | `ssh` from terminal |

```bash
chmod 400 mykey.pem                        # key must not be publicly readable
ssh -i mykey.pem ubuntu@<public-ip>
```

### 5. Installing Nginx on the instance

```bash
sudo apt update
sudo apt install nginx -y
sudo systemctl start nginx
sudo systemctl enable nginx
```

Opening `http://<public-ip>` in a browser shows the Nginx welcome page. (Port 80 must be open in the security group.)

---

## Day 9 — 10-07-2026

**Topics:** IAM, IAM users and groups, policies, MFA

### 1. What is IAM?

**IAM (Identity and Access Management)** controls **who** can access AWS and **what** they can do. It is a **global service**, not tied to one region.

### 2. Root user vs IAM user

The **root user** (the email used to create the account) has unlimited power and should be used rarely. Instead, create **IAM users** for daily work, each with only the permissions they need (**principle of least privilege**).

### 3. IAM groups

A **group** is a collection of IAM users. Attaching a policy to the group gives every member the same permissions, which is easier than managing each user separately.

### 4. Policies

A **policy** is a JSON document that defines allowed or denied actions on resources. Operations practised:
- **Attach policy:** give a user or group a policy (for example `AmazonS3FullAccess`).
- **Copy permissions:** create a new user with the same permissions as an existing one.
- **Add user to group:** the user inherits the group's policies.

### 5. MFA (Multi-Factor Authentication)

Adds a second proof of identity (a one-time code from an authenticator app or device) on top of the password. Even if the password is stolen, the account stays protected.

### 6. Why security matters: keyloggers

A **keylogger** is malware that records everything typed, including passwords. This is why strong passwords alone are not enough, and why **MFA** and careful use of the root account are important.

---

## Day 10 — 13-07-2026

**Topics:** Amazon S3, buckets, objects, versioning, static website hosting

### 1. Amazon S3

**S3 (Simple Storage Service)** is a **core AWS service** for storing any amount of data as objects. It is **region-based**: you pick the region where the data is stored (though bucket names are globally unique).

### 2. Buckets and objects

- A **bucket** is the "storage house", a container with a globally unique name.
- **Objects** are the things stored inside: **files and folders** (folders are really key prefixes). Each object has a key (name), data, metadata and a size up to 5 TB.

### 3. Bucket versioning

When enabled, S3 keeps **every version** of an object. Overwriting or deleting a file does not destroy the old one, so you can restore earlier versions and recover from accidental deletion.

### 4. Hosting a website on S3

1. Create a bucket (name it after the site).
2. Upload `index.html` (and error page, images, CSS).
3. Under **Properties → Static website hosting**, enable it and set the index document.
4. Turn off **Block public access** and add a **bucket policy** allowing public `s3:GetObject`.
5. Open the **bucket website endpoint** URL to see the site.

S3 hosts only **static** content (HTML, CSS, JS, images), not server-side code like PHP.

---

## Day 11 — 14-07-2026

**Topics:** Git, GitHub, forking, pull requests

### 1. Git

**Git** is a **distributed version control system**. Every developer has a full copy of the repository and its history on their own machine, so work can continue offline and nothing is lost if one copy is damaged.

Core commands:

```bash
git init                      # start a repository
git add .                     # stage changes
git commit -m "message"       # save a snapshot
git branch feature            # create a branch
git checkout feature          # switch branch
git merge feature             # merge a branch
git push origin main          # upload to remote
git pull origin main          # download and merge from remote
```

### 2. Git vs GitHub

| Git | GitHub |
|-----|--------|
| Software installed on your computer | Online platform/website |
| Tracks changes and history locally | Hosts repositories remotely and adds collaboration features |
| Works offline | Needs internet |
| Created by Linus Torvalds | Owned by Microsoft; alternatives: GitLab, Bitbucket |

### 3. Fork and pull request

- **Fork:** your own copy of someone else's repository under your account.
- **Pull request (PR):** a request asking the original owner to review and merge your changes.

Workflow practised: **create a repo → fork it → make changes → send a pull request**.

> **Note on `master`:** the notes say changes should not go straight into `master`. In practice the main branch is protected, so you work on your own branch and raise a PR instead of pushing directly. *(Verify the exact rule explained in class.)*

### 4. Assignment

1. Create two simple repos on my profile, each with one HTML page: **A** and **B**.
2. Merge **B** into **A** as a sub-branch.
3. Raise a pull request to the professor's repo with the final merged result, on a branch with **my own name**, inside a **folder with the same name**.

Possible commands:

```bash
git clone https://github.com/<me>/A.git && cd A
git remote add b https://github.com/<me>/B.git
git fetch b
git merge b/main --allow-unrelated-histories
# then fork the professor's repo, create branch <myname>, add folder <myname>/, push, open PR
```

---

## Day 12 — 15-07-2026

**Topics:** Docker, containers, images

### 1. Why Docker?

Back to the problem from Day 1: "it works on my machine". Docker **packages an application with everything it needs** (code, libraries, runtime, settings) so it runs the same on any computer.

### 2. Containers vs virtual machines

| Virtual machine | Container |
|-----------------|-----------|
| Includes a full guest OS | Shares the host OS kernel |
| Heavy (GBs), minutes to start | Light (MBs), seconds to start |
| Strong isolation | Lightweight isolation |

### 3. Key concepts

- **Image:** a read-only template containing the app and its dependencies (like a blueprint or recipe).
- **Container:** a running instance of an image (the actual building made from the blueprint). Many containers can run from one image.
- **Docker Hub:** an online registry where images are stored and shared.
- **Dockerfile:** a text file with instructions to build an image.

### 4. Common commands

```bash
docker pull nginx            # download an image
docker images                # list images
docker run -d -p 8080:80 nginx   # run a container
docker ps                    # list running containers
docker stop <id>             # stop
docker rm <id>               # remove container
```

---

## Day 13 — 16-07-2026

**Topics:** Docker fundamentals, hello-world, Ubuntu with WSL 2, Docker components, sample website projects

### 1. Docker fundamentals

Reinforced containerization: lightweight, portable, consistent environments.

### 2. hello-world image

```bash
docker pull hello-world
docker run hello-world
```

The message confirms that the Docker client contacted the daemon, the daemon pulled the image from Docker Hub, created a container and streamed the output back.

### 3. Ubuntu container on Windows with WSL 2

**WSL 2 (Windows Subsystem for Linux)** runs a real Linux kernel inside Windows, which is what Docker Desktop uses. Practised:

```bash
docker run -it ubuntu bash
```

This opens an interactive Ubuntu shell inside a container.

### 4. Docker components

- **Docker Engine:** the core that builds and runs containers (daemon + API).
- **Docker CLI:** the command-line tool (`docker ...`) used to talk to the engine.
- **Related tools:** Docker Desktop, Docker Compose (multi-container apps), Docker Hub.

### 5. Sample website projects

Built sample websites using Docker, typically a `Dockerfile` like:

```dockerfile
FROM nginx:alpine
COPY . /usr/share/nginx/html
EXPOSE 80
```

```bash
docker build -t my-site .
docker run -d -p 8080:80 my-site
```

Opening `http://localhost:8080` shows the site running from a container.

---

## Day 14 — 20-07-2026

**Topics:** Creating an EC2 instance, AWS Cloud Adoption Framework

### 1. Creating an EC2 instance

Created an Amazon EC2 instance in the AWS console by: choosing a name → selecting an AMI (e.g. Ubuntu) → choosing an instance type (e.g. `t2.micro`) → creating or choosing a key pair → configuring the security group (SSH, HTTP) → setting storage → launching, then connecting with SSH.

### 2. AWS Cloud Adoption Framework (CAF)

The **CAF** is AWS's guidance for organisations **migrating to and operating in the cloud**. It breaks the transformation into six **perspectives**, so every part of the business is considered, not just technology:

| Perspective | Focus |
|-------------|-------|
| **Business** | Aligning cloud with business goals and value |
| **People** | Skills, training, culture and organisation changes |
| **Governance** | Managing risk, compliance and cost |
| **Platform** | Architecture, infrastructure and applications |
| **Security** | Protecting data, identity and workloads |
| **Operations** | Running, monitoring and improving services |

**Purpose:** reduce risk, speed up migration and ensure people, processes and technology are ready.

---

## Day 15 — 21-07-2026

**Topics:** AWS Academy modules and hands-on labs

- Completed the assigned **AWS Academy** course modules, which cover the fundamentals of the cloud: global infrastructure, compute, storage, networking, databases, security (IAM), monitoring and pricing.
- Performed the assigned **hands-on labs**: following guided tasks in a sandbox AWS account (launching resources, configuring settings, testing results and cleaning up).
- Linked the earlier theory (EC2, S3, IAM, RDS) to real practice, which strengthened understanding of how the core services fit together.

> *Fill in:* names of modules and labs completed, and one key takeaway from each.

---

## Day 16 — 22-07-2026

**Topics:** CI/CD, pipeline stages, manual deployment problems, environments, deployment strategies, DevOps lifecycle, CAMS

### 1. What is CI/CD?

- **Continuous Integration (CI):** developers merge code into a shared repository frequently; each merge automatically triggers a **build and tests** to catch bugs early.
- **Continuous Delivery:** every successful build is automatically prepared so it *can* be released at any time (a person clicks to release).
- **Continuous Deployment:** every successful change is released to production **automatically** with no manual step.

### 2. Stages of a CI/CD pipeline

```
Development → Build → Testing → Deployment / Release
```

1. **Development:** write and commit code.
2. **Build:** compile and package the application.
3. **Testing:** run unit, integration and other automated tests.
4. **Deployment/Release:** deliver to servers and users.

### 3. Challenges of manual deployment

- Slow and repetitive.
- Human errors (forgotten steps, wrong files).
- Inconsistent between environments.
- Hard to roll back.
- Releases become rare, big and risky.

### 4. Environments

| Environment | Purpose |
|-------------|---------|
| **Development** | Where developers build and try things |
| **Staging** | A copy of production for final testing |
| **Production** | The live system used by real users |

### 5. Deployment strategies

| Strategy | How it works | Advantage | Drawback |
|----------|--------------|-----------|----------|
| **Blue-Green** | Two identical environments; Blue is live, Green has the new version. Switch traffic to Green when ready | Instant rollback, near-zero downtime | Needs double resources |
| **Canary** | Release to a small % of users first, then gradually increase | Limits risk, real-user testing | More complex monitoring |
| **Rolling** | Replace servers/instances one batch at a time | No extra environment needed | Mixed versions run during rollout; slower rollback |

### 6. DevOps lifecycle

A continuous loop: **Plan → Code → Build → Test → Release → Deploy → Operate → Monitor**, with feedback from monitoring going back into planning.

### 7. CAMS principles

- **C — Culture:** collaboration between development and operations, shared responsibility.
- **A — Automation:** automate builds, tests, deployments and infrastructure.
- **M — Measurement:** track metrics (deployment frequency, failure rate, recovery time).
- **S — Sharing:** share knowledge, tools and feedback openly.

---

## Day 17 — 23-07-2026

**Topics:** Jenkins, GitHub vs Jenkins, Freestyle projects, Pipelines, Groovy, Jenkinsfile

### 1. What is Jenkins?

**Jenkins** is an open-source **automation server** used to build, test and deploy software automatically, the engine that runs a CI/CD pipeline.

### 2. GitHub vs Jenkins

- **GitHub** *stores* the source code.
- **Jenkins** *watches* the repository and **automates builds and deployments** whenever code changes (via webhooks or polling).
- **Jenkins is not housed in GitHub.** It runs on its own server and connects to GitHub.

### 3. Why Jenkins is important

It removes repetitive manual tasks, gives fast feedback on broken code, makes releases consistent and supports hundreds of plugins (Git, Docker, AWS, Slack and more).

### 4. Freestyle Project

The simplest job type, configured through the web UI:
1. New Item → **Freestyle project**.
2. Set the **source code management** (Git repo URL).
3. Set a **build trigger** (e.g. on every push).
4. Add **build steps** (shell commands).
5. Click **Build Now** and read the **Console Output**.

### 5. Jenkins Pipeline

A **pipeline** defines the whole process as code, split into stages (Build → Test → Deploy) and is more flexible and version-controlled than Freestyle.

### 6. Groovy and the Jenkinsfile

**Groovy** is the scripting language used to write Jenkins pipelines. A **Jenkinsfile** holds the pipeline definition and is typically stored in the **root directory of the project** in the repo, so Jenkins reads and executes it from there.

```groovy
pipeline {
    agent any
    stages {
        stage('Build') {
            steps { echo 'Building the application...' }
        }
        stage('Test') {
            steps { echo 'Running tests...' }
        }
        stage('Deploy') {
            steps { echo 'Deploying to server...' }
        }
    }
}
```

Because the Jenkinsfile lives with the code, the build process is versioned, reviewable and reproducible.
