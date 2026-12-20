<p align="center">
  <img src="https://raw.githubusercontent.com/TonkaGo/TonkaGoCore/main/docs/git_header.jpg" alt="TonkaGo, flexible Go CMS" width="480">
</p>

**TonkaGo** is a self-hosted content management system written in Go. Editors change pages directly in the
preview. Developers build templates, data models and their own logic into a single binary.

[Get started](#get-started) · [Repositories](#repositories) ·
[Documentation](https://github.com/TonkaGo/TonkaGoCore/blob/main/docs/README.md) · [Contribute](#contribute)

![Editing a page in the studio (German interface)](https://raw.githubusercontent.com/TonkaGo/TonkaGoStudio/main/docs/images/dokument-editor.png)

## What it does

- **Documents:** edit pages in the preview, build them from bricks, schedule and version them.
- **Data objects:** define your own classes with fields and relations, then list and filter them in templates.
- **Assets:** manage images, videos and files, with an image editor and thumbnails for every screen size.
- **Several sites and languages** in one installation, each with its own domains and templates.
- **Forms and e-mail** with validation, bot protection and a mail log.
- **Security:** rights per path, passkeys, a second factor and OpenID Connect.
- **Extensions in Go:** controllers, events, cron jobs and bundles.

The studio is available in English, German, French, Italian and Spanish.

## Get started

You need Docker with Compose v2, Git and OpenSSL.

```bash
git clone https://github.com/TonkaGo/skeleton.git
cd skeleton
bash scripts/quickstart.sh
```

The script sets up the database, the app and the first administrator, and prints the password once. The studio
then runs at <http://localhost:8080/admin>. Continue with
[Getting started](https://github.com/TonkaGo/TonkaGoCore/blob/main/docs/getting-started.md) to build your first
pages.

## Repositories

| Repository | Content |
|---|---|
| [TonkaGoCore](https://github.com/TonkaGo/TonkaGoCore) | The CMS: server, admin API, rendering, database and the main documentation |
| [TonkaGoStudio](https://github.com/TonkaGo/TonkaGoStudio) | The editing interface (React, TypeScript) |
| [skeleton](https://github.com/TonkaGo/skeleton) | Template for a new project. **Start here** to build a website |
| [TonkaGoBricks](https://github.com/TonkaGo/TonkaGoBricks) | Ready-made content blocks: text, images, gallery, slider, video, grid and more |
| [TonkaGoDev](https://github.com/TonkaGo/TonkaGoDev) | All of the above as submodules, for work on TonkaGo itself |

Bundles are optional extensions that you compile into your project:

| Bundle | Purpose |
|---|---|
| [TonkaGoAI](https://github.com/TonkaGo/TonkaGoAI) | AI assistant for pages, translation, image editing and automations, with cloud or local models |
| [TonkaGoNewsletter](https://github.com/TonkaGo/TonkaGoNewsletter) | Newsletter with double opt-in, recipient selection and scheduled sending |
| [TonkaGoSEO](https://github.com/TonkaGo/TonkaGoSEO) | SEO checks and web analytics per site |

## Contribute

Report bugs and ideas as an issue in the repository they belong to. Before a pull request, read the
[contribution guide](https://github.com/TonkaGo/TonkaGoCore/blob/main/CONTRIBUTING.md) and the
[architecture](https://github.com/TonkaGo/TonkaGoCore/blob/main/ARCHITECTURE.md).

## License

| Repositories | License |
|---|---|
| TonkaGoCore, skeleton, TonkaGoBricks | Apache License 2.0 |
| TonkaGoStudio and the bundles | PolyForm Shield 1.0.0: commercial use is allowed, competing products are not |

The `LICENSE` file of each repository applies. The name TonkaGo and the logos are trademarks, see
[TRADEMARK.md](https://github.com/TonkaGo/TonkaGoCore/blob/main/TRADEMARK.md).
