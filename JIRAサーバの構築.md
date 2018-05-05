全体として以下を参考にしました。

* [JIRA 7.1 のインストール(Linux)](https://www.ricksoft.jp/document/pages/viewpage.action?pageId=177995893#JIRA7.1%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%EF%BC%88Linux%EF%BC%89-1.JIRA%E3%82%92%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89)
* [CentOSへのJIRA7インストール手順（プロキシにnginxを使うバージョン）](https://qiita.com/saitoxu/items/a8b0dfd61a0c359959c0)

### 1. MySQLインストール
MySQLの最新版をyumからインストールする。  
https://qiita.com/ozawan/items/648bdc146041ceb2e390
 
#### インストール時のトラブルシューティング
以下を参考に解決。
* コマンド発行時のSocketエラー
  * https://qiita.com/kanohisa/items/564035efd74d9c75bdcb
* ROOTユーザのパスワード変更
  * http://www.goofoo.jp/2011/11/1457
* パスワード強度の変更
  * http://music431permemo.blogspot.jp/2016/01/mysql.html


### 2. JIRAインストール

```java
wget https://www.atlassian.com/software/jira/downloads/binary/atlassian-jira-software-7.9.1-x64.bin
```
### 3. Nginx設定

* jira.conf
```java
upstream jira {
    server 127.0.0.1:8080;
}

server {
    location ~ /jira {
        root /opt/atlassian/jira;
        if (-f $request_filename) {
            break;
        }

        proxy_read_timeout 300;
        proxy_connect_timeout 300;
        proxy_redirect     off;

        proxy_set_header   X-Forwarded-Proto $scheme;
        proxy_set_header   Host              $http_host;
        proxy_set_header   X-Real-IP         $remote_addr;
        proxy_set_header   X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header   Host $host;

        proxy_pass         http://jira;

        access_log  /var/log/nginx/jira_access.log;
        error_log   /var/log/nginx/jira_error.log;
    }
}
```


* /opt/atlassian/jira/conf/server.xml
```java
<?xml version="1.0" encoding="utf-8"?>
<Server port="8005" shutdown="SHUTDOWN">
    <Service name="Catalina">
        <!-- ... -->
        <Engine name="Catalina" defaultHost="localhost">
            <Host name="localhost" appBase="webapps" unpackWARs="true" autoDeploy="true">
                <!-- pathを""から"/jira"に変更 -->
                <Context path="/jira" docBase="${catalina.home}/atlassian-jira" reloadable="false" useHttpOnly="true">
                    <!-- ... -->
                </Context>
            </Host>
        </Engine>
    </Service>
</Server>
```

### 4. JIRA設定
```http://localhost/jira```から初期設定を行う。  
※事前にアトラシアンのアカウントは必要となります。


```
Error connecting to database
Cannot load connection class because of underlying exception: com.mysql.cj.core.exceptions.WrongArgumentException: Malformed database URL, failed to parse the connection string near '=InnoDB'.
```
https://community.atlassian.com/t5/Jira-questions/Error-connecting-to-database/qaq-p/602655

### 4. WEBサーバ高速化
サーバスペックによっては、かなりメモリを利用する。WEB　サーバでZIP圧縮することで、体感ではかなり早くなる。　　
https://14code.com/blog/20150117_1006/
以下を追記する。　　

* /etc/nginx/nginx.conf
```java
    gzip on;
    gzip_static on;
    gzip_disable "msie6";
    gzip_min_length 1000;
    gzip_vary on;
    gzip_proxied expired no-cache no-store private auth;
    gzip_comp_level 9;
    gzip_http_version 1.1;
    gzip_types text/plain text/css image/png image/gif image/jpeg application/x-javascript text/xml application/xml application/xml+rss text/javascript;
```


### 参考
##### JIRAインストールLog
```
Unpacking JRE ...
Starting Installer ...
May 03, 2018 7:59:24 PM java.util.prefs.FileSystemPreferences$1 run
INFO: Created user preferences directory.
May 03, 2018 7:59:24 PM java.util.prefs.FileSystemPreferences$2 run
INFO: Created system preferences directory in java.home.

This will install JIRA Software 7.9.1 on your computer.
OK [o, Enter], Cancel [c]
o
Choose the appropriate installation or upgrade option.
Please choose one of the following:
Express Install (use default settings) [1], Custom Install (recommended for advanced users) [2, Enter], Upgrade an existing JIRA installation [3]
1
Details on where JIRA Software will be installed and the settings that will be used.
Installation Directory: /opt/atlassian/jira
Home Directory: /var/atlassian/application-data/jira
HTTP Port: 8080
RMI Port: 8005
Install as service: Yes
Install [i, Enter], Exit [e]
i

Extracting files ...


Please wait a few moments while JIRA Software is configured.
Installation of JIRA Software 7.9.1 is complete
Start JIRA Software 7.9.1 now?
Yes [y, Enter], No [n]
y

Please wait a few moments while JIRA Software starts up.
Launching JIRA Software ...
Installation of JIRA Software 7.9.1 is complete
Your installation of JIRA Software 7.9.1 is now ready and can be accessed
via your browser.

JIRA Software 7.9.1 can be accessed at http://localhost:8080
Finishing installation ...
```
