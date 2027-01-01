<p align="center">
  <img src="https://github.com/bloxent/.github/raw/main/profile/banner.png" alt="Bloxent, extensions for Pterodactyl v2" width="100%">
</p>

<p align="center">
  <a href="#install">Install</a> &nbsp;&nbsp;
  <a href="https://bloxent.github.io/">Website with pictures</a> &nbsp;&nbsp;
  <a href="https://github.com/bloxent/bloxent">The tool</a> &nbsp;&nbsp;
  <a href="https://github.com/bloxent/roost">The look</a> &nbsp;&nbsp;
  <a href="#extensions">64 extensions</a> &nbsp;&nbsp;
  <a href="https://github.com/bloxent/starter">Build your own</a> &nbsp;&nbsp;
  <a href="#بالعربية">العربية</a>
</p>

## What Bloxent is

**Extensions and a new look for Pterodactyl v2 and for Paymenter. Installed with one command, undone with another.** A volunteer project by Zrzur.

There are 64 extensions, for worlds, players, mods, backups and more. They do their work in the panel itself, in the browser.

- **For your game:** Minecraft plugins, mods, versions and worlds, and pages of their own for Rust, ARK, FiveM, Palworld, Valheim, Terraria, Counter-Strike 2 and more
- **For every server:** backups, a trash for deleted files, logs that say why a server does not start, alerts, databases, planned restarts
- **For the owner:** tickets, staff roles, subdomains, a status page, statistics, actions on many servers at once
- **Roost**, the new look: every server is its own world, and in its studio you press any part of the panel and change it
- **`blx`**, the tool: one line installs, `blx undo` goes back

Every extension speaks English, Arabic, German, French, Spanish, Russian and Chinese. There is no advertising and no tracking.

### Why it is called Bloxent

*Blox* are blocks, *extent* is how far something reaches. Your panel is the base, every extension is one block you put on it, and the panel reaches as far as you build. The logo shows it: three blocks stand, the fourth is just arriving. A block comes out again too, with `blx undo`, and the panel stands as before.

## Install

Every extension here is an ordinary extension of Pterodactyl's own extension system. You can install it with our tool or without it.

| | Without our tool | With `blx` on the machine | With our page **Admin, Bloxent** |
|---|---|---|---|
| **How** | Download the `.pteroext` file from the releases of the extension. In the panel: **Admin, Extensions, Install**, choose the file, tick **Enable after install** | `blx install saves` | One press |
| **Afterwards** | The panel does not check whether it still runs | `blx` looks at the panel. If it does not answer, everything goes back | The page looks whether the extension starts. An update that does not start goes back |
| **Going back** | Remove the extension in the panel | `blx undo` | The version before, with one press |
| **Updates** | Install the newer file the same way | `blx update` | One press, or by themselves at night |

