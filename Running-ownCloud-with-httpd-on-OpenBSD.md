As some people have asked about running ownCloud with [httpd](http://bsd.plumbing/), I installed and tested it. The good news is that the owncloud-7.0.4 package from OpenBSD works with httpd on -current/-5.7beta. 5.6-stable might be possible with some limitations, if you comment out the /owncloud/ path options.

## Installing ownCloud on OpenBSD

To install ownCloud, use OpenBSD's package or install it from the ports tree:

    # pkg_add owncloud

Read the installation instructions in _/usr/local/share/doc/pkg-readmes/owncloud-7.0.4_.

You don't have to create the symlink from /var/www/htdocs/owncloud to ../owncloud. The following example is for an owncloud-only configuration. Of course, there are other creative ways to restrict it to /owncloud on a server with other content.

## httpd Configuration

Skip the section about nginx(8) and configure _/etc/httpd.conf_ for httpd(8) instead.

**NOTE: THE FOLLOWING CONFIGURATION RESULTED FROM AN INITIAL TEST. USE WITH CAUTION.**

<pre>
types { 
        include "/usr/share/misc/mime.types"
}

server "myowncloud.example.com" {
        listen on * port 80
        listen on * tls port 443

        # Set max upload size to 513M (in bytes)
        connection max request body 537919488

        root "/owncloud"

        # First deny access to the specified files
        # (as a workaround, run 'mkdir -m 0 /var/www/forbidden' first)
        location "*/db_structure.xml" {
                root "/forbidden"
        }
        location "*/.ht*" {
                root "/forbidden"
        }
        location "*/README" {
                root "/forbidden"
        }
        location "*/data" {
                root "/forbidden"
        }
        location "*/config" {
                root "/forbidden"
        }

        # If it is accessed as /owncloud
        location "/owncloud/*.php*" {
                root { "/owncloud", strip 1 }
                fastcgi socket "/run/php-fpm.sock"
        }
        location "/owncloud/*" {
                root { "/owncloud", strip 1 }
        }

        # Any other PHP file
        location "/*.php*" {
                fastcgi socket "/run/php-fpm.sock"
        }
}
</pre>

## Limitations

The following optional features doesn't seem to be supported:

* WebFinger
* EXPIRES headers
* Customer error pages that are provided by ownCloud

For reference, these are the related rules from the examples for nginx:

<pre>         
        # No WebFinger possible
        #rewrite ^/.well-known/host-meta /public.php?service=host-meta last;
        #rewrite ^/.well-known/host-meta.json /public.php?service=host-meta-jso$
        #rewrite ^/.well-known/carddav /remote.php/carddav/ redirect;
        #rewrite ^/.well-known/caldav /remote.php/caldav/ redirect;

        # What does this mean?
        #rewrite ^(/core/doc/[^\/]+/)$ $1/index.html;
                
        # No (optional) EXPIRES headers in httpd
        #location ~* ^.+\.(jpg|jpeg|gif|bmp|ico|png|css|js|swf)$ {
        #       expires 30d;
        #       # Optional: Don't log access to assets
        #       access_log off;
        #}
        
        # Custom error pages are currently not supported
        #error_page 403 /core/templates/403.php;
        #error_page 404 /core/templates/404.php;
</pre>

## Run it

    # /etc/rc.d/php_fpm start
    # /etc/rc.d/httpd start

## Test from iOS

The ownCloud App from iOS can access the server without problems. For example, to test it with the default "root" user, open the App and enter your URL and credentials:

* (World): https://myowncloud.example.com/
* (User): root
* (Password): ********

The calendar integration works with CalDAV:

* SSL
* Port: 443
* Account-URL: https://myowncloud.example.com/remote.php/caldav/principals/root/


