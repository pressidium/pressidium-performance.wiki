<p align="center">
    <img width="128" height="128" src="https://github.com/user-attachments/assets/811201ba-c8cc-4b36-a663-5465a72ab342" />
</p>

The Pressidium Performance plugin is designed to supercharge your site’s speed and enhance your visitors’ experience by reducing load times and improving your site’s performance scores. It optimizes JavaScript and CSS by minifying and merging files, and compresses images in your Media Library using modern formats like WebP and AVIF to accelerate media loading without sacrificing quality.

## Requirements

- **WordPress 6.9** or later
- **PHP 8.1** or later

## Installation

### Automatic installation

> [!NOTE]
> The plugin has been submitted for review to be added to the WordPress Plugin Directory. Until it’s approved, you can only install it manually.

Automatic installation is the easiest option — WordPress will handle the file transfer, and you won’t need to leave your web browser.

1. Log in to your WordPress dashboard
2. Navigate to the “Plugins” menu
3. Search for “Pressidium Performance”
4. Click “Install Now” and WordPress will take it from there
5. Activate the plugin through the “Plugins” menu on WordPress

### Manual installation

1. Upload the entire `pressidium-performance` folder to the `wp-content/plugins/` directory
2. Activate the plugin through the “Plugins” menu on WordPress

### Setting it up for development

> [!NOTE]
> **Interested in contributing?** Thank you! You’ll find everything you need in [`CONTRIBUTING.md`](https://github.com/pressidium/pressidium-performance/blob/master/CONTRIBUTING.md)

1. Install Composer dependencies

    ```
    composer install
    ```

2. Install NPM dependencies

    ```
    npm install
    ```

3. Build the plugin

    ```
    npm run build
    ```

   or start watching for changes

    ```
    npm start
    ```

## About the plugin

This is a free and open source WordPress plugin developed by [Pressidium®](https://pressidium.com/). Pressidium offers managed hosting for WordPress optimized for performance, security, and scalability, powered by Pressidium EDGE, a globally distributed platform engineered for nonstop performance, fault tolerance, and mission-critical reliability.

## Getting started

Once the plugin is installed and activated, you can adjust its settings by navigating to wp-admin → “Performance”.

For more information about configuring the plugin, refer to the [Configuration](https://github.com/pressidium/pressidium-performance/wiki/Configuration) section of this wiki.
