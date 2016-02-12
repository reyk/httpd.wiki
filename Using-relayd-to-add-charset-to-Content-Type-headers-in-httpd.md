Using the same example on [this wiki page](https://github.com/reyk/httpd/wiki/Using-relayd-to-add-Cache-Control-headers-to-httpd-traffic/_edit) we can add the following lines to add `charset=UTF-8` to the `Content-Type` header:

```
match request path "*/*.html" tag "html"
match response tagged "html" header set "Content-Type" value "text/html; charset=UTF-8"
```

All incoming traffic to a destination with `.html` in its path will be tagged as "html" by relayd and outgoing traffic with the "html" tag will have its `Content-Type` header set to `text/html; charset=UTF-8`.

So the full example will now look like:

```
# /etc/relayd.conf

table <local> { 127.0.0.1 }
ext_ip = "123.456.789.0"

http protocol "http" {
    tcp { nodelay, sack, socket buffer 65536, backlog 100 }
    match request path "*/*.html" tag "html"
    match response tagged "html" header set "Content-Type" value "text/html; charset=UTF-8"
    match response header set "Cache-Control" value "max-age=1814400"
    return error
    pass
}

relay "www" {
    listen on $ext_ip port 80
    protocol "http"
    forward to <local> port 8080 check tcp
}
```

A similar approach can be taken with `.css` and `.js` files.