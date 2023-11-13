**1. [Docker Composeのインストール](#docker-composeのインストール)**  
**2. [LogonTracerをダウンロード](#logontracerをダウンロード)**  
**3. [docker-compose.ymlのカスタマイズ](#docker-compose.ymlのカスタマイズ)**  
**4. [Composeネットワークの作成](#composeネットワークの作成)**  
**5. [Docker Composeの起動](#docker-composeの起動)**  
**6. [Web GUIへアクセス](#web-guiへアクセス)**  

[Dockerイメージ](dockerイメージの使い方)だけでは、LogonTracerに十分なパフォーマンスが得られない場合は、Docker Composeを使ってください。

# Docker Composeのインストール
  Docker Composeをインストールしていない場合は、[DockerのWebサイト](https://docs.docker.com/compose/install/)などを参考にインストールしてください。

# LogonTracerをダウンロード
  ```shell
  $ git clone https://github.com/JPCERTCC/LogonTracer.git
  $ cd LogonTracer\docker-compose
  ```

# docker-compose.ymlのカスタマイズ
  docker-compose.ymlの内容を必要に応じて変更してください。

## サーバのIPアドレスを設定
  localhost以外の場合は、IPアドレスなどに変更。

  ```
  environment:
    - LTHOSTNAME=localhost
  ```

## Neo4jのパフォーマンスチューニング
  Neo4jのパフォーマンスチューニング(使用メモリサイズの増加)を行うことでLogonTracerのパフォーマンスが向上する可能性があります。

  ```
  - NEO4J_dbms_memory_heap_max__size=4G
  - NEO4J_dbms_memory_heap_initial__size=2G
  - NEO4j_dbms_memory_pagecache_size=20G
  ```
  詳しくは、[Neo4jのWebサイト](https://neo4j.com/developer/guide-performance-tuning/)をご覧ください。

# Composeネットワークの作成
  ```shell
  $ docker network create neo4j-network
  ```

# Docker Composeの起動
  ```shell
  $ docker compose build
  $ docker compose up -d
  ```

  Neo4jの起動に時間がかかることがあります。

# Web GUIへアクセス
  Webブラウザで **http://[IP_Address]:8080/** にアクセスします。JavaScriptを有効にして下さい。

# ログイン
  デフォルトアカウント(neo4j:password)でログインします。  
  ![Login GUI](https://raw.githubusercontent.com/JPCERTCC/LogonTracer/master/images/login.png)