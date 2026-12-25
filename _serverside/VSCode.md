---
title: VS Code を使用したサーバーサイドの開発
date: 2024-12-05
permalink: VSCode.html
layout: post
---
<!-- 
>オリジナル：[Developing on an InterSystems Server Using VS Code](https://learning.intersystems.com/course/view.php?id=1678)
-->

VS Code を使用した InterSystems® 製品の開発方法をご紹介します。

複数の InterSystems サーバーでの作業、クライアントサイドまたはサーバーサイドでのクラス編集、InterSystems ターミナルへのアクセスなどをご確認いただけます。

このラーニングパスは、英語のオンラインラーニングが中心です。一部日本語のビデオ・記事で補える情報も併記しています。

🧭 <a href="https://learning.intersystems.com/course/view.php?id=1678" target="_blank">Developing on an InterSystems Server Using VS Code（英語のラーニングパス）</a>

---

[1. VSCodeのインストールと設定](#sec-1)
[2. ワークスペースの設定](#sec-2)
[3. InterSystems Serverで開発する](#sec-3)
[4. あなたの知識の評価](#sec-4)

---

## 1. VSCodeのインストールと設定 {#sec-1}

VS Code のインストール方法、インターフェイスの使用方法、および VS Code を InterSystems インスタンスに接続する方法を確認できます。

ObjectScript 用エクステンションを使用することで、フルスタック・アプリケーションの作成、テスト、およびデプロイを行うことができます。

<div class="ja-content" markdown="1">

<span class="lang-tag lang-ja">日本語</span>

- 📝 <a href="https://jp.community.intersystems.com/node/482976" target="_blank">VSCodeを使ってみよう</a>

</div>

> <span class="lang-tag lang-en">英語</span>
>- 📖 （英語）<a href="https://docs.intersystems.com/components/csp/docbook/DocBook.UI.Page.cls?KEY=GVSCO_install" target="_blank">Set Up Your Development Environment to Use the InterSystems ObjectScript Extension Pack</a>
>
>- 🎬 （英語）<a href="https://learning.intersystems.com/enrol/index.php?id=1458" target="_blank">Install and Use ObjectScript Extensions for VS Code</a>
>
>- 🛠️ （英語）<a href="https://learning.intersystems.com/course/view.php?id=2552" target="_blank">Installing VS Code and Configuring InterSystems Server Connections</a>
>
>    Visual Studio Code で、最新の InterSystems 拡張機能を体験します。VS Code は、InterSystems サーバー上で開発するための推奨 IDE で、ファイル・ブラウズやターミナルなどの典型的な IDE 機能を備えた Microsoft のオープンソース製品です。この演習では、VS Code を使って InterSystems サーバーに接続する複数の方法を説明します。
{: .block-tip}

---

## 2. ワークスペースの設定 {#sec-2}

コーディングを始める前に、VS Codeでワークスペースを設定する方法を学びましょう。

<div class="ja-content" markdown="1">

<span class="lang-tag lang-ja">日本語</span>

- 📝 <a href="https://jp.community.intersystems.com/node/482976#2" target="_blank">VSCodeを使ってみよう:2、サーバへ接続する</a>

    VSCodeのワークスペース単位に接続先を切り替えたいときに便利な利用方法で、ワークスペース内に接続用ファイル（settings.json）を配置する方法です。

    {% include youtube-list.html id="ID6ImJTgJRk" list="PLzSN_5VbNaxBPaSSINLzv-CkDJy00bOSQ&index=3" %}

    ※ 22:30以降をご覧ください

- 📝 <a href="https://jp.community.intersystems.com/node/493616" target="_blank">VSCode を使ってみよう (2021年4月20日版)</a>

    サーバーサイド編集を有効化する方法です（スタジオと同じ使い勝手の利用方法でサーバー側コードを直接編集＆コンパイルができる方法です）。

</div>

> <span class="lang-tag lang-en">英語</span>
>
>- 📖 （英語）<a href="https://docs.intersystems.com/components/csp/docbook/DocBook.UI.Page.cls?KEY=GVSCO_connect" target="_blank">Configure the InterSystems VS Code Extensions</a>
>
>- 🎬 （英語）<a href="https://learning.intersystems.com/course/view.php?name=VSCodeWorkspaces" target="_blank">Configuring VS Code Workspaces for Multiple ObjectScript Connections</a>
>
>    InterSystems ObjectScript Extension Pack を使用して VS Code を構成し複数のサーバー接続をサポートする方法を説明します。
>
>    ワークスペース構成の基本を確認し、システムに必要な構成を決定してからシングルフォルダおよびマルチルートのワークスペースに関する手順に従って操作を行ってください。
>
>    このビデオでは、2 つの構成を紹介します：
>
>    - マルチルートのワークスペースと仮想フォルダを使用して、複数の InterSystems IRIS® data platform のネームスペースまたはサーバーにまたがってコードを表示しサーバー側で編集を行います。
>
>    - 複数の VS Code ワークスペース（それぞれ固有のアクティブな接続を持つ）を使用して、複数のネームスペースまたはサーバーのコードを表示しクライアント側でコードを編集します。また、単一フォルダのワークスペースでサーバー側の編集を有効にすることもできます。
>
>    > メモ：設定がユーザー／ワークスペース／フォルダのどの単位になるのかを説明しています。サーバー側編集を使う IRIS が多い環境では、マルチルートワークスペースにすると 1 つの VS Code で作業できて便利です。シングルフォルダワークスペースは、クライアント側で編集して同期する開発に向いています。
{: .block-tip}

---

## 3. InterSystems Serverで開発する {#sec-3}

クラス定義の作成、InterSystems ターミナルのオープン、クラスのインポートおよびエクスポート、デバッガの実行など、VS Code での基本的な開発タスクの実行方法を確認できます。

<div class="ja-content" markdown="1">

<span class="lang-tag lang-ja">日本語</span>

- 🎓 <a href="https://learning.intersystems.com/course/view.php?name=IRIS%20Class-JA" target="_blank">VS Code で InterSystems のクラス定義を作成する</a>

    クラス定義の構造と基本構文、および VS Code での InterSystems クラス定義の開発方法を学習します。また、プロパティ、パラメータ、メソッドなどのクラス・メンバの定義方法についても学習します（💻 演習環境を利用して操作を試すことができます）。


- 📝 <a href="https://jp.community.intersystems.com/node/482976#3" target="_blank">VSCodeを使ってみよう:3、クラス定義を作ってみる</a>

- 📝 <a href="https://jp.community.intersystems.com/node/482976#5" target="_blank">VSCodeを使ってみよう:5、デバッグの実行</a>

- 📝 <a href="https://jp.community.intersystems.com/node/489221" target="_blank">VSCode：プロセスにアタッチしてデバッグする方法</a>

    {% include youtube.html id="NBITqPlMf1M" %}

- 📝 <a href="https://jp.community.intersystems.com/node/562811" target="_blank">IRIS ターミナルへのアクセス: Visual Studio Code ユーザー向け総合ガイド</a>


</div>

> <span class="lang-tag lang-en">英語</span>
>
>- 🎬 （英語）<a href="https://learning.intersystems.com/course/view.php?name=VSCodeClasses" target="_blank">Working with Classes in VS Code for Client-Side Editing</a>
>
>- 🎬 （英語）<a href="https://learning.intersystems.com/course/view.php?name=VSCodeDebugging" target="_blank">VS Code Debugger for InterSystems ObjectScript</a>
{: .block-tip}

---

## 4. あなたの知識の評価 {#sec-4}

この最終評価で学習した内容を復習し、デジタルバッジを獲得しましょう！問題にアクセスするためには、英語のラーニングパスのチェックボックスをすべてチェックする必要があります。

> デジタルバッジはコミュニティのあなたのプロフィールページと連携できます。

> <span class="lang-tag lang-en">英語</span>
>
>- 🧭（英語）<a href="https://learning.intersystems.com/course/view.php?id=1678" target="_blank">Developing on an InterSystems Server Using VS Code</a>
{: .block-tip}
