# Lamp-stack-technology

# LAMP Stack Deployment on AWS EC2

> Hands-on deployment of a Linux, Apache, MySQL, and PHP (LAMP) environment on AWS EC2 — from provisioning the server to configuring each layer and verifying the full stack works end to end.

![AWS](https://img.shields.io/badge/AWS-EC2-orange)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420)
![Apache](https://img.shields.io/badge/Apache-Web%20Server-D22128)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1)
![PHP](https://img.shields.io/badge/PHP-Runtime-777BB4)

![LAMP stack overview](images/01-lamp-overview.png)

---

## Project Overview

I deployed a traditional **LAMP stack** on an AWS EC2 Ubuntu server, covering the full path from provisioning cloud infrastructure to configuring each application tier and verifying they work together.

### Stack

| Layer                 | Technology   | Purpose                       |
| --------------------- | ------------ | ------------------------------ |
| Cloud                 | AWS EC2      | Compute infrastructure        |
| Operating System      | Ubuntu Linux | Server operating environment  |
| Web Server            | Apache       | Handles HTTP requests         |
| Application Runtime   | PHP          | Executes server-side PHP code |
| Database              | MySQL        | Relational database service   |
| Remote Administration | SSH          | Secure server administration  |

---

## Architecture

```text
                         Internet
                            │
                            │ HTTP :80
                            ▼
                  ┌─────────────────────┐
                  │       AWS EC2        │
                  │    Ubuntu Server     │
                  │                      │
                  │  ┌────────────────┐  │
                  │  │     Apache      │  │
                  │  │   Web Server    │  │
                  │  └───────┬────────┘  │
                  │          ▼           │
                  │  ┌────────────────┐  │
                  │  │      PHP        │  │
                  │  │    Runtime      │  │
                  │  └───────┬────────┘  │
                  │          ▼           │
                  │  ┌────────────────┐  │
                  │  │     MySQL       │  │
                  │  │    Database     │  │
                  │  └────────────────┘  │
                  └─────────────────────┘
                            ▲
                            │ SSH :22
                            │
                    Administrator
```

---

## 1. Provisioning the EC2 Instance

I launched an Ubuntu EC2 instance (`t3.micro`) on AWS, configured security group rules to allow SSH and HTTP traffic, and connected to it remotely using SSH with a private key pair generated at launch.

```bash
sudo apt update
sudo apt upgrade
```

![Updating and upgrading system packages](images/02-update-upgrade-packages.jpeg)

---

## 2. Apache Web Server

I installed Apache, enabled it to start on boot, verified the service was active, and confirmed it was serving requests — first locally with `curl`, then externally through a browser.

```bash
sudo apt install apache2 -y
sudo systemctl enable apache2
sudo systemctl status apache2
curl http://localhost:80
```

<p float="left">
  <img src="images/03-apache-enable.jpeg" width="45%" alt="Enabling Apache to start on boot" />
  <img src="images/04-apache-status.jpeg" width="45%" alt="Checking Apache service status" />
</p>

![Testing Apache locally with curl](images/05-apache-curl-localhost.jpeg)

---

## 3. MySQL Database

I installed MySQL, enabled the service, set a root password, and ran `mysql_secure_installation` to remove insecure defaults (anonymous users, remote root login, the test database). I then confirmed authenticated login worked.

```bash
sudo apt install mysql-server -y
sudo systemctl enable --now mysql
sudo mysql_secure_installation
sudo mysql -p
```

<p float="left">
  <img src="images/06-mysql-install.jpeg" width="45%" alt="Installing MySQL" />
  <img src="images/07-mysql-status.jpeg" width="45%" alt="Checking MySQL service status" />
</p>

<p float="left">
  <img src="images/08-mysql-secure-installation.png" width="45%" alt="Running mysql_secure_installation" />
  <img src="images/09-mysql-login-auth.jpeg" width="45%" alt="Logging into MySQL with password authentication" />
</p>

> **Note:** all credentials used during setup are placeholders/redacted — none are committed to this repo.

---

## 4. PHP Runtime

I installed PHP along with `libapache2-mod-php` (so Apache can process PHP files) and `php-mysql` (so PHP can talk to the database), then verified the installed version.

```bash
sudo apt install php libapache2-mod-php php-mysql -y
php -v
```

<p float="left">
  <img src="images/10-php-install.png" width="45%" alt="Installing PHP and required modules" />
  <img src="images/11-php-version-check.png" width="45%" alt="Confirming the installed PHP version" />
</p>

---

## 5. Apache Virtual Host & Document Root

Rather than using Apache's default site, I created a dedicated document root and a custom virtual host for the project:

```text
DocumentRoot: /var/www/projectlamp
Config file:  /etc/apache2/sites-available/projectlamp.conf
```

```apache
<VirtualHost *:80>
    ServerName projectlamp
    ServerAlias www.projectlamp
    ServerAdmin webmaster@localhost

    DocumentRoot /var/www/projectlamp

    ErrorLog ${APACHE_LOG_DIR}/error.log
    CustomLog ${APACHE_LOG_DIR}/access.log combined
</VirtualHost>
```

![Apache virtual host configuration file](images/12-apache-virtualhost-config.png)

After disabling the default site (`a2dissite 000-default`), enabling the new one (`a2ensite projectlamp.conf`), and testing the config for syntax errors, I reloaded Apache and confirmed the site was serving correctly:

```bash
sudo a2dissite 000-default.conf
sudo a2ensite projectlamp.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

![Fixing config errors and confirming the virtual host is working](images/13-virtualhost-test-working.png)

I also updated `/etc/apache2/mods-enabled/dir.conf` so `index.php` takes priority over `index.html`, letting the PHP entry point load by default for the project directory.

---

## 6. Verifying PHP Through Apache

Finally, I created a PHP test script in the project's document root and confirmed Apache correctly processed it, returning the PHP info page.

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/projectlamp/index.php
```

<p float="left">
  <img src="images/14-php-test-script.png" width="45%" alt="Creating the PHP test script" />
  <img src="images/15-php-info-page.png" width="45%" alt="PHP info page confirming PHP is working" />
</p>

### Verification Matrix

| Component    | Verification                 | Expected Result           |
| ------------ | ------------------------------ | -------------------------- |
| Ubuntu       | SSH connection                | Server accessible          |
| Apache       | `systemctl status apache2`    | Service active              |
| Apache       | `apache2ctl configtest`       | Configuration valid         |
| HTTP         | `curl http://localhost:80`    | HTTP response returned      |
| MySQL        | Authenticated database login  | Database accessible         |
| PHP          | `php -v`                      | PHP installed                |
| PHP + Apache | PHP test page                 | PHP executed successfully   |
| Virtual Host | Browser request                | Project served by Apache    |

---

## Security Considerations

- SSH access used an EC2 private key pair; the key itself is never committed to this repo.
- MySQL was locked down with `mysql_secure_installation` immediately after install.
- Every screenshot in this repo has been reviewed — real IP addresses, instance IDs, key file paths, and usernames from the original setup have been excluded or redacted before publishing.

---

## Repository Structure

```text
lampstaack-proj/
│
├── README.md
├── Lampproject.dox.docx        # Original detailed write-up
└── images/                      # Screenshots referenced above
```

The original `Lampproject.dox.docx` contains the full step-by-step write-up this README is distilled from. A future improvement is migrating that content into native Markdown under `docs/` so it's searchable directly on GitHub.

---

## Tech Stack & Skills Demonstrated

**AWS EC2 · Ubuntu Linux · Apache · PHP · MySQL · SSH · HTTP · Bash/Linux CLI**

- Cloud infrastructure provisioning and SSH-based server administration
- Apache installation, virtual host configuration, and service management (`systemctl`)
- MySQL installation, security hardening, and authenticated access
- PHP installation and integration with Apache and MySQL
- Ubuntu package management (`apt`) and configuration validation/debugging
- HTTP testing (`curl`) and end-to-end deployment verification



## Project Outcome

A fully functional LAMP environment running on AWS EC2, with Apache, PHP, and MySQL configured, integrated, and verified both locally and through a custom virtual host.
