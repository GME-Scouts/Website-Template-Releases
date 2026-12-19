# Setting up a Scouts website on 20i (or any good host)

This guide gets you from nothing to a secure, on-brand Scouts website in about 30 minutes. Most of it is done
for you by the GME Scouts theme and setup plugin. The parts below in **Host settings** can only be switched on in
your hosting account, so please don't skip them.

You will need: a domain name, a WordPress hosting package (for example 20i), your personalised logo from the
Scouts brand centre, and a shared role email address (for example your Group Lead Volunteer inbox).

## 1. Create the hosting package

1. In My20i, add a hosting package for your domain. A **WordPress** (managed WordPress) package is best.
2. Choose **PHP 8.2 or newer** in the package's PHP version settings.
3. Turn on the free **SSL certificate** and **Force HTTPS**. Wait until `https://yourdomain` loads with a padlock.

**County tip:** if your County runs a 20i account, it can keep one fully set-up site as a template and use
**Clone From Existing Package** to make each new Group site in minutes. Change the admin accounts, name and
settings on every clone.

## 2. Install WordPress

1. Use the one-click WordPress installer.
2. **Username:** never `admin`, `administrator` or your group name. Use something only you know.
3. **Password:** a long, unique password from a password manager.
4. **Email:** a role address that will still work when volunteers change.
5. Make sure the site address starts with `https://`.

## 3. Install the theme and plugin

Download both zips from the [latest release](https://github.com/GME-Scouts/Website-Template-Releases/releases/latest). Don't unzip them.

1. **Appearance > Themes > Add New Theme > Upload Theme:** upload `gme-scouts-x.y.z.zip`, then **Activate**.
2. **Plugins > Add New Plugin > Upload Plugin:** upload `gme-scouts-setup-x.y.z.zip`, then **Activate**.
3. Delete the themes and plugins you don't use (keep one default theme, such as Twenty Twenty-Five, as a fallback).

## 4. Run the setup

After activating the plugin you land on **Scouts site** settings.

1. Enter your name (as on your logo), area, nation, sections and charity number.
   - **Contact and meeting place:** a shared role email, an email for concerns and complaints, where you meet and
     when each section meets.
   - **Joining:** your Online Scout Manager waiting list link (every "Join the waiting list" button uses it) and
     your membership fee.
2. Upload the **white** version of your logo.
3. Add your social media links.
4. Press **Save and build my site**.

This creates your Home, Join us, Volunteer, What's on, Contact, News and section pages, the main menu, and draft
policy pages. It also sets UK time and dates, tidy web addresses, and turns comments off.

Then press **Install OSM Connect** (on the same page) to show your programme from Online Scout Manager, and
follow its guide to connect your OSM account.

## 5. Policies

Your policy pages (privacy, cookies, photos and media, safeguarding, accessibility, and concerns and complaints)
are drafts. Fill in the [square brackets], ask your Trustee Board to review and adopt them, then publish them.
The footer links to them.

## 6. Host settings (do not skip)

| Setting | Where in 20i | Why |
| --- | --- | --- |
| Web application firewall and malware scanning | Security / WordPress Manager | Blocks attacks before they reach WordPress. |
| Automatic daily backups (Timeline Backups) | Backups | So you can roll back after a mistake or hack. Check you can restore one. |
| Two-factor login for My20i | My20i account security | Your hosting account controls everything. |
| Two-factor login for WordPress | Install a 2FA plugin such as "Two Factor" from WordPress.org | Stops stolen passwords working. |
| Auto core updates | WordPress Manager | Keeps WordPress patched (the setup plugin also turns on plugin and theme auto-updates). |
| Staging | WordPress Staging | Try big changes on a copy first. |

## 7. What the setup plugin already does for you

- Turns off XML-RPC, a common target for password guessing.
- Hides usernames from visitors (author pages, the users API and the users sitemap).
- Locks out an address for 15 minutes after 5 failed logins, and doesn't say whether the username or password was wrong.
- Turns off the theme and plugin file editor in the dashboard.
- Sends security headers, and removes the WordPress version number from pages.
- Turns on automatic updates for plugins and themes.
- Turns off application passwords (API logins), which volunteers rarely need.
- Strips hidden location data from uploaded photos.
- Asks for photo consent on every image and checks it before you publish.
- Adds Scouts checks to **Tools > Site Health**.

Developers can turn any of these off with a filter, for example
`add_filter( 'gme_scouts_hardening_xmlrpc', '__return_false' );`.

## 8. Optional extras in wp-config.php

Ask your host or a volunteer who is comfortable editing files:

```php
define( 'WP_DEBUG', false );          // Never show errors on a live site.
define( 'FORCE_SSL_ADMIN', true );    // Always use HTTPS for the dashboard.
define( 'WP_AUTO_UPDATE_CORE', 'minor' );
```

## 9. People and accounts

- Keep **two or three administrators** (so there is always a backup). Give other volunteers the **Editor** or **Author** role.
- Remove accounts as soon as volunteers leave.
- Never share logins.

## 10. Before you go live

- [ ] Padlock shows on every page (HTTPS).
- [ ] Logo, name and charity number are correct.
- [ ] "Meets on Tuesdays (change this)" text is replaced on every section card.
- [ ] Your OSM waiting list link is set in Scouts site settings (test the "Join the waiting list" button).
- [ ] Your concerns and complaints email shows in the yellow safeguarding notice.
- [ ] The notice bar is switched off, unless you mean it to be on.
- [ ] Policy pages reviewed and published.
- [ ] Every image has photo consent set (Media > Library, list view).
- [ ] Site Health shows no critical issues.
- [ ] Backups and firewall are on in your hosting account.

## 11. Updating

When a new version comes out, download both zips from the
[latest release](https://github.com/GME-Scouts/Website-Template-Releases/releases/latest) and upload them the
same way as in step 3. WordPress asks whether to replace the current version: choose **Replace current with
uploaded**. Your pages, settings and photos are kept. What changed is in CHANGELOG.md.
