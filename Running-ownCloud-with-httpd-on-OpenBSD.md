This guide assumes you are using [httpd(8)][] version that comes with OpenBSD 5.7 or higher.
OpenBSD 5.6 version doesn't support `redirect` and `block` directives.

## Installing ownCloud on OpenBSD

Install it from the ports tree or use a prebuilt package:

    # pkg_add owncloud

Then install PHP-FPM as it doesn't come with previous package.
First find out your PHP version:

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

Skip the section about [nginx(8)][] and configure _/etc/httpd.conf_ for [httpd(8)][] instead.
Put this in your _/etc/httpd.conf_:

```
# IP or interface to listen on. You can use * to listen everywhere.
# egress is an alias for the default route interface.
ext_if="egress"

# Root directory with respect to httpd chroot(2) directory,
# which is /var/www by default. If you installed ownCloud
# from package, it should be /var/www/owncloud. It means:
owncloud_dir="/owncloud"

# URI prefix path to get to ownCloud on your site.
# Change it from / to something like /owncloud
# if it is not the only thing you're going to run
# on a given domain:
owncloud_uri="/"

types { include "/usr/share/misc/mime.types" }

server "owncloud.example.com" {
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

Mind that it relies on certificate path being _/etc/ssl/server.crt_ and key path being _/etc/ssl/private/server.key_. If you want to customize paths, provide them in a separate `tls` block inside the `server` directive:

```
server "owncloud.example.com" {
        listen on $ext_if port 80
        listen on $ext_if tls port 443

        tls {
            certificate "/etc/ssl/example.crt"
            key "/etc/ssl/private/example.key"
        }
        
        # ...
}
```

[See another guide][http-fallback] if you want HTTP version to redirect to HTTPS version.

[http-fallback]: https://github.com/reyk/httpd/wiki/Setting-up-HTTPS-site-with-HTTP-redirect-fallback

## Limitations

The following optional features are not supported:

* [WebFinger](http://en.wikipedia.org/wiki/WebFinger)
* `Expires` headers (if you do need that, use [relayd(8)][] instead)
* Custom error pages

## Running

    # /etc/rc.d/php_fpm start
    # /etc/rc.d/httpd start

Don't forget to start them on boot. To do that, add the following
directive (or append to it) in _/etc/rc.conf.local_:

    pkg_scripts="php_fpm httpd"

## Using from iOS

iOS ownCloud app can access the server without problems. For example, to test it
with the default `root` user, open the app and enter your URL and credentials:

* World: https://owncloud.example.com/
* User: root
* Password: ********

The calendar integration works with CalDAV. Use [some guide][caldav-guide]
to set it up. Credentials are as follows:

* URL: https://owncloud.example.com/remote.php/caldav/principals/root/
* User: root
* Password: ********
* Port: 443
* SSL

[caldav-guide]: http://www.imore.com/how-to-setup-calendar-accounts-using-caldav-iphone-ipad

[chroot(2)]: http://www.openbsd.org/cgi-bin/man.cgi/OpenBSD-current/man2/chroot.2
[httpd(8)]: http://www.openbsd.org/cgi-bin/man.cgi/OpenBSD-current/man8/httpd.8
[nginx(8)]: http://www.openbsd.org/cgi-bin/man.cgi/OpenBSD-5.6/man8/nginx.8
[relayd(8)]: http://www.openbsd.org/cgi-bin/man.cgi/OpenBSD-current/man8/relayd.8