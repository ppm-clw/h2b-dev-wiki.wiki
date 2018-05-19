### 参考サイト
* SonarQubeインストール
  * [centos6.xにsonarqubeをインストール](http://m-shige1979.hatenablog.com/entry/2016/01/07/080000)
  * [CentOS7にSonarQubeをインストールしアクセス確認まで](http://kenzo0107.hatenablog.com/entry/2016/05/19/192058)
  * [SonarQubeインストール（Windows）](http://daipresents.com/2016/sonnarqube/)
* SonarQube設定・チューニング
  * [Analysis Parameters](https://docs.sonarqube.org/display/SONAR/Analysis+Parameters)
　　　　* [SonarQube設定例](http://posaune.hatenablog.com/entry/2013/12/04/083834)

### 環境

|SoftWare|version|備考|
|---|---|---|
|SonarQube|5.6|https://www.sonarqube.org/downloads/|
|SonarQubeRunner|2.4|http://repo1.maven.org/maven2/org/codehaus/sonar/runner/sonar-runner-dist/2.4/|
|OracleJDK|1.8|http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html|
|MySql|5.6||


### 1. Mysqlインストール

* インストール後に出るエラー対応
```
[Warning] TIMESTAMP with implicit DEFAULT value is deprecated. Please use --explicit_defaults_for_timestamp server option (see documentation for more details).
```
https://qiita.com/nnmr/items/79400922df5810756bce

* データベース作成
```
mysql -uroot -e "create database sonar;"
mysql -uroot -e "CREATE USER 'sonar' IDENTIFIED BY 'sonar';"
mysql -uroot -e "GRANT ALL ON sonar.* TO 'sonar'@'%' IDENTIFIED BY 'sonar';"
mysql -uroot -e "GRANT ALL ON sonar.* TO 'sonar'@'localhost' IDENTIFIED BY 'sonar';"
```

### 2.OracleJDKインストール
OpneJDKではSonarが起動しないため、OracleJDKをインストールすること。
* インストール前
```
java version "1.7.0_181"
OpenJDK Runtime Environment (rhel-2.6.14.1.el6_9-x86_64 u181-b00)
OpenJDK 64-Bit Server VM (build 24.181-b00, mixed mode)
```
* インストール後
```
java version "1.8.0_172"
Java(TM) SE Runtime Environment (build 1.8.0_172-b11)
Java HotSpot(TM) 64-Bit Server VM (build 25.172-b11, mixed mode)
```

### 日本語化
https://www.monotalk.xyz/blog/install-SonarQube-on-El-Capitan/

### チューニング
SonarQubeサーバのMemoryが足らない可能性があるので、JavaOPTSに設定して確保領域を上げる。
* [How to avoid "GC overhead limit exceeded"?](http://danlec.com/st4k#questions/47175656)

### Sonar-Runnerの起動
ソースコードのフォルダに移動して以下を実行
```
cd /root/src/r2-app-master/cck-common
sh /usr/local/sonar-runner/bin/sonar-runner
```
###　Runner実行時のログ
解析自体は成功してる？そのあとのデータ転送でコケている。
```
9:58:21.929 INFO  - 256/256 source files have been analyzed
19:58:21.929 INFO  - Java Main Files AST scan done: 60520 ms
19:58:21.930 WARN  - Java bytecode has not been made available to the analyzer. The org.sonar.java.bytecode.visitor.DependenciesVisitor@124d7578, org.sonar.java.checks.unused.UnusedPrivateMethodCheck@19ee1ae6 are disabled.
19:58:21.930 INFO  - Java Test Files AST scan...
19:58:21.930 INFO  - 0 source files to be analyzed
19:58:21.933 INFO  - Java Test Files AST scan done: 3 ms
19:58:21.933 INFO  - Sensor JavaSquidSensor (done) | time=62391ms
19:58:21.933 INFO  - Sensor Lines Sensor
19:58:21.944 INFO  - 0/0 source files have been analyzed
19:58:21.979 INFO  - Sensor Lines Sensor (done) | time=46ms
19:58:21.979 INFO  - Sensor SurefireSensor
19:58:21.982 INFO  - parsing /root/src/r2-app-master/cck-common/target/surefire-reports
19:58:21.982 INFO  - Sensor SurefireSensor (done) | time=3ms
19:58:21.982 INFO  - Sensor SCM Sensor
19:58:21.982 INFO  - No SCM system was detected. You can use the 'sonar.scm.provider' property to explicitly specify it.
19:58:21.982 INFO  - Sensor SCM Sensor (done) | time=0ms
19:58:21.983 INFO  - Sensor Zero Coverage Sensor
19:58:22.694 INFO  - Sensor Zero Coverage Sensor (done) | time=708ms
19:58:22.694 INFO  - Sensor Code Colorizer Sensor
19:58:22.704 INFO  - Sensor Code Colorizer Sensor (done) | time=10ms
19:58:22.704 INFO  - Sensor CPD Block Indexer
19:58:22.704 INFO  - JavaCpdBlockIndexer is used for java
19:58:23.699 INFO  - Sensor CPD Block Indexer (done) | time=995ms
19:58:23.781 INFO  - Calculating CPD for 204 files
19:58:24.000 INFO  - CPD calculation finished
19:58:25.054 INFO  - Analysis report generated in 947ms, dir size=3 MB
19:58:26.155 INFO  - Analysis reports compressed in 1101ms, zip size=1 MB
19:58:28.030 INFO  - Analysis report uploaded in 1875ms
19:58:28.032 INFO  - ANALYSIS SUCCESSFUL, you can browse http://10.15.2.60:9000/dashboard/index/jp.cocokarada:cck-common
19:58:28.033 INFO  - Note that you will be able to access the updated dashboard once the server has processed the submitted analysis report
19:58:28.039 INFO  - More about the report processing at http://10.15.2.60:9000/api/ce/task?id=AWNomeuOBt748pi6S3N3
INFO: ------------------------------------------------------------------------
INFO: EXECUTION SUCCESS
INFO: ------------------------------------------------------------------------
Total time: 1:19.215s
Final Memory: 9M/195M
INFO: ------------------------------------------------------------------------
```






