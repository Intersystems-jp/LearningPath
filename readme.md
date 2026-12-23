# InterSystems Learning Path（日本語ラーニングパス）

公開サイト：https://intersystems-jp.github.io/LearningPath/

Jekyll と GitBook 風テーマ [sighingnow/jekyll-gitbook](https://github.com/sighingnow/jekyll-gitbook) で作成しています。

## ローカルでのプレビュー

Docker コンテナで Jekyll を起動して確認します（参考：https://alpha3166.github.io/blog/20190413.html ）。

イメージのビルド時も、起動のたびにテーマを GitHub から取得する際も、インターネット接続が必要です。

### 1. イメージのビルド（初回のみ）

リポジトリのルートで実行します。

```
docker build -t gh-pages .
```

### 2. 起動

リポジトリのルートで実行します。

```
docker run --rm -it -v "$PWD:/srv/src" -p 4000:4000 gh-pages
```

ブラウザで http://localhost:4000 を開いて確認します。停止は `Ctrl + C` です。

### WSL2 から Windows 側のフォルダ（`/mnt/c/...`）で起動する場合

Windows 側にクローンしたリポジトリは、WSL2 からは `/mnt/<ドライブ文字>/...` のパスで見えます。移動するときは、Windows のパスを次のルールで読み替えます。

- ドライブ文字は小文字にして `/mnt/` の後ろに置く（`C:` → `/mnt/c`）
- 区切りの `\` は `/` にする
- 例：`C:\work\LearningPath` → `/mnt/c/work/LearningPath`

`/mnt/c` 配下ではファイルの変更が検知されず、保存しても自動で再生成されないことがあります。その場合は `--force_polling` を付けて起動します。

```
cd /mnt/<ドライブ文字>/<リポジトリまでのパス>/LearningPath
docker run --rm -it -v "$PWD:/srv/src" -p 4000:4000 gh-pages \
  bundle exec jekyll serve --destination /srv/jekyll --host 0.0.0.0 --force_polling
```
