# [OsTicket-L ](https://github.com/Nnamdion/OsTicket-Lab)
# osTicket Help Desk Lab: 

![Docker](https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white)
![osTicket](https://img.shields.io/badge/osTicket-Help%20Desk-blue)
![MySQL](https://img.shields.io/badge/MySQL-5.7-4479A1?logo=mysql&logoColor=white)
![Platform](https://img.shields.io/badge/Platform-Windows%20Intel-0078D6?logo=windows&logoColor=white)

**Deploy a real ticketing system locally using Docker.**

## Table of Contents

- [What Is This Lab?](#what-is-this-lab)
- [What You'll Need](#what-youll-need)
- [How This Works](#how-this-works)
- [Part 1: Install Docker](#part-1-install-docker)
- [Part 2: Set Up Your Project Folder](#part-2-set-up-your-project-folder)
- [Part 3: Common Errors and Fixes](#part-3-common-errors-and-fixes)
- [Part 4: Launch Your Lab](#part-4-launch-your-lab)
- [Part 5: Access osTicket in Your Browser](#part-5-access-osticket-in-your-browser)
- [Part 6: Create and Resolve a Ticket](#part-6-create-and-resolve-a-ticket)
- [Part 7: Shut Down Your Lab](#part-7-shut-down-your-lab)
- [Part 8: Quick Reference Cheat Sheet](#part-8-quick-reference-cheat-sheet)
- [Demonstration](#demonstration)
- [Conclusion](#conclusion)

---

## What Is This Lab?

This lab walks you through deploying **osTicket**, a real, open-source help desk ticketing system, on your local Windows computer using Docker. No servers, no cloud accounts, no cost. Just your PC and PowerShell.

By the end of this guide you will have:

- A fully working help desk portal where users can submit tickets
- An admin panel where you can triage, respond to, and resolve tickets
- Real hands-on experience with Docker containers and MySQL databases
- A portfolio project you can show employers and put on GitHub

> **Who is this for?** Anyone breaking into IT, cybersecurity, or help desk roles. If you've never touched Docker or osTicket before, this guide is written for you.

## What You'll Need

| Requirement | Details |
| --- | --- |
| Computer | Windows 10 (64-bit, version 22H2 or newer) or Windows 11, with an Intel (x86_64) processor |
| Virtualization | Must be enabled in your BIOS/UEFI (usually on by default; see [Error #1](#error-1-virtualization-or-wsl-2-not-enabled) if not) |
| Memory | 8 GB RAM recommended (4 GB minimum) |
| Internet | Required to download Docker and pull images |
| Storage | At least 5 GB free space |
| Permissions | Administrator access (needed to install Docker Desktop and WSL 2) |
| Time | 20 to 30 minutes |

## How This Works

You will run two containers using Docker:

- **Container 1, osTicket:** the help desk application itself (the website you interact with)
- **Container 2, MySQL:** the database that stores all tickets and user data

These two containers talk to each other over a private Docker network. Think of Docker containers as mini-computers running inside your PC. When you're done, you just turn them off.

On Windows, Docker Desktop uses **WSL 2** (Windows Subsystem for Linux) behind the scenes to run Linux containers. The installer sets this up for you.

---

## Part 1: Install Docker

| Step | Action | Where | You'll know it worked when |
| --- | --- | --- | --- |
| 1 | Check system type | PowerShell | It shows `x64-based PC` |
| 2 | Download Docker Desktop | Browser | The installer `.exe` is saved |
| 3 | Install and restart | Installer | Docker Desktop shows **Engine running** |
| 4 | Verify the install | PowerShell | `docker --version` prints a version |

### Step 1: Check Your Windows System Type

Open **PowerShell** (press the Windows key, type "PowerShell", hit Enter) and run:

```powershell
systeminfo | findstr /C:"System Type"
```

- `x64-based PC` means a 64-bit Intel/AMD machine. This guide is for you.
- `ARM64-based PC` means a Windows-on-ARM machine. This guide is not written for that.

You can also confirm your Windows version by running `winver`.

### Step 2: Download Docker Desktop

Download the Windows (AMD64/Intel) installer:

<https://desktop.docker.com/win/main/amd64/Docker%20Desktop%20Installer.exe>

If that link ever changes, go to <https://www.docker.com/products/docker-desktop/> and choose **Download for Windows (AMD64)**.

### Step 3: Install Docker Desktop

1. Double-click **Docker Desktop Installer.exe**
2. Leave **Use WSL 2 instead of Hyper-V** ticked when prompted
3. Click **OK** and wait for the installation to finish
4. Click **Close and restart** when prompted. Your PC will reboot
5. After the restart, open **Docker Desktop** from the Start menu
6. Accept the license agreement if asked. You can skip signing in
7. Wait for the whale icon to appear in your system tray (bottom-right of the taskbar; you may need to click the **^** arrow)
8. Wait until the whale icon stops animating and Docker Desktop shows **Engine running** at the bottom-left
## Screenshort
<img width="883" height="629" alt="image" src="https://github.com/user-attachments/assets/ededb34d-68ae-460e-8623-ef9f02f2f0bf" />
<img width="1146" height="501" alt="image" src="https://github.com/user-attachments/assets/2dda86c2-77b6-45a4-8a38-9453e7ea0c47" />
<img width="966" height="800" alt="image" src="https://github.com/user-attachments/assets/463a25d0-e58e-4af9-89f6-d7cb233fcf75" />
<img width="1241" height="634" alt="image" src="https://github.com/user-attachments/assets/e8683399-e20b-415e-bbe5-21fef3510ecd" />


> [!IMPORTANT]>

> Docker must be fully running before any commands will work. Always check for the whale icon and the "Engine running" status first.

### Step 4: Verify Docker Is Installed

```powershell
docker --version
docker compose version
```

**Expected output:** `Docker version 29.x.x` (or newer) and `Docker Compose version v2.x` or newer.

> [!NOTE]
> Modern Docker uses `docker compose` (with a space). The older `docker-compose` (with a hyphen) often still works too, but this guide uses `docker compose` throughout.

**Error: `docker` is not recognized** means Docker is not installed, or you need to close and reopen PowerShell after installing. If it still fails, restart your PC and open Docker Desktop first.

---

## Part 2: Set Up Your Project Folder

| Step | What you create | Purpose |
| --- | --- | --- |
| 5 | `osticket-lab` folder | Holds all the lab files |
| 6 | `.env` file | Stores the database name, user and passwords |
| 7 | `docker-compose.yml` | Defines the osTicket and MySQL containers |

### Step 5: Create the osticket-lab Folder

```powershell
mkdir $HOME\Desktop\osticket-lab
cd $HOME\Desktop\osticket-lab
pwd
```

**Expected output:** a path like `C:\Users\yourusername\Desktop\osticket-lab`

> [!TIP]
> **OneDrive users:** if your Desktop is synced with OneDrive, the folder may live at `C:\Users\yourusername\OneDrive\Desktop`. If `mkdir` or `cd` fails, use a simple location instead:
> ```powershell
> mkdir C:\osticket-lab
> cd C:\osticket-lab
> ```

### Step 6: Create the .env File

Run this entire block as **one command** in PowerShell:

```powershell
@'
MYSQL_ROOT_PASSWORD=osticketpass
MYSQL_DATABASE=osticket
MYSQL_USER=osticketuser
MYSQL_PASSWORD=osticketpass
'@ | Set-Content -Path .env -Encoding ascii
```

Verify it was created:

```powershell
Get-Content .env
```

> [!WARNING]
> The file must be named `.env`, not `.env.example` or `.env.txt`. The dot at the beginning is part of the filename. The `-Encoding ascii` part matters: older versions of PowerShell otherwise save files in a format Docker can't read properly. Check the exact filename with `dir -Force`.

### Step 7: Create the docker-compose.yml File

Run this entire block as **one command** in PowerShell. The single quotes after the `@` are important, so don't change them:

```powershell
@'
services:
  osticket:
    image: devinsolutions/osticket:latest
    ports:
      - "8080:80"
    environment:
      MYSQL_HOST: mysql
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    depends_on:
      - mysql

  mysql:
    image: mysql:5.7
    environment:
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql

volumes:
  mysql_data:
'@ | Set-Content -Path docker-compose.yml -Encoding ascii
```

Verify it with `Get-Content docker-compose.yml` and check that the indentation looks right.

**Key parts explained:**

| Setting | What it does |
| --- | --- |
| `image: devinsolutions/osticket:latest` | A stable, working fork of osTicket. The official image has a PHP bug. |
| `ports: "8080:80"` | Maps port 8080 on your PC to port 80 inside the container. |
| `MYSQL_HOST: mysql` | Tells osTicket where to find the database. Must match the service name exactly. |
| `depends_on: mysql` | Ensures MySQL starts before osTicket tries to connect. |
| `volumes: mysql_data` | Saves your data even when containers are stopped. |

> [!NOTE]
> **Difference from the Mac guide:** there is no `platform: linux/amd64` line here. Your Intel PC runs these images natively, so that workaround isn't needed. (Leaving it in is harmless, but unnecessary.)

---

## Part 3: Common Errors and Fixes

Read this before starting the containers. These are the errors you are most likely to encounter on Windows.

| Error | What you see | Quick fix |
| --- | --- | --- |
| [1. Virtualization or WSL 2](#error-1-virtualization-or-wsl-2-not-enabled) | Docker won't start | Enable VT-x in BIOS, run `wsl --install` |
| [2. Missing MYSQL_HOST](#error-2-missing-mysql_host-variable) | `INSTALLER FATAL ERROR` | Add `MYSQL_HOST: mysql` |
| [3. PHP parse error](#error-3-php-parse-error) | `class.forms.php` line 4061 | Use `devinsolutions/osticket:latest` |
| [4. Docker daemon not running](#error-4-docker-daemon-not-running) | `Cannot connect to the Docker daemon` | Open Docker Desktop, wait for Engine running |
| [5. YAML formatting](#error-5-yaml-formatting-error) | `could not find expected ':'` | Use 2 spaces, re-create the file |
| [6. Port 8080 in use](#error-6-port-8080-already-in-use) | `port is already allocated` | Change `8080:80` to `8081:80` |
| [7. Wrong file name or encoding](#error-7-file-created-with-wrong-name-or-encoding) | `Variables are not set` | Run `dir -Force`, re-create the files |

### Error #1: Virtualization or WSL 2 Not Enabled

**Error messages you may see:**

```text
Hardware assisted virtualization and data execution protection must be enabled in the BIOS
WSL 2 installation is incomplete
Docker Desktop - WSL distro terminated abruptly
```

**Why it happens:** Docker Desktop needs CPU virtualization (Intel VT-x) and WSL 2. If virtualization is switched off in your BIOS, or WSL isn't installed, Docker can't start.

**The fix:**

1. Check virtualization: press **Ctrl + Shift + Esc** to open Task Manager, go to the **Performance** tab, click **CPU**, and look for **Virtualization: Enabled**
2. If it says Disabled, restart your PC, enter BIOS/UEFI (usually by pressing F2, F10, Del or Esc at startup), and enable **Intel Virtualization Technology (VT-x)**. The exact name varies by manufacturer
3. Open PowerShell **as Administrator**, run `wsl --install`, then restart your PC
4. Run `wsl --update`, then open Docker Desktop again

### Error #2: Missing MYSQL_HOST Variable

```text
INSTALLER FATAL ERROR - Missing required environmental variable MYSQL_HOST
```

**Why it happens:** osTicket needs to know the hostname of the MySQL container. Without `MYSQL_HOST` defined, it doesn't know where to connect.

**The fix:** Add `MYSQL_HOST: mysql` to the osTicket `environment` section. The value must match the MySQL service name exactly. This is already included in [Step 7](#step-7-create-the-docker-composeyml-file).

### Error #3: PHP Parse Error

```text
PHP Parse error: syntax error, unexpected '=' in class.forms.php on line 4061
```

**Why it happens:** The official `osticket/osticket` Docker image has a known PHP compatibility bug that breaks new installs.

**The fix:** Use `devinsolutions/osticket:latest` instead. This is already the image used in Step 7.

### Error #4: Docker Daemon Not Running

```text
error during connect: ... open //./pipe/dockerDesktopLinuxEngine: The system cannot find the file specified
Cannot connect to the Docker daemon. Is the docker daemon running?
```

**Why it happens:** Docker Desktop is not open or hasn't fully started yet.

**The fix:** Open Docker Desktop from the Start menu and wait until it shows **Engine running** before running any commands.

### Error #5: YAML Formatting Error

```text
yaml: line XX: could not find expected ':'
```

**Why it happens:** The `docker-compose.yml` has a formatting issue: wrong indentation, a missing colon, or tabs instead of spaces.

**The fix:** Always use 2 spaces for indentation, never tabs. Re-create the file using the command in Step 7 exactly as written. If you edit in Notepad, check the file wasn't saved as `docker-compose.yml.txt`.

### Error #6: Port 8080 Already in Use

```text
Bind for 0.0.0.0:8080 failed: port is already allocated
ports are not available: exposing port TCP 0.0.0.0:8080
```

**Why it happens:** Another program on your PC is already using port 8080.

**The fix:** Find what is using it:

```powershell
netstat -ano | findstr :8080
```

Either close that program, or change the port in `docker-compose.yml` from `"8080:80"` to `"8081:80"` and then use `http://localhost:8081` everywhere this guide says 8080.

### Error #7: File Created With Wrong Name or Encoding

**Symptoms:** Docker warns that variables are not set (for example `The "MYSQL_PASSWORD" variable is not set`), or `docker compose` says no configuration file was found.

**Why it happens:** Windows hides file extensions by default, and Notepad or older PowerShell may have added `.txt` or saved in the wrong encoding.

**The fix:** Run `dir -Force` and confirm you see exactly `.env` and `docker-compose.yml`. If not, delete the wrong files and re-run the commands in Steps 6 and 7 exactly as written.

---

## Part 4: Launch Your Lab

| Step | Command | Expected result |
| --- | --- | --- |
| 8 | `docker compose up -d` | Both containers show `Started` |
| 9 | `docker ps` | Both show `Up`, osTicket shows `(healthy)` |

### Step 8: Start the Containers

Make sure you're in your project folder:

```powershell
cd $HOME\Desktop\osticket-lab
docker compose up -d
```

The `-d` flag means detached mode: the containers run in the background so your terminal stays usable.

**Expected:**

```text
Container osticket-lab-mysql-1     Started
Container osticket-lab-osticket-1  Started
```

- **First time only:** Docker needs to download the images. This may take 1 to 3 minutes depending on your internet speed.
- **Windows Firewall:** if a Windows Security Alert pops up asking about Docker Desktop network access, click **Allow access**.

### Step 9: Verify Both Containers Are Running

```powershell
docker ps
```

Both containers should show **Up** status. osTicket will show **(healthy)** once fully initialized, which may take 30 to 60 seconds.

If a container shows **Exited** or **Restarting**, check the logs:

```powershell
docker compose logs osticket
```

---

## Part 5: Access osTicket in Your Browser

| Page | Address | Who uses it | Login |
| --- | --- | --- | --- |
| User portal | <http://localhost:8080> | End users | None |
| Admin panel | <http://localhost:8080/scp/login.php> | Staff and admins | `ostadmin` / `OsAdmin` |

### Step 10: Open the User Portal

<http://localhost:8080>

You should see the Support Center homepage with **Open a New Ticket** and **Check Ticket Status** buttons. This is the public-facing portal, what end users see.

### Step 11: Open the Admin Panel

<http://localhost:8080/scp/login.php>

| Field | Value |
| --- | --- |
| Username | `ostadmin` |
| Password | `OsAdmin` |

> [!IMPORTANT]
> Always use the full path `/scp/login.php`, not just `/scp` (it will refuse to connect).

---

## Part 6: Create and Resolve a Ticket

| Step | Who | Action | Result |
| --- | --- | --- | --- |
| 12 | User | Submit the ticket form | A ticket number appears |
| 13 | Admin | Open **Tickets** > **Open** > the ticket | Ticket details and tabs show |
| 14 | Admin | Post a reply and set status to Resolved | Ticket is resolved |

### Step 12: Submit a Ticket as a User

1. Go to <http://localhost:8080> and click **Open a New Ticket**
2. Fill in the form:

   | Field | Value |
   | --- | --- |
   | Name | Luke Duke |
   | Email | lukeduke@email.com |
   | Help Topic | General Inquiry |
   | Subject | Unable to access my account |
   | Message | I have been locked out of my account since this morning, please help. |

3. Click **Create Ticket**. You'll get a confirmation with your ticket number

### Step 13: Triage the Ticket as an Admin

1. Log back into the admin panel at <http://localhost:8080/scp/login.php>
2. Click **Tickets**, then **Open**, to see all open tickets
3. Click the ticket you just submitted

Inside the ticket you'll find:

- **Post Reply** tab: respond to the user
- **Post Internal Note** tab: leave notes only staff can see (not visible to users)
- **Ticket Status:** change from Open to Resolved/Closed
- **Assign:** assign to a specific agent

### Step 14: Respond and Resolve the Ticket

1. Click the **Post Reply** tab
2. Type: *"Hi Luke, I've located your account and reset your credentials. Please check your email for a temporary password."*
3. Change **Ticket Status** to **Resolved**
4. Click **Post Reply**

---

## Part 7: Shut Down Your Lab

| Step | Command | What happens to your data |
| --- | --- | --- |
| 15 | `docker compose down` | Containers stop, data is kept |
| 16 | `docker compose up -d` | Containers restart, data is restored |

### Step 15: Stop the Containers

```powershell
docker compose down
```

**Expected:** containers and network removed. Your data is still saved.

| Command | What It Does |
| --- | --- |
| `docker compose down` | Stops containers, **keeps** your data |
| `docker compose down --volumes` | Stops containers, **deletes** all data (full reset) |

### Step 16: Start It Again Later

Make sure Docker Desktop is open and shows **Engine running**, then:

```powershell
cd $HOME\Desktop\osticket-lab
docker compose up -d
```

Your data will be exactly where you left it.

> [!TIP]
> To save resources, you can quit Docker Desktop completely when you're not using the lab (right-click the whale icon in the system tray and choose **Quit Docker Desktop**).

---

## Part 8: Quick Reference Cheat Sheet

### Key Commands

| Command | What It Does |
| --- | --- |
| `docker compose up -d` | Start all containers in background |
| `docker compose down` | Stop containers, keep data |
| `docker compose down --volumes` | Stop containers, delete all data |
| `docker ps` | Show all running containers |
| `docker compose logs osticket` | View osTicket container logs |
| `docker compose logs mysql` | View MySQL container logs |
| `docker system prune -af` | Full cleanup of all Docker data |
| `Get-Content .env` | Show the contents of your `.env` file |
| `dir -Force` | List files, including hidden ones |

### Key URLs

| URL | What It Is |
| --- | --- |
| <http://localhost:8080> | User-facing ticket portal |
| <http://localhost:8080/scp/login.php> | Admin/staff login page |

### Mac vs. Windows Differences

| Topic | Mac Version | Windows Intel Version |
| --- | --- | --- |
| Terminal | Terminal (zsh) | PowerShell |
| Check chip | `uname -m` | `systeminfo \| findstr /C:"System Type"` |
| Docker download | Mac `.dmg` (arm64 or amd64) | Windows `.exe` installer (amd64) |
| Extra setup | None | WSL 2 and BIOS virtualization |
| Folder path | `~/Desktop/osticket-lab` | `$HOME\Desktop\osticket-lab` |
| Create files | `cat > file << 'EOF'` | `@' ... '@ \| Set-Content -Encoding ascii` |
| Compose command | `docker-compose` | `docker compose` |
| `platform: linux/amd64` | Required on Apple Silicon | Not needed on Intel |

---

## Demonstration

Used Docker Desktop and PowerShell to set up osTicket with a MySQL database. Created a support ticket, assigned priority, documented the issue, and resolved it.

<!-- Add your screenshots here, e.g.:
![User portal](screenshots/user-portal.png)
![Admin panel](screenshots/admin-panel.png)
![Resolved ticket](screenshots/resolved-ticket.png)
-->

## Conclusion

This lab improved my practical skills in Docker, troubleshooting, and IT support ticket management.

---

> [!CAUTION]
> The credentials in this guide (`osticketpass`, `ostadmin` / `OsAdmin`) are for a local lab only. Never reuse them on a real or internet-facing system.
