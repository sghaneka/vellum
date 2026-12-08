# Drupal Learning Log

My notes from setting up and learning Drupal 11 with a Udemy course.

- **Environment:** Windows 11 + WSL (Ubuntu) + DDEV
- **Project folder:** `~/drupal`
- **Site URL:** https://drupal.ddev.site

---

## Done so far

### 1. Open the project folder in VS Code

```bash
cd ~/drupal
code .
```

Opens VS Code connected to WSL, in the project folder.

### 2. Configure DDEV for Drupal 11

```bash
ddev config --project-type=drupal11 --docroot=web
```

- Creates `.ddev/config.yaml`, the project's DDEV settings.
- Creates the `web/` folder (the **docroot**, the folder the web server serves files from).
- Generates `web/sites/default/settings.php` and `settings.ddev.php`, which hold the database connection.
- Settings chosen: PHP 8.4, nginx, MariaDB 11.8.

### 3. Start the DDEV containers

```bash
ddev start
```

- Downloads the Docker images and starts three containers: **web** (nginx + PHP), **db** (MariaDB) and **router** (handles the `*.ddev.site` URLs and HTTPS).
- Site is now at https://drupal.ddev.site, but Drupal itself isn't installed yet.

### 4. Download Drupal with Composer

```bash
ddev composer create-project "drupal/recommended-project:^11"
```

Downloads Drupal core into `web/core` and its dependencies into `vendor/`, and creates `composer.json`.

> ⚠️ **Gotcha:** `create-project` only runs in a clean folder, holding nothing but `.ddev/` and the files `ddev config` made in `web/sites/default/`. My first try failed because a notes file (`STEPS.md`) was in `~/drupal`, so I moved my notes here. Once Drupal is installed, you can add other files to the project folder again.

### 5. Add Drush (Drupal's command-line tool)

```bash
ddev composer require drush/drush
```

### 6. Install the site

What I ran:

```bash
samgh@TitanEdge0:~/drupal$ ddev drush site:install standard --yes
 You are about to:
 * DROP all tables in your 'db' database.

 // Do you want to continue?: yes.

 [notice] Starting Drupal installation. This takes a while.
 [notice] Performed install task: install_select_language
 [notice] Performed install task: install_select_profile
 [notice] Performed install task: install_load_profile
 [notice] Performed install task: install_verify_requirements
 [notice] Performed install task: install_verify_database_ready
 [notice] Performed install task: install_base_system
 [notice] Performed install task: install_bootstrap_full
 [notice] Performed install task: install_profile_modules
 [notice] Performed install task: install_profile_themes
 [notice] Performed install task: install_install_profile
 [notice] Performed install task: install_configure_form
 [notice] Performed install task: install_finished
 [success] Installation complete. (Admin)
 [success] User name: admin  User password: CC5dAJp9uE
```

- `standard` is the **install profile**: it sets the site up with the usual starting pieces (Article and Basic page content types, tags, comments, and so on). The other built-in profile, `minimal`, gives an almost empty site.
- The installer creates every database table, and the first user it creates (user 1, `admin`) is the superuser.
- I didn't pass `--account-pass`, so Drush made up a random password. To set my own: `ddev drush user:password admin "newpass"`.

### 7. Log in

What I ran:

```bash
samgh@TitanEdge0:~/drupal$ ddev drush uli
https://drupal.ddev.site/user/reset/1/1796495414/e78qwPTAsz_4MixaWkUsLdYizFhXmitDXldiR1JgGzE/login
```

- `uli` stands for "user login". It prints a **one-time login link**, so I don't need the password. The link stops working once it's used or expires, so run `ddev drush uli` again each time.
- Another option: `ddev launch` opens the site, then log in at `/user/login` with the username and password.

✅ **Site is up and I'm logged in as admin.**
Checked with `ddev drush status`: Drupal 11.4.14 · PHP 8.4.28 · database connected · front-end theme **Olivero** · admin theme **Claro**.

---

## Handy commands

| Command                               | What it does                                         |
| ------------------------------------- | ---------------------------------------------------- |
| `ddev start` / `ddev stop`            | Start or stop the project's containers               |
| `ddev describe`                       | Show the project's URLs, database details and status |
| `ddev launch`                         | Open the site in the browser                         |
| `ddev drush uli`                      | Get a one-time admin login link                      |
| `ddev drush cr`                       | Clear Drupal's cache (fixes a lot of problems)       |
| `ddev composer require drupal/<name>` | Download a contributed module                        |
| `ddev drush en <name>`                | Turn on (enable) a module                            |
| `ddev ssh`                            | Open a shell inside the web container                |
| `ddev poweroff`                       | Stop every DDEV project                              |

---

## Notes and questions

<!-- Add things from the course here as you go -->
