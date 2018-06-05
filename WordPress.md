### 参考サイト
* [CentOS6.7にNginx+PHP5.6+MySQLの環境を作ってWordpressの引っ越しをする](http://breaktimes.hatenablog.com/entry/2016/03/24/112038)
* [CentOSにnginx, php-fpm, mysqlの環境を構築する１](https://qiita.com/puttyo_bubu/items/5bf554ef2790f6435c32)
* [nginxでwordpressを動かすには](https://qiita.com/fk1/items/3ef1d989d1d5e44a1d03)

### バージョン
|SoftWare|version|備考|
|---|---|---|
|CentOS|6.9||
|PHP|5.6||
|MySQL|5.6||
|Nginx|1.10.2||
|WordPress|5.9|https://ja.wordpress.org/download/|

### 1. PHPインストール&設定
* epel&remiインストール
```Shell
rpm -Uvh http://ftp.iij.ad.jp/pub/linux/fedora/epel/6/x86_64/epel-release-6-8.noarch.rpm
rpm -Uvh http://rpms.famillecollet.com/enterprise/remi-release-6.rpm
```
* PHPインストール
```Shell
yum install --enablerepo=remi --enablerepo=remi-php56 php php-opcache php-devel php-mbstring php-mcrypt php-mysqlnd php-phpunit-PHPUnit php-pecl-xdebug php-pecl-xhprof
```

* /etc/php-fpm.d/www.conf
```php
+ user = nginx
+ group = nginx
```

### 2. MySQL設定
※インストールは割愛
```mysql
* wordpress用のDB作成
# mysql -uroot -p
Enter password:　【mysqlのrootユーザのパスワード】
mysql> create database wp;
mysql> grant all privileges on wp.* to wp@localhost identified by '【mysqlのwpユーザのパスワード】';
mysql> FLUSH PRIVILEGES;
```

### 3. Nginx設定
wordpress用のconfを作成する。    
* /etc/nginx/wp.conf
```Nginx
# server setting
server {
  listen 80;
  server_name 127.0.0.1;
  index index.php
  root /var/www/wordpress;

  location / {
    root /var/www/wordpress ;
    index index.html index.htm index.php;
  }

  location ~ \.php$ {
    root /var/www/wordpress ;
    fastcgi_pass   127.0.0.1:9000;
    fastcgi_index  index.php;
    fastcgi_split_path_info ^(.+\.php)(.*)$;
    fastcgi_param  SCRIPT_FILENAME /var/www/wordpress$fastcgi_script_name;
    include        fastcgi_params;
    fastcgi_read_timeout 180;
    charset utf-8;
    access_log /var/log/nginx/wp_access.log;
    error_log /var/log/nginx/wp_error.log;
  }
}
```
### 4. Wordpressインストー＆設定
* ダウンロード
最新版をダウンロードする。
```
wget https://ja.wordpress.org/latest-ja.zip
unzip latest-ja.zip
mv wordpress /var/www/wordpress
```

* wp-config.php  
秘密鍵は以下で生成すると便利。  
https://api.wordpress.org/secret-key/1.1/salt/

```php
- define('DB_NAME', 'database_name_here');
+ define('DB_NAME', 'wordpress');

- define('DB_USER', 'username_here');
+ define('DB_USER', 'dbuser');

- define('DB_PASSWORD', 'password_here');
+ define('DB_PASSWORD', '設定したパスワード');

- define('AUTH_KEY',         'put your unique phrase here');
- define('SECURE_AUTH_KEY',  'put your unique phrase here');
- define('LOGGED_IN_KEY',    'put your unique phrase here');
- define('NONCE_KEY',        'put your unique phrase here');
- define('AUTH_SALT',        'put your unique phrase here');
- define('SECURE_AUTH_SALT', 'put your unique phrase here');
- define('LOGGED_IN_SALT',   'put your unique phrase here');
- define('NONCE_SALT',       'put your unique phrase here');
+ define('AUTH_KEY',         'ランダムな文字列');
+ define('SECURE_AUTH_KEY',  'ランダムな文字列');
+ define('LOGGED_IN_KEY',    'ランダムな文字列');
+ define('NONCE_KEY',        'ランダムな文字列');
+ define('AUTH_SALT',        'ランダムな文字列');
+ define('SECURE_AUTH_SALT', 'ランダムな文字列');
+ define('LOGGED_IN_SALT',   'ランダムな文字列');
+ define('NONCE_SALT',       'ランダムな文字列');
```

### 起動確認
```Shell
service nginx start
service php-fpm start
```
http://[IPアドレス]/index.php  
にアクセスしてインストール画面が表示されれば成功。


### 5. WordPressセキュリティ対策
* [【WP】WordPressの基本的なセキュリティ対策](https://qiita.com/4cres/items/a0a656c4066fef3c23e2)
* [WordPressの特定のファイルに対してNginxでIPを規制する方法](http://oxynotes.com/?p=8748)
* [WordPressのセキュリティを徹底強化](http://csspro.digitalskill.jp/%E3%83%81%E3%83%A5%E3%83%BC%E3%83%88%E3%83%AA%E3%82%A2%E3%83%AB/%E3%83%AF%E3%83%BC%E3%83%89%E3%83%97%E3%83%AC%E3%82%B9/wordpress%E3%81%AE%E3%82%BB%E3%82%AD%E3%83%A5%E3%83%AA%E3%83%86%E3%82%A3%E5%BC%B7%E5%8C%96/)
* プラグイン：WP Cerber
  * [SiteGuard WP PluginがNginxに対応していないのでWP Cerberを使ってみた](https://blog.bgbgbg.net/archives/4302)
  * [Custom login page for WordPress](https://wpcerber.com/how-to-rename-wp-login-php/)
* 対策内容TODO

|対策|内容|備考|
|---|---|---|
|configファイルアクセス権限||●|
|reCAPTCHA導入|ログイン時のロボットブロック|●|
|ログイン画面へのアクセス制限||●|
|海外IP遮断|http://www.cgis.biz/tools/access/||
|バックアップ|||

### トラブルシューティング
#### Not File Found
index.phpアクセス時に表示される場合、nginxアクセスログを確認する。    
nginx設定ファイルの「fastfgi_param」の指定が良くない可能性がある。  
```
fastcgi_param  SCRIPT_FILENAME /var/www/wordpress$fastcgi_script_name;
```

#### お使いのサーバーの PHP では WordPress に必要な MySQL 拡張を利用できないようです。
index.phpアクセス時に表示される場合は、php-mysqlモジュールが足らない可能性がある。  
以下のコマンドのモジュールがインストールされているかを確認する。  
```
yum install --enablerepo=remi --enablerepo=remi-php56 php php-opcache php-devel php-mbstring php-mcrypt php-mysqlnd php-phpunit-PHPUnit php-pecl-xdebug php-pecl-xhprof
```
https://blog.kujira-station.com/201501261644  
**注意：php.iniのextension=mysql.soをコメントを外す必要なし。**
#### 表示されたインストール画面に静的ファイル（CSS/JS)が適応されていない
nginxのrootパスの問題でwordpressの静的ファイルが読み込めていない可能性あり。  
location /　配下のブロックに「root /var/www/wordpress;」を追加する。  

#### 初期インストール時にパスワードを忘れた場合
http://d.hatena.ne.jp/tanamon/20131017/1382023373

