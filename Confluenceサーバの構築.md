
### 参考サイト
* [Confluence 6.X(Linux)](https://www.ricksoft.jp/document/pages/viewpage.action?pageId=202408477)
* [JIRAとConfluenceをCentOS6にインストール](https://14code.com/blog/20141120_892/)

### 1. MySQLのDB作成

```sql
# mysql -u root -p
> create database confluence default character set utf8;
> grant all privileges on confluence.* to confluence@localhost identified by 'confluence';
> flush privileges;
> exit
```

### 2. Confluenceインストール

```java
# wget https://www.atlassian.com/software/confluence/downloads/binary/atlassian-confluence-6.8.2-x64.bin
# ./atlassian-confluence-6.8.2-x64.bin
```


##### 参考：インストールLog
```java
Unpacking JRE ...
Starting Installer ...
May 05, 2018 12:07:10 AM java.util.prefs.FileSystemPreferences$2 run
INFO: Created system preferences directory in java.home.

This will install Confluence 6.8.2 on your computer.
OK [o, Enter], Cancel [c]
o
Choose the appropriate installation or upgrade option.
Please choose one of the following:
Express Install (uses default settings) [1],
Custom Install (recommended for advanced users) [2, Enter],
Upgrade an existing Confluence installation [3]
1
See where Confluence will be installed and the settings that will be used.
Installation Directory: /opt/atlassian/confluence
Home Directory: /var/atlassian/application-data/confluence
HTTP Port: 8090
RMI Port: 8000
Install as service: Yes
Install [i, Enter], Exit [e]
i

Extracting files ...


Please wait a few moments while we configure Confluence.
Installation of Confluence 6.8.2 is complete
Start Confluence now?
Yes [y, Enter], No [n]
y

Please wait a few moments while Confluence starts up.
Launching Confluence ...
Installation of Confluence 6.8.2 is complete
Your installation of Confluence 6.8.2 is now ready and can be accessed via
your browser.
Confluence 6.8.2 can be accessed at http://localhost:8090
Finishing installation ...
```