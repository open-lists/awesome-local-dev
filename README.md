# Awesome Local Dev [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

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

## Desktop stacks

Apps and installers that run a web server, PHP and a database directly on the machine.

- [DevKinsta](https://kinsta.com/devkinsta/) - Docker-based desktop app from Kinsta for creating local WordPress sites, with a database manager, an email inbox and optional push to Kinsta hosting. · [catalog](https://katalog.nks-hub.cz/en/entries/devkinsta) · [web](https://kinsta.com/devkinsta/)
- [FlyEnv](https://flyenv.com) - Desktop app that installs and runs several versions of PHP, Node.js, web servers and databases side by side without containers. · [catalog](https://katalog.nks-hub.cz/en/entries/flyenv) · [web](https://flyenv.com) · [repo](https://github.com/xpf0000/FlyEnv) ![stars](https://img.shields.io/github/stars/xpf0000/FlyEnv?style=flat)
- [Laragon](https://laragon.org) - Windows development environment that bundles Apache, Nginx, PHP, MySQL, Node.js and other services and creates a virtual host for each project folder. · [catalog](https://katalog.nks-hub.cz/en/entries/laragon) · [web](https://laragon.org)
- [Laravel Herd](https://herd.laravel.com) - Desktop app for macOS and Windows that ships PHP, Nginx and Node.js as native binaries and serves Laravel and other PHP sites from parked folders. · [catalog](https://katalog.nks-hub.cz/en/entries/laravel-herd) · [web](https://herd.laravel.com)
- [Local](https://localwp.com) - Desktop app for building WordPress sites on your own machine, with one-click site creation, per-site PHP and web server settings and shareable live links. · [catalog](https://katalog.nks-hub.cz/en/entries/local) · [web](https://localwp.com)
- [MAMP](https://www.mamp.info) - Bundle of Apache, Nginx, MySQL and PHP for macOS and Windows, with a paid PRO edition that adds multiple hosts and a PHP version per host. · [catalog](https://katalog.nks-hub.cz/en/entries/mamp) · [web](https://www.mamp.info)
- [NKS WebDev Console](https://nks-hub.cz/reference/repo-webdev-console) - Local web development environment for Windows, macOS and Linux that manages Apache, PHP, MySQL or MariaDB, TLS certificates, Redis and Cloudflare Tunnel. · [catalog](https://katalog.nks-hub.cz/en/entries/nks-webdev-console) · [web](https://nks-hub.cz/reference/repo-webdev-console) · [repo](https://github.com/nks-hub/webdev-console) ![stars](https://img.shields.io/github/stars/nks-hub/webdev-console?style=flat)
- [ServBay](https://www.servbay.com) - Local web development environment for macOS and Windows that manages PHP, Node.js, Python, databases, local domains and TLS certificates from one app. · [catalog](https://katalog.nks-hub.cz/en/entries/servbay) · [web](https://www.servbay.com)
- [WampServer](https://sourceforge.net/projects/wampserver/) - Windows stack of Apache, PHP and MySQL or MariaDB with a tray menu for switching versions and editing configuration. · [catalog](https://katalog.nks-hub.cz/en/entries/wampserver) · [web](https://sourceforge.net/projects/wampserver/)
- [XAMPP](https://www.apachefriends.org) - Apache distribution with MariaDB, PHP and Perl packaged as a single installer for Windows, Linux and macOS. · [catalog](https://katalog.nks-hub.cz/en/entries/xampp) · [web](https://www.apachefriends.org) · [repo](https://github.com/ApacheFriends/xampp-build) ![stars](https://img.shields.io/github/stars/ApacheFriends/xampp-build?style=flat)

## Container-based environments

Tools that build per-project environments on Docker.

- [DDEV](https://ddev.com) - Docker-based local environments for PHP, Node.js and Python projects, configured per project and started with a single command. · [catalog](https://katalog.nks-hub.cz/en/entries/ddev) · [web](https://ddev.com) · [repo](https://github.com/ddev/ddev) ![stars](https://img.shields.io/github/stars/ddev/ddev?style=flat)
- [Lando](https://lando.dev) - Command-line tool that builds Docker-based development environments from a Landofile, with recipes for Drupal, WordPress, Laravel and other stacks. · [catalog](https://katalog.nks-hub.cz/en/entries/lando) · [web](https://lando.dev) · [repo](https://github.com/lando/lando) ![stars](https://img.shields.io/github/stars/lando/lando?style=flat)
- [Laradock](https://laradock.io) - Collection of Docker Compose services and images for PHP development, covering web servers, databases, caches, queues and search engines. · [catalog](https://katalog.nks-hub.cz/en/entries/laradock) · [web](https://laradock.io) · [repo](https://github.com/laradock/laradock) ![stars](https://img.shields.io/github/stars/laradock/laradock?style=flat)

## Local HTTPS

Tools that issue certificates trusted on the local machine.

- [Caddy](https://caddyserver.com) - Web server that obtains and renews TLS certificates on its own and issues locally trusted certificates for localhost and internal host names. · [catalog](https://katalog.nks-hub.cz/en/entries/caddy) · [web](https://caddyserver.com) · [repo](https://github.com/caddyserver/caddy) ![stars](https://img.shields.io/github/stars/caddyserver/caddy?style=flat)
- [mkcert](https://github.com/FiloSottile/mkcert) - Command-line tool that creates a local certificate authority, installs it into system and browser trust stores and issues certificates for local host names. · [catalog](https://katalog.nks-hub.cz/en/entries/mkcert) · [repo](https://github.com/FiloSottile/mkcert) ![stars](https://img.shields.io/github/stars/FiloSottile/mkcert?style=flat)

## Mail catching

Fake SMTP servers that keep outgoing mail on the machine and show it in a browser.

- [Mailpit](https://mailpit.axllent.org) - Email testing tool that accepts mail over SMTP and shows it in a web interface with search, HTML compatibility checks and a REST API. · [catalog](https://katalog.nks-hub.cz/en/entries/mailpit) · [web](https://mailpit.axllent.org) · [repo](https://github.com/axllent/mailpit) ![stars](https://img.shields.io/github/stars/axllent/mailpit?style=flat)
- [smtp4dev](https://smtp4dev.github.io/) - Fake SMTP server for development that stores received messages and displays them in a web interface, with IMAP access and Docker images. · [catalog](https://katalog.nks-hub.cz/en/entries/smtp4dev) · [web](https://smtp4dev.github.io/) · [repo](https://github.com/smtp4dev/smtp4dev) ![stars](https://img.shields.io/github/stars/smtp4dev/smtp4dev?style=flat)

## Tunnels

Ways to reach a local site from the public internet.

- [cloudflared](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) - Command-line client for Cloudflare Tunnel that publishes a local service on a public host name through an outbound connection, with no open ports. · [catalog](https://katalog.nks-hub.cz/en/entries/cloudflared) · [web](https://developers.cloudflare.com/cloudflare-one/networks/connectors/cloudflare-tunnel/) · [repo](https://github.com/cloudflare/cloudflared) ![stars](https://img.shields.io/github/stars/cloudflare/cloudflared?style=flat)
- [ngrok](https://ngrok.com) - Hosted tunneling service with a command-line agent that exposes a local port on a public HTTPS address and lets you inspect and replay requests. · [catalog](https://katalog.nks-hub.cz/en/entries/ngrok) · [web](https://ngrok.com)

## Runtime version managers

Tools that install and switch versions of language runtimes per project.

- [asdf](https://asdf-vm.com) - Version manager that handles many language runtimes through plugins and pins versions per project in a .tool-versions file. · [catalog](https://katalog.nks-hub.cz/en/entries/asdf) · [web](https://asdf-vm.com) · [repo](https://github.com/asdf-vm/asdf) ![stars](https://img.shields.io/github/stars/asdf-vm/asdf?style=flat)
- [mise](https://mise.jdx.dev) - Command-line tool that installs and switches versions of Node.js, Python, PHP and other runtimes per project and also manages environment variables and tasks. · [catalog](https://katalog.nks-hub.cz/en/entries/mise) · [web](https://mise.jdx.dev) · [repo](https://github.com/jdx/mise) ![stars](https://img.shields.io/github/stars/jdx/mise?style=flat)

## Contributing

One project is one JSON file in `entries/`. [CONTRIBUTING.md](CONTRIBUTING.md) explains how to propose one, and [AGENTS.md](AGENTS.md) holds the file format and the rules for people and coding agents.
This README is generated after every merge, so changes made to it by hand are overwritten.

Every entry is also published in the [NKS Hub catalog](https://katalog.nks-hub.cz), and the catalog link after a description opens its page there.

The list data is dedicated to the public domain under CC0 1.0. Icons and images belong to their projects; CC0 does not cover them.
