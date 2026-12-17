# reg-watch｜Azure App Service 版の作成手順

会社のPCで「最初の依頼」の枠内をまとめてコピーし、Microsoft 365 Copilot に貼り付けてください。続きの依頼はページ末尾にあります。

## すでにPythonのインストールを案内された場合

同じCopilotの会話に次の枠だけを貼り付けてください。最初からやり直す必要はありません。

```text
ここからは会社のPCにPython、pip、Azure CLIをインストールしない手順に切り替えてください。作成済みのコードは使い、未作成のファイルだけ補ってください。今後の実行例はAzureポータルのCloud Shell（Bash）用にしてください。まずCloud Shellが使えるかの確認方法と、そこにファイルを置いて4機関の収集を試す手順だけを教えてください。テストは一時作業用で、本番の定期実行はApp ServiceのWebJobsで行います。Cloud Shellが使えない場合は、利用できるデプロイ手段を確認するところで止めてください。
```

## 最初の依頼

~~~~text
reg-watch の社内向けWebアプリを開発してください。本番環境は最初から Azure App Service（Linux）を前提とします。会社のPCにはPython、pip、Azure CLIをインストールしません。本番はPCの電源を切っていても収集と閲覧ができるようにしてください。

このメッセージだけで作業を開始してください。まずステップ1の4機関だけを実装し、必要なファイルの内容と Azureポータルの Cloud Shell（Bash）での実行手順を初心者向けに日本語で示してください。ステップ2以降は次の依頼で進めます。

保存処理は読み書きの2つの関数にまとめ、Cloud Shellでのテスト用JSONからAzure Blob Storageへ切り替えやすくしてください。Windows固有のパスやタスクスケジューラに依存せず、収集とWeb表示を分けてください。Google APIは使いません。

毎朝10機関の公開情報を集め、社員がブラウザで新着を確認し、原文を開けるようにする。既存のGitHub版は変更しない。

Python、Flask、requests、BeautifulSoupを使う。収集は collector.py、取得先は sources.py、閲覧は app.py と templates/index.html にまとめる。依存パッケージは requirements.txt に記載。AI API、SQL、管理画面、診断CSV、外部通知は初版の対象外。段階ごとに必要なファイルのコードを省略せずに示し、未実施の確認項目を明記する。

## ステップ1　4機関の新着を集める

最初にCloud Shell（Bash）の利用可否と python3 --version を確認する。利用できなければ、PCへのインストールを前提にせず、使用可能なデプロイ手段を確認する。コードはブラウザからCloud Shell上で作成するか、作成済みのファイルをアップロードする。テスト環境で依存パッケージを入れる方法を案内する。作業領域が一時的な場合に備え、ソースを保存する手順も含める。

Cloud Shellで `python3 collector.py` を実行し、記事・初回検出日・最終成功日時を data/state.json に保存する。取得結果を一つの一覧に追加して重複を除く。

| 機関 | 取得方法 |
|---|---|
| 厚生労働省 | RDFに公式新着一覧の直近7日分を加える。日付の見出しを次の見出しまでの全記事に適用し、公募や審議会も含める |
| 日本銀行 | RSSに公式ニュース一覧の直近7日分を加える。年のない月日は当日以前で最も近い日とする。PDFやExcelもリンクを残す |
| 警察庁JAFIC | 新着情報と重要なお知らせを読む。日付ごとに説明見出しと全リンクを対応づける。「周知用チラシ」など短いリンクも拾い、本編・概要版の両方を表示する |
| 消費者庁 | 公益通報専用ページは全件、総合RSSは件名に「公益通報」「内部通報」「通報者保護」のいずれかを含むものを取得。RSSが壊れていても専用ページの結果を表示する |

### 共通ルール

