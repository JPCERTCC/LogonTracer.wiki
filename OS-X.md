**1. [必要なパッケージのインストール](#必要なパッケージのインストール)**  
**2. [Neo4jのインストール](#neo4jのインストール)**  
**3. [LogonTracerのダウンロード](#logontracerのダウンロード)**  
**4. [Pythonモジュールのインストール](#pythonモジュールのインストール)**  
**5. [npmのインストール](#npmのインストール)**  
**6. [Neo4j driverのインストール](#neo4j-driverのインストール)**  

# 必要なパッケージのインストール
  Java 8とPython3をインストールしていない場合は、 [JDK](http://www.oracle.com/technetwork/java/javase/downloads/index.html)および[Python3](http://docs.python-guide.org/en/latest/starting/install3/osx/)をインストールしてください。

# Neo4jのインストール
[ダウンロードURL](https://neo4j.com/download/other-releases/#releases) (Neo4j Community Linux/Mac tarball)  
[Neo4jのWebサイト](https://neo4j.com/docs/operations-manual/current/installation/osx/)を参考にインストールしてください。  
## リモートでアクセスできるようにNeo4jの設定を変更
  ```shell
  $ cd [NEO4J_HOME]
  $ vi conf/neo4j.conf
  ```
以下のようなBoltプロトコルの行に、リッスンするIPアドレスを指定します。
  ```
  # Bolt connector
  dbms.connector.bolt.enabled=true
  #dbms.connector.bolt.tls_level=OPTIONAL
  #dbms.connector.bolt.listen_address=:7687 <-- ココ
  ```
以下のように変更します:
  ```
  dbms.connector.bolt.listen_address=0.0.0.0:7687 <-- ＃を削除し、":"の前に0.0.0.0を挿入してください
  ```

以下のようなHTTPプロトコルの行に、リッスンするIPアドレスを指定します。
  ```
  # HTTP Connector. There must be exactly one HTTP connector.
  dbms.connector.http.enabled=true
  #dbms.connector.http.listen_address=:7474 <-- ココ
  ```
以下のように変更します:
  ```
  dbms.connector.http.listen_address=0.0.0.0:7474 <-- ＃を削除し、":"の前に0.0.0.0を挿入してください
  ```
Neo4jを起動します。
  ```
  $ ./bin/neo4j console &
  ```
## Neo4jにログインし、Neo4jユーザーのパスワードを変更
Neo4jの起動しているIPアドレスのポート7474にWebブラウザでアクセスします。
  ```
  http://[IP_Address]:7474
  ```
デフォルトアカウント/パスワード(neo4j / neo4j)でログインすると、パスワードの変更を求めるプロンプトが表示されます。

# LogonTracerのダウンロード
  ```shell
  $ git clone https://github.com/JPCERTCC/LogonTracer.git
  ```
# Pythonモジュールのインストール
  ```shell
  $ pip3 install -r LogonTracer/requirements.txt
  ```
# npmのインストール
 npmをインストールしていない場合は、 [このページ](https://nodejs.org/en/download/package-manager/#macos)などを参考にインストールしてください。  
# Neo4j driverのインストール
  ```shell
  $ cd LogonTracer/static
  $ npm install neo4j-driver
  ```
  ```