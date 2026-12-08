# What does "installing Drupal" mean?

A review of what's actually installed in `~/drupal`, checked on 2026-12-06.

---

## The big picture: three layers

"Installing Drupal" was really three separate jobs, done in order:

```
┌─────────────────────────────────────────────────────────────┐
│ 3. THE SITE        ddev drush site:install                  │
│    Database tables, enabled modules, admin user, settings   │
│    → a working website                                      │
├─────────────────────────────────────────────────────────────┤
│ 2. THE CODE        ddev composer create-project ...         │
│    Drupal's PHP files + libraries, downloaded into ~/drupal │
│    → files on disk, but no website yet                      │
├─────────────────────────────────────────────────────────────┤
│ 1. THE SERVER      ddev config + ddev start                 │
│    Docker containers: nginx + PHP, and MariaDB              │
│    → something that can run PHP and store data              │
└─────────────────────────────────────────────────────────────┘
```

**Key idea:** downloading the code (layer 2) is *not* the same as installing the site (layer 3). After layer 2 you had about 200 MB of PHP files and an empty database. Layer 3 is what turned them into a website.

---

## Layer 1 — The server (DDEV)

| Container | What it is | Why Drupal needs it |
|---|---|---|
| `ddev-drupal-web` | nginx web server + PHP 8.4 | Runs Drupal's PHP code and serves pages |
| `ddev-drupal-db` | MariaDB 11.8 database | Stores content, users and settings |
| `ddev-router` | Traefik | Points `https://drupal.ddev.site` at the right container |

The containers run on the Docker engine inside Ubuntu, not on Docker Desktop.
Your project folder `~/drupal` is shared into the web container at `/var/www/html`, so editing a file in VS Code changes it on the live site straight away.

---

## Layer 2 — The code (Composer)

**Composer** is PHP's package manager, the same idea as `npm` for JavaScript. `create-project` downloaded a starter template called `drupal/recommended-project`, then installed everything that template asks for.

### What's in `~/drupal` now

```
~/drupal/
├── .ddev/              DDEV config (layer 1)
├── composer.json       ★ The list of packages this project wants
├── composer.lock       ★ The exact versions installed (94 packages)
├── vendor/             PHP libraries Drupal is built on (44 MB) — Symfony, Twig, Guzzle, Drush...
├── recipes/            Drupal "recipes" (bundles of setup) — empty for now
└── web/                ★ DOCROOT — the only folder the web server serves
    ├── index.php       Every page request starts here
    ├── core/           Drupal itself (161 MB, 75 core modules) — never edit this
    ├── modules/        Empty — modules you add go in contrib/ and custom/
    ├── themes/         Empty — themes you add go here
    ├── profiles/       Empty — install profiles you add go here
    └── sites/default/
        ├── settings.php        Main site settings
        ├── settings.ddev.php   Database login + DDEV settings (made by DDEV)
        └── files/              Uploaded files, CSS/JS caches, image styles
```

### What `composer.json` asks for

| Package | What it is |
|---|---|
| `drupal/core-recommended` | **Drupal core** itself, pinned to versions known to work together (installed: 11.4.14) |
| `drush/drush` | **Drush**, Drupal's command-line tool (13.8.1) — you added this in step 5 |
| `drupal/core-composer-scaffold` | Copies files like `index.php` and `robots.txt` into `web/` |
| `composer/installers` | Decides *where* each package goes (core → `web/core`, modules → `web/modules/contrib`, ...) |
| `drupal/core-project-message` | Prints the welcome message after install |
| `drupal/core-recipe-unpack` | Unpacks Drupal recipes into the project |

Those 6 packages pull in their own dependencies, for **94 packages** in total.

### Why the `web/` folder?

Only `web/` is reachable from the browser. `vendor/`, `composer.json` and the rest sit *above* the docroot, so nobody can download them from the internet. That's what "relocated document root" means in the template's description.

### Your code vs. downloaded code

| Folder | Who owns it | Edit it? |
|---|---|---|
| `web/core/`, `vendor/` | Composer | ❌ Never. Updates overwrite it. |
| `web/modules/contrib/`, `web/themes/contrib/` | Composer (modules you download) | ❌ Never. |
| `web/modules/custom/`, `web/themes/custom/` | **You** | ✅ Your own modules and themes go here. |

---

## Layer 3 — The site (`drush site:install standard`)

Doing this in the browser (the install wizard) does the same thing. The installer:

1. **Created 61 database tables** in the `db` database. Some examples:
   - `node`, `node_field_data` → content
   - `users`, `users_field_data` → user accounts
   - `config` → site settings (146 config items so far)
   - `cache_*` → caches (safe to empty; `ddev drush cr` rebuilds them)
   - `watchdog` → the log (*Reports → Recent log messages*)
2. **Enabled 38 of the 75 core modules**, the ones the `standard` profile picks:
   - **Content:** `node`, `field`, `text`, `taxonomy`, `file`, `image`, `link`, `options`, `datetime`, `path`
   - **Admin UI:** `field_ui`, `views`, `views_ui`, `menu_ui`, `block`, `contextual`, `navigation`, `help`
   - **Editing:** `ckeditor5`, `editor`, `filter`, `layout_builder`
   - **Speed:** `page_cache`, `dynamic_page_cache`, `big_pipe`
   - **Maintenance:** `dblog` (log), `update` (update checker), `automated_cron`, `config`
3. **Installed 2 themes:**
   - **Olivero**, the public-facing theme
   - **Claro**, the admin theme (what you see under `/admin`)
4. **Created starting configuration:**
   - Roles: Anonymous, Authenticated, Content editor, Administrator
   - Vocabulary: **Tags**
   - Block type: **Basic block**
   - View modes (Full, Teaser, RSS), text formats, and a front page view
5. **Created user 1, `admin`.** User 1 is the superuser and can always do everything, whatever its permissions say.
6. **Used the settings files.** The database login comes from `settings.ddev.php`, which `settings.php` loads at the bottom when it runs under DDEV.

> **Different from older courses:** many videos show the standard install creating **Article** and **Basic page** content types. Your Drupal 11.4 install created none (the log shows no content types created or deleted until you made your own), so don't worry if the course's screens show content types you don't have.

### What you've built since installing

From the site log:
- Created a content type, **Research Article** (`research_article`), with fields `field_body`, `field_company` and `field_rating`
- Added 2 Research Article nodes ("This is a title")

---

## Where things live (very important in Drupal)

| Thing | Stored in | Example |
|---|---|---|
| **Code** | Files in `~/drupal` | Drupal core, modules, themes |
| **Configuration** | Database (`config` table) | Content types, fields, views, site name, enabled modules |
| **Content** | Database | Nodes, users, taxonomy terms, menu links |
| **Uploaded files** | `web/sites/default/files/` | Images attached to content |

So creating a content type in the admin UI changes **no files at all**, only the database. Later you'll learn **configuration export** (`ddev drush config:export`), which writes config to YAML files in `web/sites/default/files/sync`. That's how you move site setup between environments and keep it in git.

To back up or move the whole site you need all three: the code, a database dump (`ddev export-db`) and the `files/` folder.

---

## Check it yourself

```bash
ddev drush status                                      # versions, DB connection, themes
ddev drush pm:list --status=enabled --type=module      # enabled modules
ddev composer show --direct                            # packages from composer.json
ddev drush sqlq "SHOW TABLES"                          # database tables
ddev drush config:get system.site                      # a config item (site name, front page...)
```

---

## One-sentence summary

> DDEV gave us a **server**, Composer downloaded the **code** into `~/drupal`, and `drush site:install` created the **database and configuration** that make it a working Drupal site.
