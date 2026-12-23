---
title: Node.js アプリケーションと InterSystems 製品の接続
date: 2024-12-13
permalink: NodeApptoISCProducts.html
layout: post
---
<!-- 
> オリジナル：　https://learning.intersystems.com/course/view.php?id=1108
-->
ODBC または InterSystems IRIS® データプラットフォームのNative API を使用して、Node.js アプリケーションを InterSystems® 製品およびテクノロジーに接続できます。

日本語のオンラインラーニング：<a href="https://learning.intersystems.com/course/view.php?name=Node.js%20Experience-JA" target="_blank">🧭 Node.js アプリケーションを InterSystems 製品に接続する</a>

[1. はじめに](#sec-1)

[2. ODBCを使用した InterSystems IRISへのアクセス](#sec-2)

[3. Native SDKの低遅延機能を利用する](#sec-3)

---

## 1. はじめに {#sec-1}
Node.js の概要と、InterSystems ODBC ドライバ、および Node.js のネイティブ API について紹介します。

- ビデオ（英語／日本語字幕あり）Node.js Overview

 {% include youtube.html id="C3SXA5y35E4" %} 
<br>
- <a href="https://docs.intersystems.com/irislatestj/csp/docbook/DocBook.UI.Page.cls?KEY=BNETODBC_intro" target="_blank">ドキュメント：インターシステムズ・データベースへの ODBC 接続

- <a href="https://docs.intersystems.com/irislatestj/csp/docbook/DocBook.UI.Page.cls?KEY=BJSNAT_intro" target="_blank">ドキュメント：Native SDK for Node.js の概要</a>

## 2. ODBCを使用した InterSystems IRISへのアクセス {#sec-2}

ODBC ドライバを使用して、Node.js アプリケーションから InterSystems IRIS® データベースにアクセスします。

- <a href="https://docs.intersystems.com/irislatestj/csp/docbook/DocBook.UI.Page.cls?KEY=BNETODBC_support#BNETODBC_support_nodeodbc" target="_blank">ドキュメント：Node.js リレーショナル・アクセスのサポート

## 3. Native SDKの低遅延機能を利用する {#sec-3}

Native API を使用して、Node.js アプリケーションから InterSystems IRIS グローバルにアクセスし、InterSystems ObjectScript クラスのメソッドとルーチンを呼び出します。

- <a href="https://learning.intersystems.com/course/view.php?id=2597" target="_blank">体験環境付き演習（英語のみ）：Stock Trading with Node.js</a>

