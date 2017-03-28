On this page, I am going to tell you how to find out if the plugin is working correctly.  It is going to be a little technical, but not difficult if you are comfortable doing that sort of thing.  In fact, if you are comfortable with it, this will be ridiculously easy. 

IMPORTANT:  If you have an version before 1.2.0, and you have WP_DEBUG set to true, then you are _already_ seeing log entries from the plugin.  To make these stop, you have two choices:  Either wait for the 1.2.0 upgrade (should be a couple of days if I have not already released it), or edit privacy-my-way/classes/Trait/Logging.php and set the debug property to false.  Okay, actually three choices: you can also download or clone the development branch.   But that's on you.  :)

# Seeing it in action

##  Turn on logging

First, turn WP_DEBUG on.  Open up your wp-config.php file and look for the line that says

```
define('WP_DEBUG', false);
```

Comment that line out, and right below it add these two lines:

```
define('WP_DEBUG', true);
define('WP_DEBUG_LOG', true);
```

Save that file.

Next, change to the wp-content directory.  In that directory create an empty file named ```privacy.flg```.  Well, the file doesn't have to be empty.  The plugin doesn't even read the file, it just looks to see if it is there.

The plugin will now start to generate entries in the ```wp-content/debug.log``` file showing a variety of information about what it is doing.  These entries will appear whenever your WordPress installation does a version check.  You should see the first entries within 12 hours or so.  My experience has been that it will increase the log file by about 50k-60k per day, sometimes more.

##  Stop logging

You can turn off logging by either reverting the changes to the wp-config.php file (recommended), or removing the ```privacy.flg``` file.


# What is it doing?

These are examples of what the log entries should look like.  Your entries can be somewhat different, depending on the setting you have chosen for the plugin.  If you believe you are not seeing what you should, open an issue here and include a _representative section_ of your log file.  I'll be happy to work with you to get things sorted out.

## Privacy class object

When viewing the log file, the first entry by the plugin should look something like this:

```
[28-Mar-2017 09:39:47 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, __construct, 35
[28-Mar-2017 09:39:47 UTC] Privacy_My_Way Object
(
    [form:protected] => 
    [options:protected] => Array
        (
            [blog] => yes
            [users] => many
            [plugins] => filter
            [install_default] => yes
            [plugin_list] => Array
                (
                    [akismet/akismet.php] => yes
                    [bbpress/bbpress.php] => yes
                    [buddypress/bp-loader.php] => yes
                    [glotpress/glotpress.php] => yes
                    [mobble/mobble.php] => yes
                    [nav-menu-roles/nav-menu-roles.php] => yes
                    [privacy-my-way/privacy-my-way.php] => no
                    [schema/schema.php] => yes
                    [property-plugin/tcc-real-estate.php] => no
                    [theme-check/theme-check.php] => no
                    [theme-my-login/theme-my-login.php] => yes
                )

            [themes] => filter
            [theme_list] => Array
                (
                    [fluidity] => no
                    [rtcenterprises] => no
                )

        )

    [debug:protected] => 1
    [force:protected] => 
    [logging:protected] => pmw_log_entry
    [debugging] => 
)
```

Your log entry may look a little different, depending on the plugin settings, but this should give you a general idea of what to expect.

## WordPress version check

The plugin will produce several entries when WordPress checks for a new version of itself.

###  URL check

This shows the URL that WordPress is attempting to contact.
```
[28-Mar-2017 09:39:47 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, filter_url, 314
[28-Mar-2017 09:39:47 UTC] Array
(
    [scheme] => https
    [host] => api.wordpress.org
    [path] => /core/version-check/1.7/
    [query] => version=4.7.3&php=5.6.30&locale=en_US&mysql=5.6.33&local_package=&blogs=1&users=11&multisite_enabled=0&initial_db_version=37965
)
```
### URL query vars

