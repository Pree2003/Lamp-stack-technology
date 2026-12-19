# LAMP Stack Deployment on AWS EC2

## Introduction

This project demonstrates the deployment and configuration of a LAMP (Linux, Apache, MySQL, and PHP) stack on an Amazon Web Services (AWS) EC2 instance running Ubuntu Linux.

The objective was to build a functional web server environment by installing and configuring the four core components of the LAMP stack. Apache was configured to serve web content, MySQL was installed for database management, and PHP was integrated with Apache to enable server-side scripting and dynamic content processing.

As part of the implementation, I provisioned and accessed the EC2 instance using SSH, configured Apache Virtual Hosts, managed Linux services, and performed local and external tests to verify the web server's functionality.

This hands-on project strengthened my practical understanding of Linux server administration, AWS cloud infrastructure, web server configuration, database management, and the integration of web technologies.

# LAMP Stack Deployment on AWS EC2

> Hands-on deployment of a Linux, Apache, MySQL, and PHP (LAMP) environment on AWS EC2 — from provisioning the server to configuring each layer and verifying the full stack works end to end.

![AWS](https://img.shields.io/badge/AWS-EC2-orange)
![Linux](https://img.shields.io/badge/Linux-Ubuntu-E95420)
![Apache](https://img.shields.io/badge/Apache-Web%20Server-D22128)
![MySQL](https://img.shields.io/badge/MySQL-Database-4479A1)
![PHP](https://img.shields.io/badge/PHP-Runtime-777BB4)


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

<img width="483" height="268" alt="image" src="https://github.com/user-attachments/assets/bf32c6ed-be0e-4782-98d5-87686a9a7f3c" />


I launched an Ubuntu EC2 instance (`t3.micro`) on AWS, configured security group rules to allow SSH and HTTP traffic, and connected to it remotely using SSH with a private key pair generated at launch.

<img width="390" height="298" alt="image" src="https://github.com/user-attachments/assets/53d88c2c-9bbc-46a3-978e-b75878656dde" />

<img width="360" height="200" alt="image" src="https://github.com/user-attachments/assets/4a96a7b4-e6c3-4ea8-a24b-ede010cc57b1" />


```bash
sudo apt update
sudo apt upgrade
```
Updating and upgrading systems

## 2. Apache Web Server


<img width="374" height="241" alt="image" src="https://github.com/user-attachments/assets/c57b4d5d-12e9-4467-9083-6040c4fb89a7" />

<img width="343" height="275" alt="image" src="https://github.com/user-attachments/assets/7c8e2b25-ed92-4686-abd8-82d532e6fd9a" />


I installed Apache, enabled it to start on boot, verified the service was active, and confirmed it was serving requests — first locally with `curl`, then externally through a browser.

```bash
sudo apt install apache2 -y
sudo systemctl enable apache2
sudo systemctl status apache2
curl http://localhost:80
```

## 3. MySQL Database

<img width="412" height="242" alt="image" src="https://github.com/user-attachments/assets/daa080ea-d618-44a6-b029-456b906fbab7" />

<img width="415" height="219" alt="image" src="https://github.com/user-attachments/assets/1e318c49-75ee-49d6-8f10-7d2bf174cb49" />


I installed MySQL, enabled the service, set a root password, and ran `mysql_secure_installation` to remove insecure defaults (anonymous users, remote root login, the test database). I then confirmed authenticated login worked.

```bash
sudo apt install mysql-server -y
sudo systemctl enable --now mysql
sudo mysql_secure_installation
sudo mysql -p
```


## 4. PHP Runtime

<img width="413" height="248" alt="image" src="https://github.com/user-attachments/assets/38062be4-c7d9-483a-b49c-b305e4ef408f" />


I installed PHP along with `libapache2-mod-php` (so Apache can process PHP files) and `php-mysql` (so PHP can talk to the database), then verified the installed version.

```bash
sudo apt install php libapache2-mod-php php-mysql -y
php -v
```

## 5. Apache Virtual Host & Document Root

<img width="416" height="191" alt="image" src="https://github.com/user-attachments/assets/351a71ae-c826-42ce-bbed-2371e592e4fc" />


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

After disabling the default site (`a2dissite 000-default`), enabling the new one (`a2ensite projectlamp.conf`), and testing the config for syntax errors, I reloaded Apache and confirmed the site was serving correctly:

<img width="413" height="129" alt="image" src="https://github.com/user-attachments/assets/4a4648bf-9634-4fbd-bf6b-b11b32271324" />


```bash
sudo a2dissite 000-default.conf
sudo a2ensite projectlamp.conf
sudo apache2ctl configtest
sudo systemctl reload apache2
```

I also updated `/etc/apache2/mods-enabled/dir.conf` so `index.php` takes priority over `index.html`, letting the PHP entry point load by default for the project directory.

---

## 6. Verifying PHP Through Apache

<img width="419" height="120" alt="image" src="https://github.com/user-attachments/assets/0b126013-74ed-4119-91b8-1f6a69d923a9" />


Finally, I created a PHP test script in the project's document root and confirmed Apache correctly processed it, returning the PHP info page.

```bash
echo "<?php phpinfo(); ?>" | sudo tee /var/www/projectlamp/index.php
```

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
