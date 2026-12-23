# Braize Connector for WordPress: downloads

The packages of the Braize Connector plugin, which keeps the published posts, pages and WooCommerce products of a WordPress site current in a [Braize](https://br.aize.dev) workspace.

This repository holds only the released packages. Installed copies look here for new versions.

## Install

1. Download `braize-connector-X.Y.Z.zip` from the [latest release](https://github.com/aize-team/braize-connector-releases/releases/latest).
2. In WordPress open **Plugins > Add New > Upload Plugin**, choose the zip, then **Install Now** and **Activate**.
3. On the **Plugins** screen, click **Enable auto-updates** next to Braize Connector if you want new versions to be installed by themselves.

If your site blocks outgoing requests (`WP_HTTP_BLOCK_EXTERNAL`), add `github.com` to `WP_ACCESSIBLE_HOSTS`.

What the plugin sends to Braize, and when, is described in the `readme.txt` inside the package. License: GPLv2 or later.
