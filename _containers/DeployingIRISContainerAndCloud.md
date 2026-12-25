---
title: コンテナとクラウドへの展開
date: 2024-12-01
permalink: DeployingIRISContainerAndCloud.html
layout: post
---
<!-- 
>オリジナル：[Deploying InterSystems IRIS in Containers and the Cloud](https://learning.intersystems.com/enrol/index.php?id=2141)-->

スケーラブルなデプロイ戦略を使用して、あらゆる InterSystems IRIS® data platform の実装に信頼性を追加できます。

このラーニングパスでは、InterSystems IRIS のクラウドおよびコンテナベースのデプロイを作成する方法を確認します。

まず、ご自身のシステム要件とデプロイ仕様の概要を整理します。次に、デプロイの例を確認し、実際に試しながら、システムに最適なアプローチを判断します。

このラーニングパスは、英語のオンラインラーニングが中心です。一部日本語のビデオ・記事で補える情報も併記しています。

🧭 <a href="https://learning.intersystems.com/course/view.php?id=2141" target="_blank">Deploying InterSystems IRIS in Containers and the Cloud（英語のラーニングパス）</a>

---

[1. システム要件とデプロイ仕様の定義](#sec-1)
[2. クラウドとコンテナのデプロイオプション](#sec-2)
[3. スケーリングと自動化のためのコンテナ利用](#sec-3)
[4. InterSystems Kubernetes Operator によるデプロイ](#sec-4)

---
## 1. システム要件とデプロイ仕様の定義 {#sec-1}

クラウドまたはコンテナへの InterSystems IRIS のデプロイの準備として、システムとデプロイに必要な内容を決定します。

### システム要件
InterSystems IRIS の新規デプロイを開始する際には、システム要件の詳細な説明を作成します。次の内容を含めます。

- システム・ユーザーの数と開発者や管理者などの役割
- 接続する外部システムの数
- 想定されるデータベース・サイズとデータ・フロー量
- サーバーの可用性ニーズ

### デプロイ仕様
次に、いくつかの重要な技術的質問に答えながら、デプロイ仕様を作成します。

- 何台のインスタンスが必要で、どこにデプロイしますか？
- 各インスタンスに必要なデータベースと機能は何ですか？
- どの程度までデプロイを自動化しますか？
- 将来のアップデートをどのように計画しますか？
- インストールで使用するサードパーティ製ソフトウェアは何ですか？
- 実装ではシャーディングを使用しますか？
- 実装ではミラーリングを使用しますか？

> <span class="lang-tag lang-en">英語</span>
>
>- 📊 （英語）<a href="https://learning.intersystems.com/mod/page/view.php?id=13225" target="_blank">Job Aid: Define system requirements and deployment specifications</a>（この節の原典）
{: .block-tip}
---
## 2. クラウドとコンテナのデプロイオプション {#sec-2}

InterSystems IRIS をコンテナやクラウドにデプロイするための戦略をご紹介します。

<div class="ja-content" markdown="1">

<span class="lang-tag lang-ja">日本語</span>

- 🎬 Docker コンテナ版 InterSystems IRIS data platform の勧め

    {% include youtube-list.html id="yY8BLUYp5IA" list="PLzSN_5VbNaxAUiQkx5d22TX0zjx4Mmqhb&index=1" %}

- 🎬 Kubernetes での IRIS の運用とそれを支える仕組み

    {% include youtube-list.html id="yKX8wB9d2cs" list="PLzSN_5VbNaxC2mfu1cYvn9pfbJRs7xtkk&index=1" %}

</div>

> <span class="lang-tag lang-en">英語</span>
>
>- 🎬 （英語）<a href="https://learning.intersystems.com/course/view.php?name=ContainerTools" target="_blank">Tools for Running and Deploying InterSystems Containers</a>
>
>    InterSystems IRIS® data platform で利用可能なデプロイ・ツールについて学ぶことで、ニーズに合ったコンテナ・ベースのシステムを設計することができます。
>
>    このビデオでは
>    - コンテナと Docker の基本を確認します。
>    - InterSystems IRIS 組み込みの 2 つのデプロイ機能、永続的な %SYS と構成のマージについて学びます。
>    - デプロイ・プラットフォームの利点を紹介します（InterSystems Kubernetes Operator）
>
>    > ビデオの説明には InterSystems Cloud Manager も含まれますが、バージョン 2023.3 以降は非推奨（deprecated）です。
>
>- 🎬 （英語）<a href="https://learning.intersystems.com/course/view.php?name=Distributed%20Deployments" target="_blank">Using Distributed Deployments to Improve Scalability, Compliance, and Availability</a>
{: .block-tip}

---
## 3. スケーリングと自動化のためのコンテナ利用 {#sec-3}

<div class="ja-content" markdown="1">

<span class="lang-tag lang-ja">日本語</span>

- Dockerを使用して InterSystems IRIS Community Edition を動かす

    📝 <a href="https://jp.community.intersystems.com/node/545786" target="_blank">InterSystemsコンテナレジストリの使い方とコンテナ開始までの流れ（解説ビデオ付き）</a>

    {% include youtube-list.html id="HEGWVP0PIfI" list="PLzSN_5VbNaxAUiQkx5d22TX0zjx4Mmqhb&index=2" %}

</div>

> <span class="lang-tag lang-en">英語</span>
>
>- 🎬 （英語）<a href="https://learning.intersystems.com/enrol/index.php?id=888" target="_blank">Docker Containers and InterSystems IRIS</a>
>
>    このビデオシリーズでは、Docker コンテナとその用途を紹介し、InterSystems IRIS® data platform と組み合わせた場合にいかに効果的であるかを紹介しています。
>
>    また、コンテナが継続的インテグレーション、継続的デプロイ（CICD）アプローチにどのように適合するかもご理解いただけます。
>
>- 🎬 （英語）<a href="https://learning.intersystems.com/enrol/index.php?id=1762" target="_blank">Run InterSystems IRIS Community Edition Using Docker</a>
>
>- 🛠️ （英語）<a href="https://learning.intersystems.com/course/view.php?id=2170" target="_blank">Deploying and Customizing InterSystems IRIS Containers</a>
>
>- 🎬 （英語）<a href="https://learning.intersystems.com/course/view.php?id=1624" target="_blank">Automating the Configuration of InterSystems IRIS Instances</a>
>
>    CPF マージ機能により、InterSystems IRIS® data platform インスタンスの最終的な状態を簡単かつ宣言的な方法で定義することができます。
>
>    このビデオでは、CPF マージを利用したクラウドネイティブで GitOps のようなコンフィギュレーション操作についてご説明します。
>
>- 📝 <a href="https://github.com/intersystems-community/configuration-merge-file-2020.4" target="_blank">サンプルコード</a>：コンテナ化されたデプロイ用の構成ファイルの使用方法の例がいくつか含まれています。
>
>    - Docker-compose ファイル
>    - CPFマージファイル (CPF)
>    - 永続的な %SYS
>    - グローバル バッファ、ルーチン バッファ、Syslogのエラーログエントリ数、gmheap、locksiz（ロックテーブルサイズ）の自動構成
>    - SQL用設定の自動構成
>    - ネームスペースとデータベースの自動構成
>    - ミラーリングされたデータベースとアービターの自動構成
>    - シャードアーキテクチャの自動構成
{: .block-tip}

---
## 4. InterSystems Kubernetes Operator によるデプロイ {#sec-4}

Kubernetes は、コンテナのデプロイ、スケーリング、および管理を自動化するためのオーケストレーション・エンジンです。

InterSystems Kubernetes Operator が InterSystems 固有の機能をどのように追加しているのかを確認し、クラスターをデプロイする演習（英語）に挑戦してください。

<div class="ja-content" markdown="1">

<span class="lang-tag lang-ja">日本語</span>

- 🎬 オープンソースだけで IRIS on Kubernetes を動かそう

    {% include youtube-list.html id="zMhPuBFl6l4" list="PLzSN_5VbNaxC2mfu1cYvn9pfbJRs7xtkk&index=2" %}

</div>

> <span class="lang-tag lang-en">英語</span>
>
>- 🎬 （英語）<a href="https://learning.intersystems.com/enrol/index.php?id=1753" target="_blank">Kubernetes Overview</a>
>
>    Kubernetes は、複数のホストにまたがるコンテナのデプロイを管理（オーケストレーション）するオープンソースのプラットフォームです。
>
>    InterSystems Kubernetes Operator を使うと、InterSystems IRIS アプリケーションのデプロイで Kubernetes の利点を活用できます。
>
>- 🎬 （英語）<a href="https://learning.intersystems.com/course/view.php?name=Deploying%20%26%20Upgrading%20IRIS%20with%20Kubernetes%20Operator" target="_blank">Deploying and Upgrading InterSystems IRIS with the InterSystems Kubernetes Operator</a>
>
>    InterSystems Kubernetes Operator を使って Kubernetes クラスターを拡張する方法と、InterSystems IRIS® data platform インスタンスをデプロイ、アップグレード、拡張する方法をご覧ください。
>
>- 🛠️ （英語）<a href="https://learning.intersystems.com/course/view.php?name=KubernetesExercise" target="_blank">Achieving High Availability with InterSystems IRIS and Kubernetes</a>
>
>    Kubernetes を InterSystems IRIS® data platform と組み合わせて、デプロイで高可用性を実現する方法をご紹介します。
>
>    この演習では、クラスターをデプロイし、障害シナリオをシミュレートして、Kubernetes がデータ損失とダウンタイムを防ぐ方法を学びます。
{: .block-tip}
