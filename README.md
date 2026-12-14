# Awesome Local Dev

> Local web development environments, MAMP and XAMPP alternatives and the tools that run next to them.

![Entries](https://img.shields.io/badge/entries-21-blue) [![License: CC0-1.0](https://img.shields.io/badge/license-CC0--1.0-lightgrey)](LICENSE)

Software that runs a web stack on a developer machine: desktop bundles of web server, PHP and database, container-based environments, and companion tools for local HTTPS, mail catching, tunnels and runtime version management. Open-source and commercial products are both welcome. Out of scope: hosting and staging platforms, general-purpose container runtimes, IDEs and editors.

## Contents

- [Desktop stacks](#desktop-stacks)
- [Container-based environments](#container-based-environments)
- [Local HTTPS](#local-https)
- [Mail catching](#mail-catching)
- [Tunnels](#tunnels)
- [Runtime version managers](#runtime-version-managers)
- [Contributing](#contributing)
- [License](#license)

## Desktop stacks

Apps and installers that run a web server, PHP and a database directly on the machine.

- [DevKinsta](https://katalog.nks-hub.cz/en/entries/devkinsta) - Docker-based desktop app from Kinsta for creating local WordPress sites, with a database manager, an email inbox and optional push to Kinsta hosting. · [web](https://kinsta.com/devkinsta/)
- [FlyEnv](https://katalog.nks-hub.cz/en/entries/flyenv) - Desktop app that installs and runs several versions of PHP, Node.js, web servers and databases side by side without containers. · [web](https://flyenv.com) · [repo](https://github.com/xpf0000/FlyEnv) ![stars](https://img.shields.io/github/stars/xpf0000/FlyEnv?style=flat)
- [Laragon](https://katalog.nks-hub.cz/en/entries/laragon) - Windows development environment that bundles Apache, Nginx, PHP, MySQL, Node.js and other services and creates a virtual host for each project folder. · [web](https://laragon.org)
- [Laravel Herd](https://katalog.nks-hub.cz/en/entries/laravel-herd) - Desktop app for macOS and Windows that ships PHP, Nginx and Node.js as native binaries and serves Laravel and other PHP sites from parked folders. · [web](https://herd.laravel.com)
- [Local](https://katalog.nks-hub.cz/en/entries/local) - Desktop app for building WordPress sites on your own machine, with one-click site creation, per-site PHP and web server settings and shareable live links. · [web](https://localwp.com)
- [MAMP](https://katalog.nks-hub.cz/en/entries/mamp) - Bundle of Apache, Nginx, MySQL and PHP for macOS and Windows, with a paid PRO edition that adds multiple hosts and a PHP version per host. · [web](https://www.mamp.info)
- [NKS WebDev Console](https://katalog.nks-hub.cz/en/entries/nks-webdev-console) - Local web development environment for Windows, macOS and Linux that manages Apache, PHP, MySQL or MariaDB, TLS certificates, Redis and Cloudflare Tunnel. · [web](https://nks-hub.cz/reference/repo-webdev-console) · [repo](https://github.com/nks-hub/webdev-console) ![stars](https://img.shields.io/github/stars/nks-hub/webdev-console?style=flat)
- [ServBay](https://katalog.nks-hub.cz/en/entries/servbay) - Local web development environment for macOS and Windows that manages PHP, Node.js, Python, databases, local domains and TLS certificates from one app. · [web](https://www.servbay.com)
- [WampServer](https://katalog.nks-hub.cz/en/entries/wampserver) - Windows stack of Apache, PHP and MySQL or MariaDB with a tray menu for switching versions and editing configuration. · [web](https://sourceforge.net/projects/wampserver/)
- [XAMPP](https://katalog.nks-hub.cz/en/entries/xampp) - Apache distribution with MariaDB, PHP and Perl packaged as a single installer for Windows, Linux and macOS. · [web](https://www.apachefriends.org) · [repo](https://github.com/ApacheFriends/xampp-build) ![stars](https://img.shields.io/github/stars/ApacheFriends/xampp-build?style=flat)

## Container-based environments

Tools that build per-project environments on Docker.

- [DDEV](https://katalog.nks-hub.cz/en/entries/ddev) - Docker-based local environments for PHP, Node.js and Python projects, configured per project and started with a single command. · [web](https://ddev.com) · [repo](https://github.com/ddev/ddev) ![stars](https://img.shields.io/github/stars/ddev/ddev?style=flat)
- [Lando](https://katalog.nks-hub.cz/en/entries/lando) - Command-line tool that builds Docker-based development environments from a Landofile, with recipes for Drupal, WordPress, Laravel and other stacks. · [web](https://lando.dev) · [repo](https://github.com/lando/lando) ![stars](https://img.shields.io/github/stars/lando/lando?style=flat)
- [Laradock](https://katalog.nks-hub.cz/en/entries/laradock) - Collection of Docker Compose services and images for PHP development, covering web servers, databases, caches, queues and search engines. · [web](https://laradock.io) · [repo](https://github.com/laradock/laradock) ![stars](https://img.shields.io/github/stars/laradock/laradock?style=flat)

## Local HTTPS

Tools that issue certificates trusted on the local machine.

- [Caddy](https://katalog.nks-hub.cz/en/entries/caddy) - Web server that obtains and renews TLS certificates on its own and issues locally trusted certificates for localhost and internal host names. · [web](https://caddyserver.com) · [repo](https://github.com/caddyserver/caddy) ![stars](https://img.shields.io/github/stars/caddyserver/caddy?style=flat)
- [mkcert](https://katalog.nks-hub.cz/en/entries/mkcert) - Command-line tool that creates a local certificate authority, installs it into system and browser trust stores and issues certificates for local host names. · [repo](https://github.com/FiloSottile/mkcert) ![stars](https://img.shields.io/github/stars/FiloSottile/mkcert?style=flat)

## Mail catching

Fake SMTP servers that keep outgoing mail on the machine and show it in a browser.

- [Mailpit](https://katalog.nks-hub.cz/en/entries/mailpit) - Email testing tool that accepts mail over SMTP and shows it in a web interface with search, HTML compatibility checks and a REST API. · [web](https://mailpit.axllent.org) · [repo](https://github.com/axllent/mailpit) ![stars](https://img.shields.io/github/stars/axllent/mailpit?style=flat)
- [smtp4dev](https://katalog.nks-hub.cz/en/entries/smtp4dev) - Fake SMTP server for development that stores received messages and displays them in a web interface, with IMAP access and Docker images. · [repo](https://github.com/rnwood/smtp4dev) ![stars](https://img.shields.io/github/stars/rnwood/smtp4dev?style=flat)

## Tunnels

Ways to reach a local site from the public internet.

- [cloudflared](https://katalog.nks-hub.cz/en/entries/cloudflared) - Command-line client for Cloudflare Tunnel that publishes a local service on a public host name through an outbound connection, with no open ports. · [web](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) · [repo](https://github.com/cloudflare/cloudflared) ![stars](https://img.shields.io/github/stars/cloudflare/cloudflared?style=flat)
- [ngrok](https://katalog.nks-hub.cz/en/entries/ngrok) - Hosted tunneling service with a command-line agent that exposes a local port on a public HTTPS address and lets you inspect and replay requests. · [web](https://ngrok.com)

## Runtime version managers

Tools that install and switch versions of language runtimes per project.

- [asdf](https://katalog.nks-hub.cz/en/entries/asdf) - Version manager that handles many language runtimes through plugins and pins versions per project in a .tool-versions file. · [web](https://asdf-vm.com) · [repo](https://github.com/asdf-vm/asdf) ![stars](https://img.shields.io/github/stars/asdf-vm/asdf?style=flat)
- [mise](https://katalog.nks-hub.cz/en/entries/mise) - Command-line tool that installs and switches versions of Node.js, Python, PHP and other runtimes per project and also manages environment variables and tasks. · [web](https://mise.jdx.dev) · [repo](https://github.com/jdx/mise) ![stars](https://img.shields.io/github/stars/jdx/mise?style=flat)

## Contributing

One project is one JSON file in `entries/`. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to propose one, and [AGENTS.md](AGENTS.md) holds the file format and the rules for people and coding agents.
This README is generated after every merge, so changes made to it by hand are overwritten.

Every entry is also published in the [NKS Hub catalog](https://katalog.nks-hub.cz), and each project name above links to its catalog page.

## License

[CC0 1.0 Universal](LICENSE). The list data is dedicated to the public domain. The icons in `icons/` belong to their projects; CC0 does not cover them.
