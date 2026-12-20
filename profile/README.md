# WpGit - WordPress Repository Mirror

**WpGit helps Persian-speaking WordPress users reach the official WordPress repository through an alternative access route.** When a visitor requests WordPress core, a plugin, or a theme, WpGit sends the request to the WordPress repository through its API, retrieves the requested file, and delivers it to the user over Iran's domestic network. The service is designed for people who need a practical way to access WordPress resources when a direct connection to international services is slow, unreliable, or unavailable.

This repository is the public profile introduction for WpGit. It explains what the service does, how the request flow works, where to find each resource, and what users should know before downloading or updating a WordPress site. For the complete Persian version, see [README_fa.md](README_fa.md).

> **Quick links:** [WordPress core and releases](https://wpgit.ir/wordpress/) · [WordPress plugins](https://wpgit.ir/plugins/) · [WordPress themes](https://wpgit.ir/themes/) · [About WpGit](https://wpgit.ir/about-me/) · [Guides and articles](https://wpgit.ir/blogs/)
<br><br><br>
<div align="center">
  <img src="WpGit-Logo.webp" width="420" alt="Mobile preview of the WpGit Persian profile README">
</div>
<br><br><br>

## WpGit at a glance

<div align="center">

| Fact | Answer |
| :---: | :---: |
| Name | WpGit - WordPress Repository Mirror |
| Website | [wpgit.ir](https://wpgit.ir/) |
| Category | WordPress repository access gateway and mirror |
| Intended audience | Persian-speaking WordPress users, especially users in Iran |
| Resources | WordPress core, plugins, and themes |
| Upstream source | The official WordPress repository at [WordPress.org](https://wordpress.org/) |
| Request flow | API request to the upstream repository, file retrieval, then delivery through Iran's domestic network |
| Integrity note | SHA-256 calculation can be used to check file integrity |

</div>

**Short answer:** WpGit is a gateway for accessing WordPress core, plugins, and themes from the official WordPress repository through an alternative route over Iran's domestic network. It is not the official WordPress project or a replacement for WordPress.org.

## What is WpGit?

WordPress relies on a broad ecosystem of software: the core platform, themes that shape a site's appearance, and plugins that add features. WordPress.org hosts the official project and its directories. For users in Iran, reaching an international repository can sometimes be difficult because of network conditions or access restrictions. A failed connection can interrupt an installation, delay an update, or make it harder to find a plugin or theme that a site needs.

WpGit is a **WordPress repository mirror and access gateway** intended to address that access challenge for Persian-speaking users. It provides a local-facing route to request resources from the official WordPress repository. It is not a separate WordPress project, an independent plugin marketplace, or a replacement authority for WordPress.org. The aim is to make the path between a user and the upstream repository more accessible while keeping the official repository as the source of requested files.

The service brings together resource pages, search and download flows, release information, and practical WordPress guidance. A user who wants to download WordPress in Persian can start with the core page; a site administrator looking for a plugin can search the plugin directory; and someone choosing a design can browse the theme directory. These focused entry points make it easier to find the right resource without having to understand the technical details of the gateway first.

## How a request is handled

The basic flow is straightforward:

1. The user opens the relevant WpGit page and selects a WordPress core package, plugin, or theme.
2. WpGit sends a request through its API to the corresponding official WordPress repository.
3. The requested file is retrieved from the repository.
4. WpGit delivers the retrieved file to the requesting user through the domestic network.

This request-based process is important to how WpGit describes its role. The service is a route to repository resources, rather than a manually maintained catalogue of repackaged software. As the developer of WpGit describes the implementation, files are requested from the official repository when users need them; the service does not manually upload modified copies as its distribution model. The goal is to reduce access friction, not to fork WordPress or change the software users request.

Network routes and availability can change. WpGit is designed to provide an alternative route over the domestic network, but users should check the relevant page and current network conditions when planning a time-sensitive installation or update. For critical websites, follow normal operational practice: maintain backups, test updates where appropriate, and review compatibility before changing production software.

## Find the resource you need

<div align="center">

| Your task | WpGit resource | What to expect |
| :---: | :---: | :---: |
| Download WordPress core | [WordPress downloads and releases](https://wpgit.ir/wordpress/) | Core packages, language options, and release information shown on the page |
| Find a plugin | [WordPress plugin directory mirror](https://wpgit.ir/plugins/) | Search and browse plugins available from the repository |
| Choose a theme | [WordPress theme directory mirror](https://wpgit.ir/themes/) | Browse themes available from the repository |
| Learn about the service | [About WpGit](https://wpgit.ir/about-me/) | The service's purpose and description of its access flow |
| Learn WordPress tasks | [Guides and articles](https://wpgit.ir/blogs/) | Tutorials and practical information for WordPress users |

</div>

### Access routes at a glance

<div align="center">

| Aspect | WordPress.org | WpGit |
| :---: | :---: | :---: |
| Role | Official WordPress project and repository | Access gateway that requests resources from the official repository |
| Request route | Direct access to WordPress.org | Request through WpGit's API and delivery over the domestic network |
| Useful when | Direct access to the repository works for you | You need an alternative route to WordPress resources |
| Start here | [wordpress.org](https://wordpress.org/) | [wpgit.ir](https://wpgit.ir/) |

</div>

This is a comparison of access routes, not a claim that WpGit replaces WordPress.org. Plugin and theme details, release status, compatibility information, and other authoritative project information should be checked against the relevant upstream project information where applicable.

## WordPress core: Persian and English downloads

The [WordPress core page](https://wpgit.ir/wordpress/) is the starting point for users who want to download WordPress, including people searching for **download WordPress in Persian** or the **latest WordPress release**. The page presents the available core packages and release information. If you need a Persian-language installation, choose the relevant Persian package shown there; if your project requires the original English package, use the English option when it is available.

A WordPress download is only one part of a safe deployment. Before replacing or updating an existing installation, read the release details, check the requirements for your hosting environment, and make a backup of the database and files. For a new website, confirm that the hosting account supports the software versions required by the WordPress release you plan to install. A careful installation process reduces the chance that a download becomes a preventable site outage.

If you are updating an existing site, do not assume that the newest version is automatically compatible with every theme, plugin, or custom integration in your environment. Review the changes, verify that essential extensions support the intended release, and test a backup or staging copy when your workflow allows. WpGit provides a way to reach the package; site owners remain responsible for evaluating their own configuration and update plan.

## WordPress plugins

Plugins extend WordPress with capabilities such as forms, search optimization, caching, security, e-commerce, and content workflows. The [WpGit plugin page](https://wpgit.ir/plugins/) provides a route to search and browse the WordPress plugin directory. It is useful when direct access to the plugin repository is inconvenient and you need to locate a plugin by its name or purpose.

Before installing a plugin, evaluate it for your site's needs rather than selecting it only because it is popular. Read the plugin description, review its recent updates and compatibility information, and consider its permissions and effect on performance. Avoid installing overlapping plugins that perform the same task unless you have a clear reason. On an established site, take a backup and test a new plugin before enabling it for visitors.

A download route does not replace the plugin author's documentation or support channel. For configuration instructions, licensing questions, feature details, and security advisories, consult the plugin's own project information. The directory helps users discover and obtain repository software; responsible selection and maintenance remain part of operating a WordPress site.

## WordPress themes

Themes control presentation and, depending on the project, may provide templates, block patterns, and customization options. Use the [WpGit theme page](https://wpgit.ir/themes/) to browse themes from the WordPress theme directory through the WpGit access route. This can help users who want to explore design options but encounter difficulty reaching the repository directly.

When comparing themes, consider more than screenshots. Check whether the theme suits your content structure, supports the WordPress features you use, receives maintenance, and works with your preferred editor and plugins. A lightweight theme with a clear purpose is often easier to maintain than a visually complex theme whose features you do not need. Also review the theme's documentation and licensing information before using it on a commercial or public-facing website.

Changing a theme can affect menus, widgets, templates, and page layouts. Before switching the active theme on a live site, save a backup and review the result in a staging environment if possible. A theme download gives you the files; it does not automatically migrate a site's design decisions or guarantee compatibility with every existing component.

## Integrity and responsible use

Software integrity matters because WordPress core, plugins, and themes run code on a website. WpGit's stated process is to request files from the official repository through the API and deliver them to users without manually modifying their contents. **SHA-256 calculation can be used to check file integrity.** A SHA-256 digest is a fingerprint calculated from file contents; if the contents change, the resulting digest will generally change as well. This statement describes the use of the calculation for integrity checking and does not, by itself, claim a particular comparison procedure or independent audit.

Users should still follow good security practices. Obtain software through a source you trust, keep WordPress and its extensions maintained, remove themes and plugins that are no longer used, and maintain current backups. Check that you are using the correct project and package before installation. If a file behaves unexpectedly, do not install it on a production site until you have investigated the issue.

WpGit is a delivery route, not a substitute for evaluating software. Repository availability does not mean that every plugin is suitable for every site, that every configuration is secure, or that updates can be applied without testing. Site owners and administrators should make decisions based on their own requirements and risk tolerance.

## Why WpGit exists

WpGit was created in response to the practical difficulty that Iranian WordPress users can face when accessing international services. A developer installing a site, an agency maintaining client websites, or an administrator responding to an update may need core files, a plugin, or a theme at a particular moment. When the direct route is unreliable, even routine maintenance can take longer than it should.

The project's focus is therefore access: offer a clear gateway to the official WordPress repository and make the main resources easy to find. The website combines download pages with articles about installation, updates, file integrity, and other WordPress tasks. It also includes online tools for selected web workflows. These supporting resources complement the central purpose; the core identity remains WpGit as a WordPress repository access gateway for Persian-speaking users.

The site is intended for WordPress users at different levels of experience. Beginners can follow guides and find a route to install WordPress. Developers and site maintainers can use the resource pages when they need a package or want to browse the repository. Agencies can share direct links with colleagues or clients who need to reach core, plugins, or themes. The common need is a dependable, understandable path to WordPress resources from within the local network.

## Frequently asked questions

### Is WpGit the official WordPress repository?

No. WordPress.org is the official WordPress project website and repository. WpGit is an access gateway that requests resources from the official repository through its API and delivers the retrieved files through Iran's domestic network.

### Does WpGit provide WordPress core, plugins, and themes?

WpGit provides pages for WordPress core, plugins, and themes. The request flow described by the service obtains files from the corresponding official repository and delivers them to the user. Visit the [core page](https://wpgit.ir/wordpress/), [plugin page](https://wpgit.ir/plugins/), or [theme page](https://wpgit.ir/themes/) to find the resource you need.

### Where can I download WordPress in Persian?

Go to [WordPress downloads on WpGit](https://wpgit.ir/wordpress/) and select the Persian package available there. The same page also provides information about other available core packages and releases.

### How do I find the latest WordPress release?

Check the release information displayed on the [WordPress core page](https://wpgit.ir/wordpress/). Version information can change as new releases are published, so use the current page rather than relying on an old link or a version number copied into an unrelated article.

### Can I use WpGit to access the repository over Iran's domestic network?

WpGit is designed to provide an alternative route to WordPress resources through Iran's domestic network. Actual availability can depend on network and service conditions, so open the relevant page to check access when you need it.

### Does WpGit modify downloaded files?

The service describes its process as requesting files from the official repository through an API and delivering them without manual content changes. For operational details, read the [WpGit service description](https://wpgit.ir/about-me/).

### What does SHA-256 checking mean?

SHA-256 calculation can be used to check file integrity. It produces a digest based on a file's contents, which can help identify whether those contents have changed. This README does not make a claim about a specific reference-digest comparison process.

### Is every plugin or theme suitable for my website?

No. A plugin or theme should be assessed for your WordPress version, hosting environment, requirements, maintenance status, and compatibility with the rest of your site. Read the project's information, test where possible, and keep a backup before making changes.

### What should I do before updating WordPress?

Review the release information, confirm that your hosting environment and essential extensions are compatible, and back up your site. For important websites, test the update on a staging copy before applying it to production.

### Where can I get help using WordPress?

Start with the [WpGit guides and articles](https://wpgit.ir/blogs/) for practical topics. For a specific plugin or theme, consult its project documentation and support resources as well.

## Sources and current information

This profile is maintained as an introduction to the WpGit service. For WpGit's own description of its purpose and request flow, see the [About WpGit page](https://wpgit.ir/about-me/). For current package and release details, use the live [WordPress core page](https://wpgit.ir/wordpress/); for current plugin and theme listings, use the [plugin directory](https://wpgit.ir/plugins/) and [theme directory](https://wpgit.ir/themes/). These live pages are the appropriate places to check availability and details that may change over time.

For information about the upstream project and its directories, consult [WordPress.org](https://wordpress.org/), the [official plugin directory](https://wordpress.org/plugins/), and the [official theme directory](https://wordpress.org/themes/). WpGit is an independent access gateway and is not presented as the official WordPress project. Statements about WpGit's implementation in this README describe the service as presented by WpGit; they are not an independent technical audit.

## Persian-language resources and search terms

WpGit's Persian pages are designed for people searching for **دانلود وردپرس** (download WordPress), **دانلود وردپرس فارسی** (download WordPress in Persian), and **دانلود آخرین نسخه وردپرس** (download the latest WordPress release). The service is also described as a **میرور مخزن وردپرس** or **میرور وردپرس**—a WordPress repository mirror—and a **درگاه اتصال به مخزن وردپرس** for access to the upstream repository.

For plugin discovery, visit the [plugin page](https://wpgit.ir/plugins/) for **دانلود افزونه‌های وردپرسی** and the **مخزن افزونه‌های وردپرس**. For themes, use the [theme page](https://wpgit.ir/themes/) to browse **دانلود قالب‌های وردپرسی** and the **مخزن قالب‌های وردپرس**. The core page at [wpgit.ir/wordpress](https://wpgit.ir/wordpress/) is the entry point for **وردپرس فارسی**, the **مخزن وردپرس فارسی**, and information about **دسترسی به مخزن وردپرس در اینترنت ملی**. These phrases describe the subjects users can find on the linked pages; they are included to help Persian-speaking readers navigate, not as a substitute for useful explanations.

## Follow WpGit on social media

Follow WpGit for platform updates, WordPress release news, new guides, and announcements:

- [Follow WpGit on Instagram](https://www.instagram.com/wpgit.ir)
- [Join the WpGit Telegram channel](https://t.me/WpGit)

## Visit WpGit

- [WpGit — WordPress repository access gateway](https://wpgit.ir/)
- [Download WordPress core and browse releases](https://wpgit.ir/wordpress/)
- [Search the WordPress plugin directory](https://wpgit.ir/plugins/)
- [Browse the WordPress theme directory](https://wpgit.ir/themes/)
- [Learn about WpGit](https://wpgit.ir/about-me/)
- [Read WordPress guides and articles](https://wpgit.ir/blogs/)
- [Read the complete README in Persian](README_fa.md)
