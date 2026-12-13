# AGENTS.md — concept-atlas

テキストの束（フォルダ／Webサイト）から「概念アトラス」（3D 概念マップ・一覧・年表・概念索引・全文リーダーを持つ 1 枚の HTML）を作るツール。
手本は `examples/notebook/`（`atlas.toml`・`summaries.tsv`。概念 82・関係 16・要約 445 件）。

## コマンド（リポジトリのルートで。Python 3.11 以上、`pip install -r requirements.txt` は numpy のみ）

```bash
python -m atlas fetch <URL|note:<クリエイターID>|urls.txt> --out work/<名前>/corpus   # 収集（RSS/Atom/sitemap、普通のページは同一サイト内リンクを1階層）
python -m atlas init work/<名前> --title "○○ 概念アトラス"   # atlas.toml を作る。input をテキストのフォルダに直す
python -m atlas suggest -c work/<名前>/atlas.toml             # 概念の候補
python -m atlas digest  -c work/<名前>/atlas.toml > work/<名前>/digest.tsv   # パス／タイトル／見出し／冒頭の一覧（要約用）
python -m atlas build   -c work/<名前>/atlas.toml             # dist/index.html（単体版）と dist/pub/（公開用）
```

- 作業フォルダは `work/<名前>/`（`.gitignore` 済み）。
- ローカルの入力は .md / .txt / .html を読み、サブフォルダが「分類」になる。
- ネットワークがない環境では `fetch` は失敗する。自分で本文を取得し、1 記事 1 ファイルの Markdown に次の front matter を付けて保存すると日付とリンクが反映される。

```markdown
---
title: 記事タイトル
date: 2026-10-13
url: https://example.com/post/123
---
```

## 出来上がりの基準

- 概念辞書は自分で資料を読み、**書き手自身の語彙**で作る（造語・固有のモデル名を優先、一般語は入れない）。`[[concepts]]` が空だと自動抽出（叩き台）になるので、そのままでは完成としない。規模の目安は領域 5〜8・概念 40〜90。同義語・表記ゆれ・英語は 1 概念の `pattern`（正規表現）にまとめる（例 `"DMN|デフォルトモード"`）。
- `[[relations]]` の `type` は `same`（同じ現象の別の言い方）`dev`（発展・因果）`res`（矛盾と統合）`claim`（中核の主張）`model`（統合モデル）。`nodes` は概念のラベル。
- 要約（任意・推奨）は `summaries.tsv` に `パス<TAB>1〜2 行の要約`。中立・説明的に書き、評価や感想は入れない。
- 公開記事一覧（任意）は `catalog.tsv` に `key<TAB>date<TAB>title<TAB>url<TAB>head<TAB>media`（media は YouTube ID のカンマ区切り）、設定に `[catalog] file = "catalog.tsv"  label = "note"`。
- 自己チェック: 索引タブの「データの状態」で、資料数・日付が付いた数・概念の偏り（資料数が 0 や全資料になっている概念がないか）・おかしなタイトルを確認する。

## 届け方

- Artifact ツールがある Claude: `dist/pub/index.html` をページとして公開し、`files` に `data.json` と `texts/t*.json` をすべて渡す。更新は同じ URL に（公開前にその URL の `data.json` を読む）。単体ファイルが要るなら `dist/index.html` も添付。
- それ以外: `dist/index.html` を渡す。Web に置くなら `dist/pub/` を静的ホスティングへ。
- 外部読み込みは three.js（cdn.jsdelivr.net）と Google Fonts だけ。オフラインでは 3D マップだけ表示されない。

## 境界

- `examples/notebook/corpus/`・`summaries.tsv`・`catalog.tsv` の文章は作者の著作物。他の用途に流用しない（README「ライセンス」）。

## 設定項目（atlas.toml。既定値の正本は `atlas/config.py` の `DEFAULTS`）

| キー | 意味 | 既定 |
|---|---|---|
| `title` | 画面のタイトル | 概念アトラス |
| `input` / `output` | テキストのフォルダ / 出力先（設定ファイルからの相対パス） | `.` / `dist` |
| `id_pattern` | ファイル名中の資料ID。本文で別の ID に触れると「参照」として線で結ぶ | なし |
| `primary_category` | 主な資料の分類名（年表・一覧の並び順に使う） | 最も多い分類 |
| `[[categories]]` | `prefix`（パスの先頭）→ `label`（分類名）。なければ最上位フォルダ名 | |
| `[ext_categories]` | 直下のファイルの拡張子→分類名 | |
| `html_mode` | `"text"`: .html を本文として読む / `"app"`: 単体アプリとして一覧に載せるだけ | text |
| `strip_chat` | AI との対話ログ冒頭の「了解。以下は…」を表示から除く | true |
| `summaries` | 要約ファイル | summaries.tsv |
| `[catalog]` | 公開記事一覧 `file` / `label` / `url`（`{key}` を含む URL の型） | |
| `[[themes]]` | `id` / `label` / `color`（任意） | 自動 |
| `[[concepts]]` | `label` / `theme` / `pattern` | 自動 |
| `[[relations]]` | `type` / `title` / `desc` / `src` / `nodes` | なし |
| `[title_overrides]` | パスまたは ID → タイトル | |
| `auto_concepts` / `auto_themes` | 自動抽出する概念数・領域数 | 60 / 6 |
