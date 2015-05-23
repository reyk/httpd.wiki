This guide assumes that you are using `httpd` version that comes with OpenBSD 5.7.

To setup HTTPS website with HTTP redirect fallback, put that in your `httpd.conf`:

```
domain="yourdomain.com"
ext_if="egress"

server $domain {
        listen on $ext_if port 80
        block return 301 "https://$SERVER_NAME$REQUEST_URI"
}

server $domain {
        listen on $ext_if tls port 443
}
```

Mind that it relies on certificate path being `/etc/ssl/server.crt` and key path being `/etc/ssl/private/server.key`. If you want to customize paths, provide them in a separate `tls` block inside the second directive:

```
server "yourdomain.com" {
        listen on $ext_if tls port 443

        tls {
            certificate "/etc/ssl/domain.crt"
            key "/etc/ssl/private/domain.key"
        }
}
```

Mind that if you have any questions that are not answered on this wiki consult `httpd.conf(5)` manpage.
To do that, use this command:

```
$ man httpd.conf
```