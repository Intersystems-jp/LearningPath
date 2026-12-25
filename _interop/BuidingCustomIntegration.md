---
title: Interoperability：カスタムコンポーネントの作成
date: 2024-12-08
permalink: BuidingCustomIntegration.html
layout: post
---
<!-- 
>オリジナル：[Building Custom Integrations](https://learning.intersystems.com/course/view.php?id=397)
-->

InterSystems ObjectScript で、Interoperability（相互運用性機能）のカスタムコンポーネントを作成し、InterSystems IRIS® data platform 製品に追加する方法を学習します。

このラーニングパスは、プロダクションで使用するカスタムビジネスサービス、プロセス、およびオペレーションを開発するソフトウェア開発者向けに設計されています。

このラーニングパスは、日本語のドキュメント・記事・ビデオを中心に構成しています。日本語がない一部のビデオやコースは、英語のものを併記しています。

<a href="https://learning.intersystems.com/course/view.php?id=397" target="_blank">🧭 Building Custom Integrations（英語のラーニングパス）</a>

📋 前提知識：InterSystems ObjectScript の使用経験があること。必要に応じて、<a href="ObjectScript.html">🧭 ObjectScript 入門</a> をご覧ください。

※ 講師付きトレーニングコースで学習することもできます👉<a href="https://www.intersystems.com/jp/system-integration-tool/" target="_blank">システム統合機能の使い方</a>

---

[1. Interoperabilityプロダクションとは](#sec-1)
[2. メッセージの作成](#sec-2)
[3. カスタムコンポーネントのデザイン](#sec-3)
[4. 次のステップ](#sec-4)

---
## 1. Interoperabilityプロダクションとは {#sec-1}

このラーニングパスで取り扱う Interoperability プロダクションの概要を確認します。

- 🛠️ <a href="https://learning.intersystems.com/course/view.php?name=Interop%20QS-JA" target="_blank">プロダクションでのデータ受信とルーティング</a>（ビデオをご覧ください）

このほかに、以下の日本語コンテンツもご活用ください。

- 🎬 InterSystems IRIS データプラットフォームのご紹介（12 分以降をご覧ください。）

    {% include youtube-list.html id="vo12UnH-c-s" list="PLzSN_5VbNaxD-r8wU4LHwLwGSzUjrffEX&index=1&t=1203s" %}

<br>

- 📝 <a href="https://jp.community.intersystems.com/node/483036" target="_blank">【はじめてのInterSystems IRIS】Interoperability（相互運用性）：動作の仕組みを知ろう</a>

- 📝 <a href="https://jp.community.intersystems.com/node/483041" target="_blank">【はじめてのInterSystems IRIS】Interoperability（相互運用性）：プロダクションとは</a>

---

## 2. メッセージの作成 {#sec-2}

続いて、プロダクション内のカスタム・コンポーネント間で使用するメッセージの構築方法を確認します。

- 🎬 <a href="https://learning.intersystems.com/course/view.php?name=Custom%20Messages-JA" target="_blank">カスタムプロダクションメッセージの作成</a>

- 📝 <a href="https://jp.community.intersystems.com/node/483131" target="_blank">【はじめてのInterSystems IRIS】Interoperability（相互運用性）：メッセージ</a>

---

## 3. カスタムコンポーネントのデザイン {#sec-3}

プロダクション向けのカスタム・ビジネス・オペレーション、ビジネス・プロセス、ビジネス・サービスを設計、構築する方法を学習します。

- 🎓 <a href="https://learning.intersystems.com/course/view.php?name=Building%20Custom%20Business%20Operations-JA" target="_blank">カスタムビジネスオペレーションの構築</a>

- 🎓 <a href="https://learning.intersystems.com/course/view.php?name=Building%20BPL%20Business%20Processes-JA" target="_blank">BPL ビジネス・プロセスの構築</a>

- 🎓 <a href="https://learning.intersystems.com/course/view.php?name=Building%20Custom%20Business%20Services-JA" target="_blank">カスタム・ビジネス・サービスの構築</a>

---

オンラインコースのほかに、以下の記事、ビデオもあります。

- 📝 <a href="https://jp.community.intersystems.com/node/483136" target="_blank">【はじめてのInterSystems IRIS】Interoperability（相互運用性）：コンポーネントの作成（ビジネス・オペレーション）</a>

- 📝 <a href="https://jp.community.intersystems.com/node/483171" target="_blank">【はじめてのInterSystems IRIS】Interoperability（相互運用性）：コンポーネントの作成（ビジネス・プロセス）</a>

    - ご参考）📝 <a href="https://jp.community.intersystems.com/node/542931" target="_blank">システム連携の自動的な流れの中にユーザからの指示を介入できる「ワークフローコンポーネント」のサンプル</a>

    - ご参考）🎬 バッチジョブ管理への応用から学ぶ ～インターオペラビリティ機能の ビジネスプロセスを理解する
    
    {% include youtube-list.html id="RUxeT4cTy4k" list="PLzSN_5VbNaxB39_H2QMMEG_EsNEFc0ASz&index=6" %}

- 📝 <a href="https://jp.community.intersystems.com/node/483186" target="_blank">【はじめてのInterSystems IRIS】Interoperability（相互運用性）：コンポーネントの作成（ビジネス・サービス）</a>

- 📝 <a href="https://jp.community.intersystems.com/node/559356" target="_blank">REST経由で情報を入力する場合の Interoperability（相互運用性機能）のサンプル</a>

## 4. 次のステップ {#sec-4}

以下のドキュメントをご参照ください。

- 📖 <a href="https://docs.intersystems.com/irislatestj/csp/docbook/Doc.View.cls?KEY=TTEP" target="_blank">プロダクションのテスト</a>

- 📖 <a href="https://docs.intersystems.com/irislatestj/csp/docbook/Doc.View.cls?KEY=PAGE_interoperability" target="_blank">相互運用プロダクション</a>