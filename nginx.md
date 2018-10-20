# キャッシュ例
 ```
location ~ ^(favicon.ico|/fonts|/js|/css) {
  expires max;
  add_header Pragma public;
  add_header Cache-Control "public";
  etag off;
  gzip_static always;
  gunzip on;
}
```

https://github.com/non117/isucon7/blob/master/conf/web/etc/nginx/sites-enabled/nginx.conf とか見ると良い

# conf sample

ちなみにrubyアプリで投げてきたファイルを保存するのは、

```.rb
      save_path = "/home/isucon/tmp/"
      if asset
        File.open(save_path + asset_key(slot, id), 'wb') do |f|
          f.write(asset.read)
        end
      end
```

みたいに書く。