This shows the information that WordPress is attempting to phone home with.
```
[28-Mar-2017 09:39:47 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, filter_url, 318
[28-Mar-2017 09:39:47 UTC] Array
(
    [version] => 4.7.3
    [php] => 5.6.30
    [locale] => en_US
    [mysql] => 5.6.33
    [local_package] => 
    [blogs] => 1
    [users] => 11
    [multisite_enabled] => 0
    [initial_db_version] => 37965
)
```
Please note that the plugin will only filter ```blogs```, ```users```, and ```multisite_enabled```.  If you feel you want any of the others filtered, please open an issue and I'll see what I can do for you. :)

### User count

This is an entry about how many users you have.  The ```count``` variable is the one the plugin sends to wordpress.org.
```
[28-Mar-2017 09:39:47 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, pre_site_option_user_count, 81
[28-Mar-2017 09:39:47 UTC] setting: many
[28-Mar-2017 09:39:47 UTC] Array
(
    [original] => 11
    [users] => 11
    [count] => 28
    [option] => pmw_user_count
    [network_id] => 1
)
```
```original``` is the number of users generated by WordPress. ```users``` will either be the same, or if ```original``` is zero, then it will contain the number of users.

### URLs

The entry contains both the original URL and the URL that is sent to wordpress.org.
```
[28-Mar-2017 09:39:47 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, filter_url, 335
[28-Mar-2017 09:39:47 UTC] Array
(
    [original] => https://api.wordpress.org/core/version-check/1.7/?version=4.7.3&php=5.6.30&locale=en_US&mysql=5.6.33&local_package=&blogs=1&users=11&multisite_enabled=0&initial_db_version=37965
    [url] => https://api.wordpress.org/core/version-check/1.7/?version=4.7.3&php=5.6.30&locale=en_US&mysql=5.6.33&local_package&blogs=1&users=28&multisite_enabled=0&initial_db_version=37965
)
```
### wordpress.org response

This is a typical wordpress.org response.
```
[28-Mar-2017 09:39:47 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, pre_http_request, 137
[28-Mar-2017 09:39:47 UTC] response body
[28-Mar-2017 09:39:47 UTC] Array
(
    [offers] => Array
        (
            [0] => Array
                (
                    [response] => latest
                    [download] => https://downloads.wordpress.org/release/wordpress-4.7.3.zip
                    [locale] => en_US
                    [packages] => Array
                        (
                            [full] => https://downloads.wordpress.org/release/wordpress-4.7.3.zip
                            [no_content] => https://downloads.wordpress.org/release/wordpress-4.7.3-no-content.zip
                            [new_bundled] => https://downloads.wordpress.org/release/wordpress-4.7.3-new-bundled.zip
                            [partial] => 
                            [rollback] => 
                        )

                    [current] => 4.7.3
                    [version] => 4.7.3
                    [php_version] => 5.2.4
                    [mysql_version] => 5.0
                    [new_bundled] => 4.7
                    [partial_version] => 
                )

        )

    [translations] => Array
        (
        )

)
```
Again, your entries may look somewhat different, but they should not be _too_ different.

## Plugins

These entries are logged when WordPress is checking for plugin updates.

### Reported plugins

