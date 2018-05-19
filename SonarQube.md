
### 参考サイト
* SonarQubeインストール
  * [SonaQubeをCentOSにインストールする](http://taktos.hatenablog.com/entry/2014/05/26/SonaQube%E3%82%92CentOS%E3%81%AB%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%99%E3%82%8B)★バーション的にはこれあってそう。
  * [centos6.xにsonarqubeをインストール](http://m-shige1979.hatenablog.com/entry/2016/01/07/080000)
  * [CentOS7にSonarQubeをインストールしアクセス確認まで](http://kenzo0107.hatenablog.com/entry/2016/05/19/192058)
  * [SonarQubeインストール（Windows）](http://daipresents.com/2016/sonnarqube/)
* SonarQube設定・チューニング
  * [Analysis Parameters](https://docs.sonarqube.org/display/SONAR/Analysis+Parameters)
  * [SonarQube設定例](http://posaune.hatenablog.com/entry/2013/12/04/083834)

### 環境

|SoftWare|version|備考|
|---|---|---|
|CentOS|6.9|CPU:2core, Memory:2G, HDD:30G|
|SonarQube|5.6|https://www.sonarqube.org/downloads/|
|SonarQubeRunner|2.4|http://repo1.maven.org/maven2/org/codehaus/sonar/runner/sonar-runner-dist/2.4/|
|OracleJDK|1.8|http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html|
|MySql|5.6||

### 1. Mysql
* インストール
```
sudo yum -y install http://dev.mysql.com/get/mysql-community-release-el6-5.noarch.rpm
sudo yum -y install mysql-community-*
sudo service mysqld start
sudo chkconfig mysqld on
```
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

### 2.OracleJDK
OpneJDKではSonarが起動しないため、OracleJDKをインストールすること。
* インストール
以下からrpmファイルをダウンロードしてきてyumインストールする。  
http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html

```
yum -y install jdk-8u172-linux-x64.rpm
```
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

### 3. SonarQube
* インストール
```
wget https://sonarsource.bintray.com/Distribution/sonarqube/sonarqube-5.6.zip
unzip sonarqube-5.6.zip
mv sonarqube-5.6 /usr/local/sonarqube
```
* sonar.properties
```
#--------------------------------------------------------------------------------------------------
# DATABASE
#
# IMPORTANT: the embedded H2 database is used by default. It is recommended for tests but not for
# production use. Supported databases are MySQL, Oracle, PostgreSQL and Microsoft SQLServer.

# User credentials.
# Permissions to create tables, indices and triggers must be granted to JDBC user.
# The schema must be created first.
sonar.jdbc.username=sonar
sonar.jdbc.password=sonar

#----- Embedded Database (default)
# H2 embedded database server listening port, defaults to 9092
#sonar.embeddedDatabase.port=9092


#----- MySQL 5.x
# Only InnoDB storage engine is supported (not myISAM).
# Only the bundled driver is supported. It can not be changed.
sonar.jdbc.url=jdbc:mysql://localhost:3306/sonar?useUnicode=true&characterEncoding=utf8&rewriteBatchedStatements=true&useConfigs=maxPerformance
```
* SonarQubeの日本語化  
https://github.com/xpfriend/sonar-l10n-ja  
https://www.monotalk.xyz/blog/install-SonarQube-on-El-Capitan/  

* SonarQubeの起動
```
sh /usr/local/sonarqube/bin/linux-x86-64/sonar.sh start
```
[http://localhost:9000/](http://localhost:9000/)
にアクセスして表示されれば成功。

### チューニング
SonarQubeサーバのMemoryが足らない可能性があるので、JavaOPTSに設定して確保領域を上げる。
* [How to avoid "GC overhead limit exceeded"?](http://danlec.com/st4k#questions/47175656)

### SonarQubeScanner
ソースコードを解析して結果をサーバに転送するツール。 
* インストール
``` 
wget http://repo1.maven.org/maven2/org/codehaus/sonar/runner/sonar-runner-dist/2.4/sonar-runner-dist-2.4.zip
unzip sonar-runner-dist-2.4.zip
```
* 配備・設定
```
sudo mv sonar-runner-2.4 /usr/local/sonar-runner
sudo echo 'export PATH="/usr/local/sonar-runner/bin:$PATH"' >> ~/.bash_profile
source  ~/.bash_profile
```
* sonar-runner.properties
```
#Configure here general information about the environment, such as SonarQube DB details for example
#No information about specific project should appear here

#----- Default SonarQube server
sonar.host.url=http://192.168.33.10:9000

#----- PostgreSQL
#sonar.jdbc.url=jdbc:postgresql://localhost/sonar

#----- MySQL
sonar.jdbc.url=jdbc:mysql://localhost:3306/sonar?useUnicode=true&amp;characterEncoding=utf8

#----- Oracle
#sonar.jdbc.url=jdbc:oracle:thin:@localhost/XE

#----- Microsoft SQLServer
#sonar.jdbc.url=jdbc:jtds:sqlserver://localhost/sonar;SelectMethod=Cursor

#----- Global database settings
sonar.jdbc.username=sonar
sonar.jdbc.password=sonar

#----- Default source code encoding
sonar.sourceEncoding=UTF-8

#----- Security (when 'sonar.forceAuthentication' is set to 'true')
sonar.login=admin
sonar.password=admin
```


ソースコードのフォルダに移動して以下を実行
```
cd /root/src/r2-app-master/cck-common
sh /usr/local/sonar-runner/bin/sonar-runner
```

### エラー改善・チューニング集
##### 事象
Runnerの静的解析完了後にSonarQubeに転送されDB登録がされるがそこでエラー。  
エラー内容から、iBytisのinsert時にDB文字コードでエラーとなっている？？  
MySQLのデータベース・テーブルを「utf8」→「utf8mb4」に変換が必要そう。  

##### mysqlの対応
* [UTF-8 エンコードされた絵文字を MySQL / JDBC で取り扱うには？　　](http://blog.k11i.biz/2012/11/utf-8-mysql-jdbc.html)
* [既存のカラムのCHARACTER SETを全部utf8mb4に変更する](http://d.hatena.ne.jp/nazoking/20140603/1401782657)
* https://qiita.com/deco/items/bfa125ae45c16811536a

##### Runnerの実行ログ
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
##### Runner実行後のSonarサーバ側エラー

```
2018.05.16 22:03:27 INFO  [o.s.s.c.t.CeWorkerCallableImpl] Execute task | project=jp.cocokarada:cck-common | type=REPORT | id=AWNpDFQWZIRuC0PV-51Z | submitter=admin
2018.05.16 22:03:28 INFO  [o.s.s.c.s.ExtractReportStep] Analysis report extracted | compressedSize=1 MB
2018.05.16 22:03:28 INFO  [o.s.s.c.s.ComputationStepExecutor] Extract report | time=308ms
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep] SonarQube plugins:
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - C# 5.0 (csharp)
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - Java 3.13.1 (java)
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - Git 1.2 (scmgit)
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - SVN 1.3 (scmsvn)
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - JavaScript 2.11 (javascript)
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - Japanese Pack 1.4-SNAPSHOT (l10nja)
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep] Global properties:
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.core.id=20180516220004
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.core.startTime=2018-05-16T22:00:04+0900
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.core.version=5.6
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.permission.template.default=default_template
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.qualitygate=1
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep] Settings for module: jp.cocokarada:cck-common
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.dotnet.key.generation.strategy=safe
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.host.url=http://10.15.2.60:9000
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.jdbc.password=******
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.jdbc.url=jdbc:mysql://localhost:3306/sonar?useUnicode=true&amp;characterEncoding=utf8mb4
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.jdbc.username=sonar
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.language=java
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.login=******
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.password=******
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.projectBaseDir=/root/src/r2-app-master/cck-common/.
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.projectKey=jp.cocokarada:cck-common
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.projectName=R2-APP-COMMON
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.projectVersion=3.5.3
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.sourceEncoding=UTF-8
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.sources=src
2018.05.16 22:03:28 INFO  [o.s.s.c.s.LogScannerContextStep]   - sonar.working.directory=/root/src/r2-app-master/cck-common/./.sonar
2018.05.16 22:03:28 INFO  [o.s.s.c.s.ComputationStepExecutor] Log scanner context | time=10ms
2018.05.16 22:03:28 INFO  [o.s.s.c.s.ComputationStepExecutor] Load analysis metadata | time=193ms
2018.05.16 22:03:28 INFO  [o.s.s.c.s.ComputationStepExecutor] Build tree of components | time=462ms
2018.05.16 22:03:28 INFO  [o.s.s.c.s.ComputationStepExecutor] Validate project | time=17ms
2018.05.16 22:03:29 INFO  [o.s.s.c.s.ComputationStepExecutor] Load quality profiles | time=462ms
2018.05.16 22:03:29 INFO  [o.s.s.c.s.ComputationStepExecutor] Load Quality gate | time=17ms
2018.05.16 22:03:29 INFO  [o.s.s.c.s.ComputationStepExecutor] Load differential periods | time=43ms
2018.05.16 22:03:29 INFO  [o.s.s.c.s.ComputationStepExecutor] Load inner file and in project duplications | time=79ms
2018.05.16 22:03:29 INFO  [o.s.s.c.d.CrossProjectDuplicationStatusHolderImpl] Cross project duplication is disabled because it's disabled in the analysis report
2018.05.16 22:03:29 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute cross project duplications | time=0ms
2018.05.16 22:03:29 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute size measures | time=363ms
2018.05.16 22:03:29 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute new coverage | time=135ms
2018.05.16 22:03:30 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute coverage measures | time=35ms
2018.05.16 22:03:30 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute comment measures | time=63ms
2018.05.16 22:03:31 INFO  [o.s.s.c.s.ComputationStepExecutor] Copy custom measures | time=1015ms
2018.05.16 22:03:31 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute duplication measures | time=213ms
2018.05.16 22:03:31 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute duplication data measures | time=141ms
2018.05.16 22:03:31 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute language distribution | time=219ms
2018.05.16 22:03:31 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute test measures | time=17ms
2018.05.16 22:03:32 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute complexity measures | time=538ms
2018.05.16 22:03:32 INFO  [o.s.s.c.s.ComputationStepExecutor] Load measure computers | time=7ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ExecuteVisitorsStep]   Execution time for each component visitor:
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ExecuteVisitorsStep]   - LoadComponentUuidsHavingOpenIssuesVisitor | time=16ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ExecuteVisitorsStep]   - IntegrateIssuesVisitor | time=4757ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ExecuteVisitorsStep]   - CloseIssuesOnRemovedComponentsVisitor | time=0ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ExecuteVisitorsStep]   - QualityModelMeasuresVisitor | time=69ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ExecuteVisitorsStep]   - NewQualityModelMeasuresVisitor | time=15ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ExecuteVisitorsStep]   - LastCommitVisitor | time=1ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ExecuteVisitorsStep]   - MeasureComputersVisitor | time=7ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ComputationStepExecutor] Execute component visitors | time=4916ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute measure variations | time=311ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute Quality Gate measures | time=67ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ComputationStepExecutor] Compute Quality profile measures | time=16ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ComputationStepExecutor] Generate Quality profile events | time=4ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ComputationStepExecutor] Generate Quality gate events | time=12ms
2018.05.16 22:03:37 INFO  [o.s.s.c.s.ComputationStepExecutor] Persist components | time=74ms
2018.05.16 22:03:38 INFO  [o.s.s.c.s.ComputationStepExecutor] Persist snapshots | time=300ms
2018.05.16 22:03:40 INFO  [o.s.s.c.s.ComputationStepExecutor] Persist measures | time=2294ms
2018.05.16 22:03:43 ERROR [o.s.s.c.t.CeWorkerCallableImpl] Failed to execute task AWNpDFQWZIRuC0PV-51Z
org.apache.ibatis.exceptions.PersistenceException: 
### Error flushing statements.  Cause: org.apache.ibatis.executor.BatchExecutorException: org.sonar.db.issue.IssueMapper.insert (batch index #1) failed. Cause: java.sql.BatchUpdateException: Incorrect string value: '\xF0\xA0\x80\x8B\xF0\xA0...' for column 'message' at row 131
### Cause: org.apache.ibatis.executor.BatchExecutorException: org.sonar.db.issue.IssueMapper.insert (batch index #1) failed. Cause: java.sql.BatchUpdateException: Incorrect string value: '\xF0\xA0\x80\x8B\xF0\xA0...' for column 'message' at row 131
	at org.apache.ibatis.exceptions.ExceptionFactory.wrapException(ExceptionFactory.java:26) ~[mybatis-3.2.7.jar:3.2.7]
	at org.apache.ibatis.session.defaults.DefaultSqlSession.flushStatements(DefaultSqlSession.java:202) ~[mybatis-3.2.7.jar:3.2.7]
	at org.sonar.db.DbSession.flushStatements(DbSession.java:151) ~[sonar-db-5.6.jar:na]
	at org.sonar.db.BatchSession.flushStatements(BatchSession.java:192) ~[sonar-db-5.6.jar:na]
	at org.sonar.server.computation.step.PersistIssuesStep.execute(PersistIssuesStep.java:86) ~[sonar-server-5.6.jar:na]
	at org.sonar.server.computation.step.ComputationStepExecutor.executeSteps(ComputationStepExecutor.java:64) ~[sonar-server-5.6.jar:na]
	at org.sonar.server.computation.step.ComputationStepExecutor.execute(ComputationStepExecutor.java:52) ~[sonar-server-5.6.jar:na]
	at org.sonar.server.computation.taskprocessor.report.ReportTaskProcessor.process(ReportTaskProcessor.java:75) ~[sonar-server-5.6.jar:na]
	at org.sonar.server.computation.taskprocessor.CeWorkerCallableImpl.executeTask(CeWorkerCallableImpl.java:81) [sonar-server-5.6.jar:na]
	at org.sonar.server.computation.taskprocessor.CeWorkerCallableImpl.call(CeWorkerCallableImpl.java:56) [sonar-server-5.6.jar:na]
	at org.sonar.server.computation.taskprocessor.CeWorkerCallableImpl.call(CeWorkerCallableImpl.java:35) [sonar-server-5.6.jar:na]
	at java.util.concurrent.FutureTask.run(FutureTask.java:266) [na:1.8.0_172]
	at java.util.concurrent.Executors$RunnableAdapter.call(Executors.java:511) [na:1.8.0_172]
	at java.util.concurrent.FutureTask.run(FutureTask.java:266) [na:1.8.0_172]
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.access$201(ScheduledThreadPoolExecutor.java:180) [na:1.8.0_172]
	at java.util.concurrent.ScheduledThreadPoolExecutor$ScheduledFutureTask.run(ScheduledThreadPoolExecutor.java:293) [na:1.8.0_172]
	at java.util.concurrent.ThreadPoolExecutor.runWorker(ThreadPoolExecutor.java:1149) [na:1.8.0_172]
	at java.util.concurrent.ThreadPoolExecutor$Worker.run(ThreadPoolExecutor.java:624) [na:1.8.0_172]
	at java.lang.Thread.run(Thread.java:748) [na:1.8.0_172]
Caused by: org.apache.ibatis.executor.BatchExecutorException: org.sonar.db.issue.IssueMapper.insert (batch index #1) failed. Cause: java.sql.BatchUpdateException: Incorrect string value: '\xF0\xA0\x80\x8B\xF0\xA0...' for column 'message' at row 131
	at org.apache.ibatis.executor.BatchExecutor.doFlushStatements(BatchExecutor.java:127) ~[mybatis-3.2.7.jar:3.2.7]
	at org.apache.ibatis.executor.BaseExecutor.flushStatements(BaseExecutor.java:114) ~[mybatis-3.2.7.jar:3.2.7]
	at org.apache.ibatis.executor.BaseExecutor.flushStatements(BaseExecutor.java:109) ~[mybatis-3.2.7.jar:3.2.7]
	at org.apache.ibatis.executor.CachingExecutor.flushStatements(CachingExecutor.java:100) ~[mybatis-3.2.7.jar:3.2.7]
	at org.apache.ibatis.session.defaults.DefaultSqlSession.flushStatements(DefaultSqlSession.java:200) ~[mybatis-3.2.7.jar:3.2.7]
	... 17 common frames omitted
Caused by: java.sql.BatchUpdateException: Incorrect string value: '\xF0\xA0\x80\x8B\xF0\xA0...' for column 'message' at row 131
	at com.mysql.jdbc.PreparedStatement.executeBatchedInserts(PreparedStatement.java:1607) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at com.mysql.jdbc.PreparedStatement.executeBatch(PreparedStatement.java:1272) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at org.apache.commons.dbcp.DelegatingStatement.executeBatch(DelegatingStatement.java:297) ~[commons-dbcp-1.4.jar:1.4]
	at org.apache.commons.dbcp.DelegatingStatement.executeBatch(DelegatingStatement.java:297) ~[commons-dbcp-1.4.jar:1.4]
	at org.apache.ibatis.executor.BatchExecutor.doFlushStatements(BatchExecutor.java:103) ~[mybatis-3.2.7.jar:3.2.7]
	... 21 common frames omitted
Caused by: java.sql.SQLException: Incorrect string value: '\xF0\xA0\x80\x8B\xF0\xA0...' for column 'message' at row 131
	at com.mysql.jdbc.SQLError.createSQLException(SQLError.java:998) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at com.mysql.jdbc.MysqlIO.checkErrorPacket(MysqlIO.java:3835) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at com.mysql.jdbc.MysqlIO.checkErrorPacket(MysqlIO.java:3771) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at com.mysql.jdbc.MysqlIO.sendCommand(MysqlIO.java:2435) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at com.mysql.jdbc.MysqlIO.sqlQueryDirect(MysqlIO.java:2582) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at com.mysql.jdbc.ConnectionImpl.execSQL(ConnectionImpl.java:2535) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at com.mysql.jdbc.PreparedStatement.executeInternal(PreparedStatement.java:1911) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at com.mysql.jdbc.PreparedStatement.executeUpdate(PreparedStatement.java:2145) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at com.mysql.jdbc.PreparedStatement.executeUpdate(PreparedStatement.java:2081) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at com.mysql.jdbc.PreparedStatement.executeUpdate(PreparedStatement.java:2066) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	at com.mysql.jdbc.PreparedStatement.executeBatchedInserts(PreparedStatement.java:1568) ~[mysql-connector-java-5.1.35.jar:5.1.35]
	... 25 common frames omitted
2018.05.16 22:03:43 ERROR [o.s.s.c.t.CeWorkerCallableImpl] Executed task | project=jp.cocokarada:cck-common | type=REPORT | id=AWNpDFQWZIRuC0PV-51Z | submitter=admin | time=16059ms
```

