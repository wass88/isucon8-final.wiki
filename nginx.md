キャッシュ例. location ~ ^(favicon.ico|/fonts|/js|/css) { expires max; add_header Pragma public; add_header Cache-Control "public"; etag off; gzip_static always; gunzip on; }.

https://github.com/non117/isucon7/blob/master/conf/web/etc/nginx/sites-enabled/nginx.conf とか見ると良い