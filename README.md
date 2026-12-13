# Thermal SNS

Thermal Climb Studio(静岡のサウナ施設・日帰り/宿泊)の Instagram
[@thermalclimbstudio_FUJI](https://www.instagram.com/thermalclimbstudio_fuji/) を運用するためのリポジトリです。

投稿・ストーリー・DM返信・フォロワーの数字をここにまとめて、毎週・毎月のレポートと「次に何をするか」につなげます。

## フォルダの使い方

| フォルダ | 入れるもの |
|---|---|
| `media/photos/` | 投稿やストーリーに使う写真 |
| `media/videos/` | リールやストーリーに使う動画 |
| `posts/` | フィード投稿・リールの企画と記録(1投稿 = 1ファイル) |
| `stories/` | ストーリーの記録(1日 = 1ファイル) |
| `dm-replies/` | よくある質問への返信文と、DM対応のメモ |
| `analytics/` | フォロワー数・リーチなどの数字(Metricool から週1回記録) |
| `reports/weekly/` | 週次レポート |
| `reports/monthly/` | 月次レポート |
| `templates/` | 上のファイルを作るときのひな形 |

## 毎週の流れ

1. 投稿したら `templates/post.md` をコピーして `posts/` に保存する
2. ストーリーを出した日は `templates/story.md` をコピーして `stories/` に保存する
3. 週に1回、Metricool の数字を `analytics/weekly-numbers.csv` に1行足す
4. `templates/weekly-report.md` をコピーして `reports/weekly/` に週次レポートを書く
5. 「来週やること」を決めて、次の投稿企画に反映する

## 毎月の流れ

1. その月の週次レポートを読み返す
2. `templates/monthly-report.md` をコピーして `reports/monthly/` に月次レポートを書く
3. 伸びた投稿・伸びなかった投稿から、来月の方針を決める

## ファイル名のルール

日付から始めると、並べたときに時系列になります。

- 投稿:`posts/2026-12-15_冬の富士山とサウナ.md`
- ストーリー:`stories/2026-12-15.md`
- 週次レポート:`reports/weekly/2026-W51.md`
- 月次レポート:`reports/monthly/2026-12.md`

## 注意

- このリポジトリが公開(Public)の場合、中身は誰でも見られます。お客様の名前やDMの本文、公開したくない数字は入れないでください。
- GitHub は 1ファイル 100MB までです。大きな動画は Google ドライブなどに置いて、リンクだけ残すのがおすすめです。
