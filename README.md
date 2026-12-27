# Pink Host

**Free to use, privately or commercially. Not open source: see [LICENSE](LICENSE).**

Pink Host is a hosting control panel for Debian 13. It runs websites, mail,
databases and DNS on a single server, managed from the browser.

## Install
On a clean Debian 13 server (amd64), as root:

    curl -fsSL https://github.com/txctesi/PinkHost/releases/latest/download/install.sh | bash

It asks nothing. At the end it shows the address of the panel and the password.
The same command updates an existing server.

2 GB of memory are recommended, 4 GB with the antivirus. A VM, a system container
or a physical machine will do; Docker will not.

## What it does
- Websites with automatic SSL, several PHP versions, SFTP and encrypted FTP
- Mail with webmail, antispam and optional antivirus
- MariaDB and PostgreSQL, managed inside the panel
- DNS, firewall, country blocking and a Cloudflare-only mode
- Encrypted backups, with a separate backup machine and restore tests
- Accounts with separate rights for each domain and service, Active Directory
  and two-step sign-in
- Import from other hosting panels

## Security
Pink Host has not had an independent security audit yet. Please report security
problems privately to dan.oancea@wikit.ro, not in a public issue.

Copyright (c) 2026 Dan Oancea. All rights reserved.