[Backups](https://github.com/bloxent/backups-plus), [Server List](https://github.com/bloxent/motd), [Scanner](https://github.com/bloxent/scanner) and [Web Domains](https://github.com/bloxent/proxy) also need our extension [Node](https://github.com/bloxent/node) and its small program on the machine of your game servers. `blx` brings the extension Node along; by hand you install it first. Roost is switched on under **Admin, Themes**.

**The tool.** On the Linux machine your panel is on, installed directly or in Docker:

    curl -fsSL https://github.com/bloxent/bloxent/releases/latest/download/install.sh | sh

The first time, this line brings everything: `blx`, its page in the admin area, all extensions and Roost. `blx undo` takes all of it back. If you would rather choose, bring only the tool and take what you like, by name or by the address of its page:

    curl -fsSL https://github.com/bloxent/bloxent/releases/latest/download/install.sh | sh -s -- --only-tool
    blx install saves
    blx install https://github.com/bloxent/market

| You want | You type |
|---|---|
| Everything, with the arrow keys | `blx` |
| Newer versions | `blx update` |
| The last change gone | `blx undo` |
| An extension gone | `blx remove saves` |
| To know what is wrong | `blx doctor` |

What was tested, and what not yet, stands in the [README of the tool](https://github.com/bloxent/bloxent#good-to-know-before-you-start).

## Roost, the look

Every server is a world of its own. The sun is up while it runs, and it is night when it is off.

<a href="https://github.com/bloxent/roost"><img src="https://github.com/bloxent/roost/raw/main/art/server.webp" alt="A server page in Roost, with a landscape, numbers and the console" width="100%"></a>

**Loupe** is its studio. Your real panel is in the middle. Press something, change it, and save when you like it. Nobody sees it before that.

<a href="https://github.com/bloxent/roost"><img src="https://github.com/bloxent/roost/raw/main/art/loupe.webp" alt="The studio Loupe: designs on the left, the real panel beside them" width="100%"></a>

Right to left in Arabic, and made for the phone too:

<p align="center"><a href="https://github.com/bloxent/roost"><img src="https://github.com/bloxent/roost/raw/main/art/arabic.webp" alt="The servers in Arabic, from right to left" width="68%"></a> <a href="https://github.com/bloxent/roost"><img src="https://github.com/bloxent/roost/raw/main/art/phone.webp" alt="The servers on a phone" width="26%"></a></p>

## Your shop with Paymenter

<p align="center">
  <a href="https://bloxent.github.io/paymenter/"><img src="https://github.com/bloxent/.github/raw/main/profile/banner-shop.png" alt="A shop with Paymenter in the look of the panel, on a computer and a phone" width="100%"></a>
</p>

You sell with [Paymenter](https://paymenter.org)? There are 42 extensions for it, with the same words and the same care:

    curl -fsSL https://github.com/bloxent/bloxent/releases/latest/download/install.sh | sh -s -- --shop

- **One design.** Roost dresses the shop too: choose one of 50, and shop and panel wear it. Change any page by looking at it, no file is edited
- **One sign-in,** and the server is made when it is paid. [Bridge](https://github.com/bloxent/paymenter-bridge) joins the two
- **New.** Real payments and real accounts at registrars or machine hosts were not tried. The README of each says exactly what was

| | |
|---|---|
| [Answers](https://github.com/bloxent/paymenter-answers) | Customers ask in their own words and get the answer from your own pages. And you see what nobody could answer. |
| [Backups](https://github.com/bloxent/paymenter-backups) | The whole shop in one encrypted file: database and files, read back after every backup, sent away, and brought back with one command. |
| [Bank transfer](https://github.com/bloxent/paymenter-bank) | Bills paid by transfer: a reference banks can check, a code for the banking app, and statements that pay the bills by themselves. |
| [Bloxent](https://github.com/bloxent/paymenter-bloxent) | All extensions of Bloxent on one page: put in, update and take back with one press. What does not work goes back by itself. |
| [Books](https://github.com/bloxent/paymenter-books) | What your hosting costs and what is left: costs with their bills, profit for each product and each node, files for the tax adviser, DATEV and Lexware Office. |
| [Bridge](https://github.com/bloxent/paymenter-bridge) | Your shop and your Pterodactyl panel as one: buying makes the server, one sign-in for both, and customers run their server from the shop. |
| [BTCPay](https://github.com/bloxent/paymenter-btcpay) | Bitcoin and Lightning over your own BTCPay Server. The money goes straight to your wallet, and nobody stands in between. |
| [Chat](https://github.com/bloxent/paymenter-chat) | Customers talk to you from every page. Your pages answer first, then your team, with cart, bills and servers of the person beside the talk. |
| [Credit](https://github.com/bloxent/paymenter-credit) | A wallet for your customers: history, bonus, gift cards, presents, codes for time and servers, points, and pages where people pay together. |
| [Datalix](https://github.com/bloxent/paymenter-datalix) | Sell servers, game servers, storage and Nextcloud of Datalix under your own name. |
| [Desk](https://github.com/bloxent/paymenter-desk) | A contact page, reports that find the server they are about by themselves, and notes, labels and things to do for your team. |
| [Domains](https://github.com/bloxent/paymenter-domains) | Sell domains from nine registrars, move them here, point them at a game server, or into the Cloudflare of the customer. |
| [Downloads](https://github.com/bloxent/paymenter-downloads) | Sell files with versions and the name of the buyer inside, keys from a list and licenses for your own programs, with a signed answer to whoever asks. |
| [Friends](https://github.com/bloxent/paymenter-friends) | Customers invite friends and both get something, with steps that rise. Partners with terms of their own can ask for money instead of credit. |
| [Guard](https://github.com/bloxent/paymenter-guard) | A second step by letter, signing in by a link, blocks, orders that look wrong, and the data of your customers in their own hands. |
| [Hosting](https://github.com/bloxent/paymenter-hosting) | Sell websites, mail, cloud storage, VPN, voice and media: thirteen systems from cPanel to Jellyfin, with one page for your customers. |
| [Identity](https://github.com/bloxent/paymenter-identity) | Know who orders: papers, age and company, looked at by you or by Stripe, and deleted afterwards. And sign in with the account of a company. |
| [Insights](https://github.com/bloxent/paymenter-insights) | What comes in, what is still open, what comes in every month, who may leave and why others did. And how fast tickets are answered and when customers write. |
| [Invoices](https://github.com/bloxent/paymenter-invoices) | Design your invoices on the sheet itself, or take one of four. Readable in Arabic too, several bills paid as one, notes, and lists for the bookkeeping. |
| [Letters](https://github.com/bloxent/paymenter-letters) | The letters of your shop built of parts in seven languages, news, reminders that go out by themselves, and notices by Telegram and SMS. |
| [Machines](https://github.com/bloxent/paymenter-machines) | Sell whole servers: on your own Proxmox, VirtFusion or Virtualizor, at Hetzner, OVHcloud, DigitalOcean or Linode. |
| [Move](https://github.com/bloxent/paymenter-move) | Move into Paymenter from WHMCS, Blesta, FOSSBilling or another Paymenter: with a trial before, and one press to take it back. |
| [Offers](https://github.com/bloxent/paymenter-offers) | Sales that apply by themselves, coupons by link, a door for each day, larger plans in the cart, groups and planned prices. |
| [Pages](https://github.com/bloxent/paymenter-pages) | Build pages, a blog, help and product pages from parts, be found by search engines, with short links, comments and a first tour. |
| [Partners](https://github.com/bloxent/paymenter-partners) | Shops under the name of your partners: their own address, logo and design, their own prices on top of yours, and a book of what they earn. |
| [Pay](https://github.com/bloxent/paymenter-pay) | Twenty-two payment providers in one extension, from Revolut and GoCardless to Razorpay, Mercado Pago and Midtrans. Every key is tried before the first customer sees it. |
| [Prices](https://github.com/bloxent/paymenter-prices) | What each way of paying costs, passed on or given back, and many prices changed at once with one press to undo it. |
| [Quotes](https://github.com/bloxent/paymenter-quotes) | Quotes that become an order with one yes, contracts with a term, servers paid by the hour, and services that go to another person. |
| [Regions](https://github.com/bloxent/paymenter-regions) | Money, language, tax and terms by country and state, prices that follow the exchange rate, and VAT numbers checked at the register of the EU. |
| [Reviews](https://github.com/bloxent/paymenter-reviews) | What people who paid say about your products, with your answers. Honest: a bad opinion is no reason to hide one. |
| [Roost](https://github.com/bloxent/roost) | One design for your shop and your panel. Choose it once, both wear it. |
| [Rules](https://github.com/bloxent/paymenter-rules) | When this happens, then do that: letters, tickets, credit, late charges, a new try of a payment and signed messages. With days of grace for each product. |
| [Seasons](https://github.com/bloxent/paymenter-seasons) | Dress your shop for Ramadan, both Eids, Christmas, New Year and 25 more celebrations, or for the season. The right days come by themselves, and everybody can switch it off. |
| [Services](https://github.com/bloxent/paymenter-services) | Pause a service, pay ahead, all bills on one day, friends, another owner, a clock, and why people leave. |
| [Status](https://github.com/bloxent/paymenter-status) | A page that says what works: looks by itself every minute at web pages, machines, names, certificates and programs, planned work, news for those it concerns, and a closed sign for your shop. |
| [Steps](https://github.com/bloxent/paymenter-steps) | Work you do by hand, step by step: customers follow it like a parcel, give what you need, and say yes to the result. |
| [Stock](https://github.com/bloxent/paymenter-stock) | A waiting list that keeps the next open place, products that share what a machine has, and rules for who may order how much. |
| [Tools](https://github.com/bloxent/paymenter-tools) | Fifteen Minecraft tools as pages of your shop: they bring visitors, and what somebody makes goes to their server with one press. |
| [Trials](https://github.com/bloxent/paymenter-trials) | Let people try a server before they pay, or give away small ones that are renewed by hand. |
| [Visits](https://github.com/bloxent/paymenter-visits) | Who comes to your shop, from where, and what they buy. Counts without cookies, and asks visitors before Google, Meta and others are loaded. |
| [Words](https://github.com/bloxent/paymenter-words) | Every word of your shop in your own way, in every language. Fills what Paymenter leaves in English, and brings Russian. |
| [Zrzur Bot](https://github.com/bloxent/paymenter-zrzur) | Your shop in your Zrzur server: roles for customers, news for the team, bills and tickets answered in the chat. |

## Extensions

Each has a repository with a picture of every feature, what it needs, and what it cannot do. They are built from the panel's own parts and colours, so they share one design and work with the look the panel comes with as well as with Roost.

### For every server

| | What it does |
|---|---|
| [Files](https://github.com/bloxent/files) | Folders beside the list, tabs, archives, tables, NBT and databases in the browser, large uploads that go on after a break, search and earlier versions. |
| [Trash](https://github.com/bloxent/trash) | Deleted files wait in a trash and can be brought back. |
| [Saves](https://github.com/bloxent/saves) | See, copy, switch, download, upload and wipe the saves and worlds of game servers, by hand or by plan, with a way back. |
| [Logs](https://github.com/bloxent/logs) | Find out why a server does not run: every log in one place, known problems in plain words, and links for helpers without private things. |
| [Console Tools](https://github.com/bloxent/commands) | A console you like to use: own buttons for commands, suggestions while you type, search, colours, and a small console on every page. |
| [Config](https://github.com/bloxent/config) | The settings files of a game server as clear forms, for Minecraft, Rust, ARK, Palworld and more. |
| [Automation](https://github.com/bloxent/automation) | When this happens, do that: rules for a server, put together by choosing. |
| [Planner](https://github.com/bloxent/planner) | A calendar of everything that runs by itself on your servers, schedules in plain words, and planned maintenance from the warning to the check. |
| [Templates](https://github.com/bloxent/templates) | Save a finished game server as a template, with its settings, plugins and start, and make new servers from it. Passwords and keys stay out. |
| [Backups](https://github.com/bloxent/backups-plus) | Encrypted backups that only save what changed, with single files to bring back, a plan and regular checks. |
| [Databases](https://github.com/bloxent/databases-plus) | MySQL, PostgreSQL, MongoDB and Redis for every server, and a desk for them: rows, documents and keys, SQL, import, export, copies by plan. |
| [Importer](https://github.com/bloxent/importer) | Move a server here from another host: from another panel, SFTP, FTP, an archive or git, with a check at the end. |
| [Alerts](https://github.com/bloxent/alerts) | Hear at once when something happens to your server: on Zrzur, by email or at an address of your own. |
| [Hooks](https://github.com/bloxent/hooks) | Signed messages to an address of your own for everything that happens on the panel, and an honest address that says whether everything is well. |
| [Apps](https://github.com/bloxent/apps) | For bots, websites and programs: code from Git, settings, packages, start file, and why it stopped. |

### Minecraft

| | What it does |
|---|---|
| [Versions](https://github.com/bloxent/versions) | Change the software and the version of a Minecraft server in a few clicks, and go back if it goes wrong. |
| [Worlds](https://github.com/bloxent/worlds) | See, switch, make, copy, download, upload and clean up the worlds of a Minecraft server, with a way back. |
| [Players](https://github.com/bloxent/players) | Minecraft player manager: who is on, kick, ban, teleport, inventory viewer, health and statistics. 19 more games. |
| [Market](https://github.com/bloxent/market) | Find, install, update and remove plugins, mods, modpacks, data packs and resource packs, let Bedrock players in, and look after the add-ons of a Bedrock server. |
| [Lag](https://github.com/bloxent/lag) | Why a Minecraft server is slow and what to do: the causes with their evidence, speed settings with a way back, and the last slow moments. |
| [Network](https://github.com/bloxent/network) | Connect your Minecraft servers behind one Velocity or BungeeCord proxy without editing a file by hand. If you remove it while it is switched on, nothing of it stays. |
| [Server List](https://github.com/bloxent/motd) | What people read in their Minecraft server list while your server is off, starts, is stopped for work, installs or is suspended. Joining can wake it. |

### Other games

| | What it does |
|---|---|
| [Tools for ARK](https://github.com/bloxent/arktools) | Map, mods, rates, players, wipes and clusters for ARK: Survival Evolved and Ascended servers. |
| [Tools for FiveM](https://github.com/bloxent/cfxtools) | Resources, permissions, people and builds of a FiveM or RedM server, without editing files by hand. |
| [Counter-Strike 2](https://github.com/bloxent/cs2) | Maps and modes, players, settings as a form, admins, Metamod and CounterStrikeSharp with their plugins, also after an update of the game. |
| [Don't Starve Together](https://github.com/bloxent/dontstarve) | World settings as a form, the surface and the caves, players and bans, Workshop mods, going back in time and planned restarts. |
| [Factorio](https://github.com/bloxent/factorio) | Settings as a form, new maps with a real preview, saves with a way back, players, mods, versions and planned restarts. |
| [Garry's Mod](https://github.com/bloxent/garrysmod) | Workshop addons and what players download, Lua errors by addon, settings, maps, players and bans, ULX admins and planned restarts. |
| [Hytale](https://github.com/bloxent/hytale) | Settings as forms, worlds with a way back, players and their rights, mods checked against the version of the game, and planned restarts. |
| [Tools for Rust](https://github.com/bloxent/rusttools) | The control desk of a Rust server: wipes, updates, people, plugins, figures and settings. |
| [Palworld](https://github.com/bloxent/palworld) | Every setting as a form, players and bans, worlds with a way back, a watch on memory, planned restarts, weekend events and updates. |
| [Tools for Satisfactory](https://github.com/bloxent/satisfactorytools) | Claim the server, see how it is, keep its saves safe and change its settings, through the game's own API. |
| [7 Days to Die](https://github.com/bloxent/sevendays) | Every setting as a form, players and bans, saved games with a way back, new worlds, mods, and restarts that stay clear of the blood moon. |
| [Terraria](https://github.com/bloxent/terraria) | Everything a Terraria server needs in one place: settings as forms, players and bans, worlds with a way back, mods and plugins, versions and events. |
| [Valheim](https://github.com/bloxent/valheim) | Settings and world modifiers as a form, the join code, players, worlds with a way back, mods from Thunderstore and planned restarts. |
| [Tools for Project Zomboid](https://github.com/bloxent/zomboidtools) | Workshop mods in step, sandbox rules as a form, people, world resets with a way back and restarts for Project Zomboid servers. |

### Sign-in and people

| | What it does |
|---|---|
| [Sign-in](https://github.com/bloxent/signin) | People sign in to the panel with an account they already have: your shop, Zrzur, Google, GitHub, Steam and others, or your own OpenID Connect provider. |
| [Sign-up](https://github.com/bloxent/signup) | People make their own account: openly, with an invite, from certain e-mail domains, or after an administrator has agreed. |
| [Staff](https://github.com/bloxent/staff) | Your helpers get exactly the rights they need, and not one more. Everything they do is written down. |
| [Support](https://github.com/bloxent/support) | People ask for help inside the panel, and your team answers there, without a second program. |
| [Mail](https://github.com/bloxent/mail) | The panel's letters in your own words and look, written like a letter. Letters to all or some people, sent in small steps, and a list of what went out and what failed. |
| [Teams](https://github.com/bloxent/teams) | Draw a line from a team to a group of servers, and everybody in it has the right rights. A key lets a guest in for a while, and ends by itself. |
| [News](https://github.com/bloxent/news) | Tell people about news, planned work and trouble where they look anyway, and show guests on a status page what answers: nodes, websites, ports and game servers. |
| [Pages](https://github.com/bloxent/pages) | Your own pages for the panel: imprint, privacy, terms, rules and help, linked where people look, with agreement when you ask for it. |
| [Zrzur Bot](https://github.com/bloxent/zrzurbot) | Look after your game servers from your Zrzur chat server: commands, buttons, live cards and messages when something goes wrong. |
| [Bot Studio](https://github.com/bloxent/botstudio) | Build and host bots for Zrzur: from the token to online in a few steps, ready modules with forms, and every error in plain words. |
| [Helper](https://github.com/bloxent/helper) | Ask why your server does not start and get an answer that fits it. Repairs are shown first and happen only when you press. |
| [AI access](https://github.com/bloxent/aiaccess) | Claude Code or another AI program works on your servers, with your rights, a level you choose and a list of every step. |

### For hosts

| | What it does |
|---|---|
| [Bridge](https://github.com/bloxent/bridge) | Your shop with Paymenter and your panel as one: people buy, their server is made, and they are in both with one sign-in. |
| [Plans](https://github.com/bloxent/plans) | Decide for each extension which games get it and how much of it. If you remove it, every extension works as it did before. |
| [Creator](https://github.com/bloxent/creator) | People make their own servers within the share you give them. Only what runs counts, if you like: five servers may be kept, and those that fit may run. |
| [Reseller](https://github.com/bloxent/reseller) | Customers of yours sell servers to customers of their own, inside a share you give them, under a name, a logo, colours and an address of their own. |
| [Fleet](https://github.com/bloxent/fleet) | Administrators work on many servers at once: move, resize, start, stop, suspend, with a plan first and a way back. |
| [Insights](https://github.com/bloxent/insights) | What servers and nodes used over hours, days and weeks, and what follows from it. |
| [Splitter](https://github.com/bloxent/splitter) | People make smaller servers out of one server and share its memory, processor and disk among them, never more than it was given. |
| [Subdomains](https://github.com/bloxent/subdomains) | Players join at survival.example.com instead of an address with a port. People choose the name, the DNS records look after themselves. |
| [Web Domains](https://github.com/bloxent/proxy) | A map, shop or website of a server gets its own https address. People point their domain to the node, the certificate comes by itself. |
| [Switch Game](https://github.com/bloxent/eggs) | Use the same server for another game, and come back to the one before. |
| [Startup](https://github.com/bloxent/startup) | The start command in blocks. Each one says what it does and what is wrong with it. Try a change, and what worked comes back by itself. |
| [Game Library](https://github.com/bloxent/library) | Well-known games, ready made: add one with a press instead of hunting for egg files. |
| [Scanner](https://github.com/bloxent/scanner) | Finds harmful files on game servers early, says how sure it is and what to do. |
| [Node](https://github.com/bloxent/node) | A small program beside Wings that searches, fetches and backs up files for other extensions. |

### Look and language

| | What it does |
|---|---|
| [Roost](https://github.com/bloxent/roost) | Every server is a world of its own. A game look for the whole panel, with every colour in your hands. |
| [Seasons](https://github.com/bloxent/seasons) | Dress your panel for Ramadan, both Eids, Christmas, New Year and 25 more celebrations, or for the season. The right days come by themselves, and everybody can switch it off. |
| [Languages](https://github.com/bloxent/languages) | The whole panel in seven languages, right to left for Arabic, and every text yours to change. |

## Build your own

    blx lab
    blx init my-extension
    cd my-extension
    blx dev --lab

`blx lab` starts a practice panel in Docker, `blx init` writes the first files, and `blx dev --lab` puts every save on that panel. `blx package` makes one file to share, and others install it with `blx` or in the panel itself.

- [Your first extension, step by step](https://github.com/bloxent/bloxent/blob/main/docs/first-extension.md): a table, an API, a server page and an admin page
- [Starter](https://github.com/bloxent/starter): a small complete extension in seven languages, to copy. It is MIT, what you build from it is yours
- `blx create my-extension` starts one written directly for the panel, and `blx create my-look --template theme` a theme: [for the panel](https://github.com/bloxent/bloxent/blob/main/docs/developers.md), [themes](https://github.com/bloxent/bloxent/blob/main/docs/themes.md)

## Who builds Bloxent

Bloxent is a volunteer project, like [Zrzur](https://zrzur.com), the open-source chat platform it comes from. It was started in December 2026 by the founder of Zrzur, who works on both alongside school and pays the costs personally. It belongs to [zrzur.com](https://zrzur.com). There is no company behind it, no salary and no full-time team.

What this means for you:

- An update, a fix or an answer can take a while. We read every report.
- We do not promise dates we cannot keep. A version comes out when it was tested.
- We say openly what was not tried yet. Every page has a part about its limits.

Thank you to everyone who tries it, reports a problem, corrects a translation or tells a friend. If you want to help with the running costs: [Zrzur on Ko-fi](https://ko-fi.com/zrzur).

## Take part

- **Something does not work?** Open an issue in the repository it belongs to. `blx doctor` tells you what to write.
- **Found a security problem?** Do not open an issue. Follow the [security policy](https://github.com/bloxent/.github/blob/main/SECURITY.md).
- **Want to change something?** Read the [guide](https://github.com/bloxent/.github/blob/main/CONTRIBUTING.md) first.
- **Want to talk?** Join the [Zrzur server](https://zrzur.cc/zrzur).

## Licence

Everything here belongs to [Zrzur](https://zrzur.com) and comes under its licence, [PolyForm Perimeter 1.0.0](https://github.com/bloxent/bloxent/blob/main/LICENSE). You may use Bloxent for free, also on a panel you earn money with, read all of the code and change it for yourself. You may not sell it, sell a changed version, or offer something in its place. The [starter](https://github.com/bloxent/starter) is MIT: what you build with it is yours.

Bloxent is an independent project. It is not made or supported by the Pterodactyl project.

## بالعربية

<div dir="rtl" align="right">

### ما هو Bloxent

**إضافات ومظهر جديد للوحة Pterodactyl v2. تُثبَّت بأمر واحد، ويُتراجع عنها بأمر آخر.** مشروع تطوعي من Zrzur.

هناك 64 إضافة للعوالم واللاعبين والمودات والنسخ الاحتياطي وغيرها، وتعمل كلها داخل اللوحة نفسها في المتصفح.

- **للعبتك:** إضافات ماينكرافت ومودات وإصدارات وعوالم، وصفحات خاصة بألعاب Rust وARK وFiveM وPalworld وValheim وTerraria وCounter-Strike 2 وغيرها
- **لكل خادم:** نسخ احتياطي، وسلة للملفات المحذوفة، وسجلات تقول لماذا لا يعمل الخادم، وتنبيهات، وقواعد بيانات، وإعادة تشغيل مجدولة
- **لصاحب اللوحة:** تذاكر دعم، وأدوار للفريق، ونطاقات فرعية، وصفحة حالة، وإحصاءات، وأوامر على خوادم كثيرة دفعة واحدة
- **Roost** هو المظهر الجديد: كل خادم فيه عالم قائم بذاته، وفي الاستوديو تضغط على أي جزء من اللوحة وتغيّره
- **<code>blx</code>** هي الأداة: سطر واحد يثبّت، والأمر <code>blx undo</code> يتراجع

كل إضافة بسبع لغات، والعربية فيها من اليمين إلى اليسار. لا إعلانات ولا تتبّع.

### متجرك مع Paymenter

<p align="center">
  <a href="https://bloxent.github.io/ar/paymenter/"><img src="https://github.com/bloxent/.github/raw/main/profile/banner-shop.png" alt="متجر Paymenter بمظهر اللوحة على الحاسوب والهاتف" width="100%"></a>
</p>

إن كنت تبيع عبر [Paymenter](https://paymenter.org) فهناك 42 إضافة له: تصميم Roost نفسه للمتجر واللوحة، وتسجيل دخول واحد، وخادم يُنشأ عند الدفع، وفواتير وتحويل بنكي ونطاقات وغيرها. تعدّل كل صفحة وأنت تراها، بلا تعديل ملفات. لم نجرّب مدفوعات حقيقية ولا حسابات حقيقية لدى مسجّلي النطاقات، ويذكر README كل إضافة ذلك.

### لماذا اسمه Bloxent

يجمع الاسم بين كلمتين إنجليزيتين: *blox* أي المكعبات، و*extent* أي المدى الذي يصل إليه الشيء. لوحتك هي الأساس، وكل إضافة مكعب تضعه عليها، وتمتد اللوحة بقدر ما تبني. والشعار يعرض ذلك: ثلاثة مكعبات في مكانها، والرابع يصل الآن. ويمكن أن يخرج المكعب أيضًا بالأمر <code>blx undo</code>، فتعود اللوحة كما كانت.

### طريقتان للتثبيت

كل إضافة هنا إضافة عادية في نظام الإضافات الخاص بلوحة Pterodactyl نفسها، فتستطيع تثبيتها بأداتنا أو دونها.

- **دون أداتنا:** نزّل ملف <code>.pteroext</code> من إصدارات الإضافة، ثم افتح في اللوحة Admin ثم Extensions ثم Install، واختر الملف، وضع علامة على Enable after install.
- **بأداة <code>blx</code> أو بصفحة Bloxent داخل اللوحة:** سطر واحد أو ضغطة واحدة، وتصلك التحديثات. تفحص <code>blx</code> اللوحة بعد التثبيت، فإن لم تستجب عاد كل شيء كما كان. أما الصفحة فتفحص هل تبدأ الإضافة، والتحديث الذي لا يبدأ يعود إلى الإصدار السابق.

تحتاج أربع إضافات، وهي Backups وServer List وScanner وWeb Domains، إلى إضافتنا Node أيضًا وإلى برنامجها الصغير على جهاز خوادم الألعاب. تجلب <code>blx</code> إضافة Node معها، أما يدويًا فثبّتها أولًا.

تستخدم الإضافات أجزاء اللوحة نفسها وألوانها، لذلك تتشابه في تصميمها وتعمل مع مظهر اللوحة الأصلي كما تعمل مع Roost.

سطر الأداة، وتجده أيضًا في قسم [Install](#install)، يجلب في المرة الأولى كل الإضافات ومظهر Roost، والأمر <code>blx undo</code> يتراجع عن ذلك كله.

### ابنِ إضافتك

الأمر <code>blx lab</code> يشغّل لوحة للتجربة في Docker، والأمر <code>blx init my-extension</code> يكتب الملفات الأولى، والأمر <code>blx dev --lab</code> يعرض على تلك اللوحة كل ما تحفظه. وفي [Starter](https://github.com/bloxent/starter) إضافة صغيرة كاملة تنسخها وتبدأ منها، و[الدليل خطوة بخطوة](https://github.com/bloxent/bloxent/blob/main/docs/first-extension.md) بالإنجليزية.

### من يبني Bloxent

Bloxent مشروع تطوعي مثل [زرزور](https://zrzur.com)، منصة المحادثة مفتوحة المصدر التي خرج منها. بدأه مؤسس زرزور في ديسمبر 2026، ويعمل على المشروعين إلى جانب دراسته، ويتحمّل التكاليف شخصيًا. لا تقف خلفه شركة ولا فريق متفرغ، ولا راتب فيه.

لذلك قد يتأخر أحيانًا تحديث أو إصلاح أو رد، لكننا نقرأ كل بلاغ. ولا نعد بمواعيد لا نستطيع الوفاء بها، ونكتب بوضوح ما لم نجرّبه بعد.

شكرًا لكل من يجرّب المشروع أو يبلّغ عن خطأ أو يصحّح ترجمة أو يخبر صديقًا.

</div>
