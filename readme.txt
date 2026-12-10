=== Envwise Environment-Based Control ===
Contributors: davet86, alkesh7
Tags: environment, privacy, search engines, development, staging
Requires at least: 6.8
Tested up to: 7.2
Requires PHP: 7.0
Stable tag: 1.2.0
License: GPLv2 or later
License URI: https://www.gnu.org/licenses/gpl-2.0.html

Automatically controls search engine indexing based on your environment (production vs development/staging).

== Description ==

A WordPress plugin that automatically controls search engine indexing based on your environment (production vs development/staging).

This plugin prevents accidental search engine indexing of development, staging, or testing WordPress sites by automatically enforcing the "Discourage search engines from indexing this site" option when not in a production environment.

= Features =

* **Automatic Environment Detection**: Detects production vs non-production environments using two methods:
  * WP_ENV constant (takes priority if defined)
  * URL comparison between current site and configured production URL
* **Automatic Privacy Control**: Forces search engine discouragement on non-production environments
* **Production Override**: Allows search engine indexing only on production sites
* **Admin Dashboard**: Provides a clear status overview and configuration interface
* **Production URL Setting**: Define your production site URL for environment comparison
* **Plugin Deactivation Behavior**: Choose whether to restore search engine indexing when the plugin is deactivated
* **Status Dashboard**: Real-time environment status display under Tools menu
* **Visual Indicators**: Clear production/non-production status with color-coded indicators
* **Settings Integration**: Direct settings link from the plugins page
* **Admin Notices**: Informative notice on non-production environments that shows the production URL and can be dismissed or postponed for 24 hours

= Safety Features =

* **Database Protection**: Automatically updates the blog_public option based on environment
* **Activation/Deactivation Hooks**: Properly handles plugin lifecycle events
* **Backward Compatibility**: Maintains compatibility with existing installations

= Use Cases =

* **Development Sites**: Prevent accidental indexing of localhost or development domains
* **Staging Sites**: Protect staging environments from search engines
* **Multi-Environment Workflows**: Seamlessly deploy across different environments
* **Client Sites**: Ensure development work doesn't appear in search results

== Installation ==

1. Upload the plugin files to the `/wp-content/plugins/envwise/` directory, or install the plugin through the WordPress plugins screen directly.
2. Activate the plugin through the 'Plugins' screen in WordPress.
3. Use the Tools > Envwise screen to configure the plugin.

== Frequently Asked Questions ==

= How does the plugin detect environments? =

The plugin uses two methods:
1. WP_ENV constant (recommended) - if defined in wp-config.php
2. URL comparison between current site and configured production URL

= What environments are supported? =

The plugin recognizes 'production' as the production environment. Any other value (development, staging, local, etc.) is treated as non-production.

= Can I use this plugin on multisite? =

Currently, the plugin is designed for single-site installations. Multisite support is planned for future releases.

= Can I hide the non-production notice? =

Yes. "Got it" hides it for your user until the site URL, the production URL or WP_ENV changes. "Remind me later" hides it for 24 hours. If no production URL has been configured yet, the notice offers "Take Action" to open the settings instead of "Got it".

= What happens when I deactivate the plugin? =

By default the plugin restores search engine indexing when deactivated. If you turn off "Plugin Disabled Behavior" in the plugin configuration, the indexing setting for the current environment is saved instead (non-production sites stay discouraged).

== Screenshots ==

1. Environment status dashboard showing production environment
2. Environment status dashboard showing development environment
3. Plugin configuration settings
4. Admin notice for non-production environments

== Changelog ==

= 1.2.0 =
* The non-production notice can now be dismissed ("Got it") or postponed for 24 hours ("Remind me later").
* Reworded the notice to make clear that blocking search engines is intentional, and added a link to the production site.
* Added a "Take Action" button to the notice when no production URL is configured.
* The notice is now shown only to users who can manage options.

= 1.1.0 =
* Renamed the plugin to Envwise Environment-Based Control (slug and text domain: envwise).
* Renamed functions and constants to the envwise_ / ENVWISE_ prefix.
* Existing settings are migrated automatically on activation.

= 1.0.1 =
* Confirmed compatibility with WordPress 7.1.
* Fixed the "Plugin Disabled Behavior" setting being ignored on deactivation.
* Standardized the text domain to env-control.
* Hardened an admin notice against a fatal error when the current screen is unavailable.
* Coding standards and documentation cleanup (WordPress-Extra/WPCS).

= 1.0.0 =
* Initial release of Environment Control
* Automatic environment detection using WP_ENV constant or URL comparison
* Automatic search engine indexing control for non-production environments
* Admin dashboard with real-time environment status
* Configurable production URL settings
* Safe plugin deactivation behavior (restores search engine access by default; configurable)
* Visual indicators for production vs non-production status
* Admin notices for non-production environment awareness
* Extensible framework for custom environment-based controls
* Developer functions for custom integrations

== Configuration ==

= Setting Up Production URL =

1. Navigate to Tools > Envwise
2. Enter your production site URL (e.g., https://www.yoursite.com/)
3. Configure plugin deactivation behavior
4. Save settings

= Environment Detection Methods =

**Method 1: WP_ENV Constant (Recommended)**
Add this to your wp-config.php:

`// For production
define('WP_ENV', 'production');

// For development/staging
define('WP_ENV', 'development');
// or
define('WP_ENV', 'staging');`

**Method 2: URL Comparison**
If WP_ENV is not defined, the plugin compares:
* Current site URL: home_url('/')
* Configured production URL (from plugin settings)

== Upgrade Notice ==

= 1.2.0 =
The non-production notice is clearer and can now be dismissed or postponed for 24 hours.

= 1.1.0 =
The plugin is now Envwise Environment-Based Control. Custom code calling env_control_* functions must be updated to envwise_*.

= 1.0.1 =
Fixes the deactivation behavior setting being ignored and confirms WordPress 7.1 compatibility.

= 1.0.0 =
Initial release of the rewritten plugin with enhanced features and improved environment detection.