- 巡回先は末尾の固定URLと祝日CSVに限る。タイムアウトを設け、記事本文や添付ファイルは自動取得しない。RSS 2.0・RDF・和暦・西暦に対応。相対リンクを絶対URLに直し、件名の括弧は残す。
- 同じ機関・掲載日・URLは1件にまとめる。日銀では同じURLの http と https の違いを無視する。URLの # 以下は残す。別日の再掲は別件。消費者庁の同日同件名は末尾のNEWを除いてまとめ、両方のリンクを残す。
- 初回は既存記事を登録し「初回取得」と表示。次回からは日本時間で直前の営業日より後に初めて見つけた記事を新着とする。同日再実行でも新着を消さない。祝日は内閣府の [CSV](https://www8.cao.go.jp/chosei/shukujitsu/syukujitsu.csv) を利用し、取得失敗時は前回分、なければ土日だけで判定して注記する。
- 失敗した取得先は前回データと最終成功日時を残し、「一部取得失敗」または「取得失敗」を表示。ほかの収集は続ける。対象欄が消えた場合も失敗扱い。正常な空配信や絞り込み後の0件は正常。保存は一時ファイルから置き換え、破損した既存データは上書きしない。

**動作確認**　少量のサンプルで、RSSにない記事が一覧から加わる、同じ記事が二重に出ない、短いチラシリンクを拾える、RSSが壊れてもほかの結果が残る、の4点を確認する。

## ステップ2　残り6機関を加えて1画面で表示する

金融庁・財務省・証券取引等監視委員会・法務省は末尾のRSS、個人情報保護委員会は新着一覧を使う。公正取引委員会はトップの新着を試し、Azureから取得できない場合だけ「手動確認」と公式リンクを表示する。別のPCを常時起動する運用は不要。

- Cloud ShellでFlaskのテストクライアントを使ってトップページが返ることを確認する。ブラウザでの表示確認はステップ3で行う。画面は保存済みのJSONを読むだけ。上から最終更新日時、取得できなかった機関、機関別の新着を表示。前回更新から36時間以上たったら「更新が止まっている可能性があります」と表示する。
- 「新着／すべて」、機関選択、件名検索を設ける。各記事に掲載日・件名・原文リンクを表示。1機関の表示は最新60件を目安にし、新着は全件残す。外部文字列はエスケープし、リンクは http / https だけにする。
- 「Copilot用にコピー」で選択中の機関の新着の機関名・日付・件名・URLと次の依頼文をコピーする。自動送信はしない。

> 原文を確認できた記事の変更点、対象者、期限をURL付きで整理してください。開けない場合は本文未確認としてください。

## ステップ3　Azureに配置する

PCでの実行確認は不要。Azureポータルでの設定、配置に必要なファイルと起動設定、配布手順を案内する。

1. Linux版App ServiceでFlaskを動かし、会社のEntra IDでサインインを必須にする。割り当てた利用者だけが閲覧できるようにする。
2. 本番のJSONは非公開のBlob Storageに1ファイルで保存する。マネージドIDで読み書きし、認証情報をコードに入れない。
3. Cloud Shell（Bash）からアプリのソースをZIPで配布する。ZIP直下に app.py と requirements.txt を置き、仮想環境・テストデータ・秘密情報は含めない。App Serviceのアプリ設定で SCM_DO_BUILD_DURING_DEPLOYMENT=true を有効にしてから az webapp deploy を使い、Azure側で依存関係をインストールする。対象のサブスクリプションとアプリ名を確認してからデプロイし、ブラウザで画面と認証を確認する。
4. WebJobsで同じ収集処理を毎朝6時（日本時間）に1回実行する。Always Onを有効にし、手動実行と翌朝の更新を確認する。許可していないユーザーが閲覧できないことも確認する。

## 取得先一覧

各行は「機関ID・機関名・取得方式・URL」。同じIDの取得結果は一つにまとめる。初回は mhlw、boj、jafic、caa に絞り、ステップ2で全件に切り替える。

```python
SOURCES = [
    ('fsa', '金融庁', 'rss', 'https://www.fsa.go.jp/fsaNewsListAll_rss2.xml'),
    ('mof', '財務省', 'rss', 'https://www.mof.go.jp/news.rss'),
    ('sesc', '証券取引等監視委員会', 'rss', 'https://www.fsa.go.jp/sescReportList_rss2.xml'),
    ('sesc', '証券取引等監視委員会', 'rss', 'https://www.fsa.go.jp/sescOtherList_rss2.xml'),
    ('boj', '日本銀行', 'rss', 'https://www.boj.or.jp/rss/whatsnew.xml'),
    ('boj', '日本銀行', 'boj', 'https://www.boj.or.jp/whatsnew/index.htm'),
    ('caa', '消費者庁（公益通報）', 'caa', 'https://www.caa.go.jp/policies/policy/consumer_partnerships/whisleblower_protection_system/'),
    ('caa', '消費者庁（公益通報）', 'rss', 'https://www.caa.go.jp/news.rss'),
    ('jftc', '公正取引委員会', 'jftc', 'https://www.jftc.go.jp/'),
    ('ppc', '個人情報保護委員会', 'ppc', 'https://www.ppc.go.jp/information/'),
    ('jafic', '警察庁 JAFIC', 'jafic', 'https://www.npa.go.jp/sosikihanzai/jafic/index.htm'),
    ('moj', '法務省', 'rss', 'https://www.moj.go.jp/news.xml'),
    ('moj', '法務省', 'rss', 'https://www.moj.go.jp/info.xml'),
    ('mhlw', '厚生労働省', 'rss', 'https://www.mhlw.go.jp/stf/news.rdf'),
    ('mhlw', '厚生労働省', 'mhlw', 'https://www.mhlw.go.jp/stf/new-info/'),
]
```
~~~~

## 4機関の動作確認が終わったら

```text
ステップ2を実装してください。作成済みの収集処理を使って10機関に広げ、一覧画面を作成してください。変更するファイルの全コードと確認方法を示してください。
```

## 一覧画面のコードができたら

```text
ステップ3に進んでください。会社のPCにはPythonやAzure CLIを入れず、AzureポータルとCloud Shell（Bash）を使ってください。Azure App Serviceへの配置、Entra ID認証、Blob Storageへの保存、WebJobsの定期実行を設定する手順を順番に案内してください。必要な権限と料金が発生する項目を最初に説明し、最後に認証と自動更新の確認方法を示してください。
```