This entry shows what plugins that this plugin is reporting when plugins are being filtered.  Compare this entry to the ```Privacy My Way Object``` above to get an idea about what the plugin is attempting to do.
```
[28-Mar-2017 09:39:48 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, filter_plugins, 239
[28-Mar-2017 09:39:48 UTC] plugins option:  filter
[28-Mar-2017 09:39:48 UTC] Array
(
    [plugins] => Array
        (
            [akismet/akismet.php] => Array
                (
                    [Name] => Akismet Anti-Spam
                    [PluginURI] => https://akismet.com/
                    [Version] => 3.3
                    [Description] => Used by millions, Akismet is quite possibly the best way in the world to <strong>protect your blog from spam</strong>. It keeps yo
ur site protected even while you sleep. To get started: activate the Akismet plugin and then go to your Akismet Settings page to set up your API key.
                    [Author] => Automattic
                    [AuthorURI] => https://automattic.com/wordpress-plugins/
                    [TextDomain] => akismet
                    [DomainPath] => 
                    [Network] => 
                    [Title] => Akismet Anti-Spam
                    [AuthorName] => Automattic
                )

            [bbpress/bbpress.php] => Array
                (
                    [Name] => bbPress
                    [PluginURI] => https://bbpress.org
                    [Version] => 2.5.12
                    [Description] => bbPress is forum software with a twist from the creators of WordPress.
                    [Author] => The bbPress Community
                    [AuthorURI] => https://bbpress.org
                    [TextDomain] => bbpress
                    [DomainPath] => /languages/
                    [Network] => 
                    [Title] => bbPress
                    [AuthorName] => The bbPress Community
                )

            [buddypress/bp-loader.php] => Array
                (
                    [Name] => BuddyPress
                    [PluginURI] => https://buddypress.org/
                    [Version] => 2.8.2
                    [Description] => BuddyPress helps site builders and WordPress developers add community features to their websites, with user profile fields, activity streams, messaging, and notifications.
                    [Author] => The BuddyPress Community
                    [AuthorURI] => https://buddypress.org/
                    [TextDomain] => buddypress
                    [DomainPath] => /bp-languages/
                    [Network] => 
                    [Title] => BuddyPress
                    [AuthorName] => The BuddyPress Community
                )

            [glotpress/glotpress.php] => Array
                (
                    [Name] => GlotPress
                    [PluginURI] => https://wordpress.org/plugins/glotpress/
                    [Version] => 2.3.1
                    [Description] => GlotPress is a tool to help translators collaborate.
                    [Author] => the GlotPress team
                    [AuthorURI] => https://glotpress.blog
                    [TextDomain] => glotpress
                    [DomainPath] => 
                    [Network] => 
                    [Title] => GlotPress
                    [AuthorName] => the GlotPress team
                )

            [mobble/mobble.php] => Array
                (
                    [Name] => mobble
                    [PluginURI] => http://scott.ee/journal/mobble/
                    [Version] => 1.6
                    [Description] => Conditional functions for detecting a variety of mobile devices and tablets. For example is_android(), is_ios(), is_iphone().
                    [Author] => Scott Evans
                    [AuthorURI] => http://scott.ee
                    [TextDomain] => mobble
                    [DomainPath] => /languages
                    [Network] => 
                    [Title] => mobble
                    [AuthorName] => Scott Evans
                )

            [nav-menu-roles/nav-menu-roles.php] => Array
                (
                    [Name] => Nav Menu Roles
                    [PluginURI] => http://www.kathyisawesome.com/449/nav-menu-roles/
                    [Version] => 1.8.6
                    [Description] => Hide custom menu items based on user roles.
                    [Author] => Kathy Darling
                    [AuthorURI] => http://www.kathyisawesome.com
                    [TextDomain] => nav-menu-roles
                    [DomainPath] => 
                    [Network] => 
                    [Title] => Nav Menu Roles
                    [AuthorName] => Kathy Darling
                )

            [schema/schema.php] => Array
                (
                    [Name] => Schema
                    [PluginURI] => https://schema.press
                    [Version] => 1.6.5
                    [Description] => The next generation of Structured Data.
                    [Author] => Hesham
                    [AuthorURI] => http://zebida.com
                    [TextDomain] => schema-wp
                    [DomainPath] => languages
                    [Network] => 
                    [Title] => Schema
                    [AuthorName] => Hesham
                )

            [theme-my-login/theme-my-login.php] => Array
                (
                    [Name] => Theme My Login
                    [PluginURI] => http://www.jfarthing.com/extend/wordpress-plugins/theme-my-login/
                    [Version] => 6.4.9
                    [Description] => Themes the WordPress login, registration and forgot password pages according to your theme.
                    [Author] => Jeff Farthing
                    [AuthorURI] => http://www.jfarthing.com
                    [TextDomain] => theme-my-login
                    [DomainPath] => /languages
                    [Network] => 
                    [Title] => Theme My Login
                    [AuthorName] => Jeff Farthing
                )

        )

    [active] => Array
        (
            [1] => glotpress/glotpress.php
            [2] => mobble/mobble.php
            [3] => nav-menu-roles/nav-menu-roles.php
            [4] => theme-my-login/theme-my-login.php
        )

)
```
### URL
```
[28-Mar-2017 09:39:48 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, filter_url, 314
[28-Mar-2017 09:39:48 UTC] Array
(
    [scheme] => https
    [host] => api.wordpress.org
    [path] => /plugins/update-check/1.1/
)
```
### wordpress.org response
```
[28-Mar-2017 09:39:48 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, pre_http_request, 137
[28-Mar-2017 09:39:48 UTC] response body
[28-Mar-2017 09:39:48 UTC] Array
(
    [plugins] => Array
        (
        )

    [translations] => Array
        (
        )

    [no_update] => Array
        (
            [akismet/akismet.php] => Array
                (
                    [id] => 15
                    [slug] => akismet
                    [plugin] => akismet/akismet.php
                    [new_version] => 3.3
                    [url] => https://wordpress.org/plugins/akismet/
                    [package] => https://downloads.wordpress.org/plugin/akismet.3.3.zip
                )

            [bbpress/bbpress.php] => Array
                (
                    [id] => 11780
                    [slug] => bbpress
                    [plugin] => bbpress/bbpress.php
                    [new_version] => 2.5.12
                    [url] => https://wordpress.org/plugins/bbpress/
                    [package] => https://downloads.wordpress.org/plugin/bbpress.2.5.12.zip
                )

            [buddypress/bp-loader.php] => Array
                (
                    [id] => 7756
                    [slug] => buddypress
                    [plugin] => buddypress/bp-loader.php
                    [new_version] => 2.8.2
                    [url] => https://wordpress.org/plugins/buddypress/
                    [package] => https://downloads.wordpress.org/plugin/buddypress.2.8.2.zip
                    [upgrade_notice] => See: https://codex.buddypress.org/releases/version-2-8-2/
                )

            [glotpress/glotpress.php] => Array
                (
                    [id] => 13677
                    [slug] => glotpress
                    [plugin] => glotpress/glotpress.php
                    [new_version] => 2.3.1
                    [url] => https://wordpress.org/plugins/glotpress/
                    [package] => https://downloads.wordpress.org/plugin/glotpress.2.3.1.zip
                    [upgrade_notice] => Important note, if you have a custom template directory don&#039;t forget to update it with the changes in this release.
                )

            [mobble/mobble.php] => Array
                (
                    [id] => 20839
                    [slug] => mobble
                    [plugin] => mobble/mobble.php
                    [new_version] => 1.6
                    [url] => https://wordpress.org/plugins/mobble/
                    [package] => https://downloads.wordpress.org/plugin/mobble.zip
                )

            [nav-menu-roles/nav-menu-roles.php] => Array
                (
                    [id] => 34808
                    [slug] => nav-menu-roles
                    [plugin] => nav-menu-roles/nav-menu-roles.php
                    [new_version] => 1.8.6
                    [url] => https://wordpress.org/plugins/nav-menu-roles/
                    [package] => https://downloads.wordpress.org/plugin/nav-menu-roles.1.8.6.zip
                )

            [schema/schema.php] => Array
                (
                    [id] => 71908
                    [slug] => schema
                    [plugin] => schema/schema.php
                    [new_version] => 1.6.5
                    [url] => https://wordpress.org/plugins/schema/
                    [package] => https://downloads.wordpress.org/plugin/schema.zip
                    [upgrade_notice] => This update include an important fixed for empty array output on front page when set Yoast SEO output to true. Please, update the plugin on your site to get this fix.
                )

            [theme-my-login/theme-my-login.php] => Array
                (
                    [id] => 7109
                    [slug] => theme-my-login
                    [plugin] => theme-my-login/theme-my-login.php
                    [new_version] => 6.4.9
                    [url] => https://wordpress.org/plugins/theme-my-login/
                    [package] => https://downloads.wordpress.org/plugin/theme-my-login.6.4.9.zip
                )


        )

)
```
Any plugins due to be updated will be in the ```plugins``` array.

