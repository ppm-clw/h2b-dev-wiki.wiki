
最新版Sonar7.2(2018/5現在)のインストール・設定方法。

### 参考サイト

* [SonaQubeをCentOSにインストールする](http://taktos.hatenablog.com/entry/2014/05/26/SonaQube%E3%82%92CentOS%E3%81%AB%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)
* [SonarQube を使って5分で試す継続的インスペクション](https://qiita.com/takuya0301/items/df26b2cc7cdae7768849)
* [Analyzing with SonarQube Scanner](https://docs.sonarqube.org/display/SCAN/Analyzing+with+SonarQube+Scanner)


### 環境情報

|SoftWare|version|備考|
|---|---|---|
|CentOS|6.9|CPU:2core, Memory:2G, HDD:30G|
|SonarQube|7.2|https://www.sonarqube.org/downloads/|
|SonarScanner|3.2|http://repo1.maven.org/maven2/org/codehaus/sonar/runner/sonar-runner-dist/2.4/|
|OracleJDK|1.8|http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html|
|MySql|5.6||
|JavaOpts|-||

### 1. MySQL
割愛

### 2. OracleJDK
割愛

### 3. SonarQube
yumから最新のSonarQubeをインストールする。
* インストール
```
wget -O /etc/yum.repos.d/sonar.repo http://downloads.sourceforge.net/project/sonar-pkg/rpm/sonar.repo
yum -y install sonar
```
* 格納先

|種別|Path|
|---|---|
|home|/ops/sonar|
|log|/ops/sonar/logs|

* 起動方法
```
service sonar start
```

### Sonarqubeパラメータ
https://docs.sonarqube.org/display/SONAR/Analysis+Parameters
https://docs.sonarqube.org/display/PLUG/Java+Plugin+and+Bytecode

##### Property変数が5.6から変わっている
* [sonar jdbc properties are not supported anymore in sonarqube 5.3 version
](https://stackoverflow.com/questions/35230453/sonar-jdbc-properties-are-not-supported-anymore-in-sonarqube-5-3-version)