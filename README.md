# Instagram Business Discovery Data Collector

Instagram Graph APIのBusiness Discovery機能を使い、指定したInstagramアカウントのプロフィール情報と投稿データを取得し、CSVとして保存するPythonスクリプトです。

取得したCSVデータは、Looker Studioで可視化することを想定しています。

---

## 概要

このプロジェクトでは、Instagram Graph APIを使用して、指定したInstagramアカウントの投稿データやプロフィール情報を取得します。

取得したデータは `result/` フォルダにCSV形式で保存されます。

主な取得データは以下です。

- アカウント名
- ユーザー名
- プロフィール画像URL
- 自己紹介文
- フォロー数
- フォロワー数
- 投稿数
- 投稿画像URL
- キャプション
- ハッシュタグ
- 投稿日時
- いいね数
- コメント数

---

## 使用技術

- Python
- requests
- pandas
- python-dotenv
- Instagram Graph API
- Looker Studio

---

## ファイル構成

INSTA-OPEN-MAIN/
├─ insta-data.py
├─ requirements.txt
├─ README.md
├─ .gitignore
├─ .env.example
└─ result/
※ .env と result/ はGitHubにはアップロードしません。
セットアップ手順
1. リポジトリをクローン
git clone <your-repository-url>
cd INSTA-OPEN-MAIN
2. 仮想環境を作成
python -m venv .venv
3. 仮想環境を有効化

Windowsの場合：

.venv\Scripts\activate

Mac / Linuxの場合：

source .venv/bin/activate
4. 必要なライブラリをインストール
pip install -r requirements.txt
環境変数の設定

このプロジェクトでは、Instagram Graph APIのアクセストークンなどを .env ファイルで管理します。

.env.example をコピーして .env を作成してください。

Windowsの場合：

copy .env.example .env

Mac / Linuxの場合：

cp .env.example .env

.env には以下の内容を設定します。

ACCESS_TOKEN=your_access_token_here
VERSION=v19.0
IG_USER_ID=your_instagram_business_account_id_here
各項目の意味
項目	内容
ACCESS_TOKEN	Instagram Graph APIを利用するためのアクセストークン
VERSION	Graph APIのバージョン
IG_USER_ID	InstagramビジネスアカウントID

※ .env には機密情報が含まれるため、GitHubにはアップロードしません。

実行方法

以下のコマンドでスクリプトを実行します。

python insta-data.py

実行すると、result/ フォルダにCSVファイルが出力されます。

出力例：

result/
├─ mr.cheesecake.tokyo-2026-05-04.csv
└─ mr.cheesecake.tokyo-profile0-2026-05-04.csv
出力されるCSVデータ

投稿データのCSVには、主に以下の項目が出力されます。

カラム名	内容
media_url	投稿画像またはメディアのURL
caption	投稿本文
hash_tags	投稿本文から抽出したハッシュタグ
timestamp	投稿日時
like_count	いいね数
comments_count	コメント数

プロフィールデータのCSVには、主に以下の項目が出力されます。

カラム名	内容
username	ユーザー名
website	WebサイトURL
name	アカウント名
profile_picture_url	プロフィール画像URL
biography	自己紹介文
follows_count	フォロー数
followers_count	フォロワー数
media_count	投稿数
Looker Studio Dashboard

取得したInstagram投稿データをCSV化し、Looker Studioで可視化しました。

可視化内容：

投稿別いいね数
投稿別コメント数
投稿日時ごとの反応
ハッシュタグ分析
プロフィール情報の確認

Dashboard URL:

https://datastudio.google.com/reporting/f0b0aa1b-511b-4297-a783-a3054172c59a

.gitignoreについて

このプロジェクトでは、以下のファイルやフォルダをGit管理対象外にしています。

.venv/
.env
.env.*
!.env.example
result/
*.csv
__pycache__/
*.pyc
除外する理由
対象	理由
.env	アクセストークンなどの機密情報を含むため
.venv/	仮想環境フォルダのため
result/	API取得結果のCSVデータ保存先のため
*.csv	出力データをGitHubに上げないため
pycache/	Pythonのキャッシュファイルのため