## Theme version checks

These entries are representative of what you should be seeing for the theme version checks.

### Installed themes
```
[28-Mar-2017 09:39:48 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, filter_themes, 253
[28-Mar-2017 09:39:48 UTC] https://api.wordpress.org/themes/update-check/1.1/
[28-Mar-2017 09:39:48 UTC] Array
(
    [active] => rtcenterprises
    [themes] => Array
        (
            [fluidity] => Array
                (
                    [Name] => Creative Fluidity
                    [Title] => Creative Fluidity
                    [Version] => 2.2.2
                    [Author] => The Creative Collective
                    [Author URI] => http://the-creative-collective.com
                    [Template] => fluidity
                    [Stylesheet] => fluidity
                )

            [rtcenterprises] => Array
                (
                    [Name] => Fluidity Child
                    [Title] => Fluidity Child
                    [Version] => 1.0.0
                    [Author] => Richard Coffee
                    [Author URI] => http://rtcenterprises.net
                    [Template] => fluidity
                    [Stylesheet] => rtcenterprises
                )

            [twentyfifteen] => Array
                (
                    [Name] => Twenty Fifteen
                    [Title] => Twenty Fifteen
                    [Version] => 1.7
                    [Author] => the WordPress team
                    [Author URI] => https://wordpress.org/
                    [Template] => twentyfifteen
                    [Stylesheet] => twentyfifteen
                )

            [twentyfourteen] => Array
                (
                    [Name] => Twenty Fourteen
                    [Title] => Twenty Fourteen
                    [Version] => 1.9
                    [Author] => the WordPress team
                    [Author URI] => https://wordpress.org/
                    [Template] => twentyfourteen
                    [Stylesheet] => twentyfourteen
                )

            [twentysixteen] => Array
                (
                    [Name] => Twenty Sixteen
                    [Title] => Twenty Sixteen
                    [Version] => 1.3
                    [Author] => the WordPress team
                    [Author URI] => https://wordpress.org/
                    [Template] => twentysixteen
                    [Stylesheet] => twentysixteen
                )

        )

)
```
### Reported themes
```
[28-Mar-2017 09:39:48 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, filter_themes, 301
[28-Mar-2017 09:39:48 UTC] themes:  filter
[28-Mar-2017 09:39:48 UTC] Array
(
    [active] => twentyfifteen
    [themes] => Array
        (
            [twentyfifteen] => Array
                (
                    [Name] => Twenty Fifteen
                    [Title] => Twenty Fifteen
                    [Version] => 1.7
                    [Author] => the WordPress team
                    [Author URI] => https://wordpress.org/
                    [Template] => twentyfifteen
                    [Stylesheet] => twentyfifteen
                )

            [twentyfourteen] => Array
                (
                    [Name] => Twenty Fourteen
                    [Title] => Twenty Fourteen
                    [Version] => 1.9
                    [Author] => the WordPress team
                    [Author URI] => https://wordpress.org/
                    [Template] => twentyfourteen
                    [Stylesheet] => twentyfourteen
                )

            [twentysixteen] => Array
                (
                    [Name] => Twenty Sixteen
                    [Title] => Twenty Sixteen
                    [Version] => 1.3
                    [Author] => the WordPress team
                    [Author URI] => https://wordpress.org/
                    [Template] => twentysixteen
                    [Stylesheet] => twentysixteen
                )

        )

)
```
### URL
```
[28-Mar-2017 09:39:48 UTC] source:  /your/path/to/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, filter_url, 314
[28-Mar-2017 09:39:48 UTC] Array
(
    [scheme] => https
    [host] => api.wordpress.org
    [path] => /themes/update-check/1.1/
)
```
### wordpress.org response
```
[28-Mar-2017 09:39:48 UTC] source:  /your/path/to/rtcenterprises/public_html/wp-content/plugins/privacy-my-way/classes/privacy.php, pre_http_request, 137
[28-Mar-2017 09:39:48 UTC] response body
[28-Mar-2017 09:39:48 UTC] Array
(
    [themes] => Array
        (
        )

    [translations] => Array
        (
        )

)
```

# Additional Notes

You will probably see several sets of the plugin and theme entries, or at least that has been my experience.  It looks like wordpress is actually checking both themes and plugins several times in a row.  I suspect these duplicate checks are actually for translations, but I have no way of testing that at this time.

If you see anything in your log that doesn't look right to you, please let me know by opening an issue here on github.  Please include a _representative section_ of your log.