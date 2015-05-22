This guide assumes you are using [httpd(8)][] version that comes with OpenBSD 5.7 or higher.
OpenBSD 5.6 version doesn't support `redirect` and `block` directives.

## Installing ownCloud on OpenBSD

Install it from the ports tree or use a prebuilt package:

    # pkg_add owncloud

Then install PHP-FPM as it doesn't come with previous package. First
find out your PHP version:

    $ pkg_info -I php
    php-5.5.22  server-side HTML-embedded scripting language

And then install the matching php-fpm package:

    # pkg_add php-fpm
    quirks-2.54 signed on 2015-03-09T11:04:08Z
    Ambiguous: choose package for php-fpm
    a       0: <None>
            1: php-fpm-5.3.29p1
            2: php-fpm-5.4.38
            3: php-fpm-5.5.22
            4: php-fpm-5.6.5
    Your choice: 3
    php-fpm-5.5.22: ok

Read the installation instructions in _/usr/local/share/doc/pkg-readmes/owncloud-7.0.4_.
Mind that version number in the path above (in this case, 7.0.4) may differ.

## [httpd(8)][] configuration

Skip the section about [nginx(8)][] and configure _/etc/httpd.conf_ for httpd(8) instead.
Put this in your _/etc/httpd.conf_:

```
# IP or device to listen on. You can use * to listen on all devices.
# egress is an alias for the default route interface.
ext_if="egress"

# Root directory with respect to httpd chroot(2) directory,
# which is /var/www by default. If you installed ownCloud
# from package, it should be /var/www/owncloud. It means:
owncloud_dir="/owncloud"

# URI prefix path to get to ownCloud on your site.
# If it is the only thing you will run on your site,
# I suggest you to use / instead:
owncloud_uri="/owncloud"

types { include "/usr/share/misc/mime.types" }

server "example.com" {
        listen on $ext_if port 80
        listen on $ext_if tls port 443

        # Set max upload size to 513M (in bytes)
        connection max request body 537919488

        # First deny access to the specified files
        location "$owncloud_uri/db_structure.xml" { block }
        location "$owncloud_uri/.ht*"             { block }
        location "$owncloud_uri/README"           { block }
        location "$owncloud_uri/data*"            { block }
        location "$owncloud_uri/config*"          { block }

        location "$owncloud_uri/*.php*" {
                root { $owncloud_dir, strip 1 }
                fastcgi socket "/run/php-fpm.sock"
        }

        location "$owncloud_root_uri/*" {
                root { $owncloud_dir, strip 1 }
        }
}
```

## Limitations

The following optional features are not supported:

* WebFinger
* EXPIRES headers (use [relayd(8)][] instead)
* Custom error pages

## Run it

    # /etc/rc.d/php_fpm start
    # /etc/rc.d/httpd start

Don't forget to start them on boot. To do that, add the following
directive (or append to it) in _/etc/rc.conf.local_:

    pkg_scripts="php_fpm httpd"

## Test from iOS

The ownCloud App from iOS can access the server without problems. For example, to test it with the default "root" user, open the App and enter your URL and credentials:

* (World): https://example.com/
* (User): root
* (Password): ********

The calendar integration works with CalDAV:

* SSL
* Port: 443
* Account-URL: https://example.com/remote.php/caldav/principals/root/

[httpd(8)]: http://www.openbsd.org/cgi-bin/man.cgi/OpenBSD-current/man8/httpd.8?query=httpd&sec=8
[nginx(8)]: http://www.openbsd.org/cgi-bin/man.cgi/OpenBSD-5.6/man8/nginx.8?query=nginx&sec=8&manpath=OpenBSD%2d5%2e6
[relayd(8)]: http://www.openbsd.org/cgi-bin/man.cgi/OpenBSD-current/man8/relayd.8?query=relayd&sec=8
