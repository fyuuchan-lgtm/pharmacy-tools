# ヤクピタのご案内・研修動画・薬剤比較アプリ

ヤクピタのユーザーガイド、研修動画4本、Windows 11（x64）用の薬剤比較アプリ2本をご案内します。動画とアプリはファイル名をクリックまたはタップして個別にダウンロードできます。動画はパソコンやスマートフォンの MP4 対応プレーヤーで再生できます。

## [ヤクピタのユーザーガイドを開く](https://fyuuchan-lgtm.github.io/GX_handy_GE_VER2/user-guide/yakupita-user-guide.html)

ヤクピタのインストール方法や初期設定、調剤・帳票監査・充填の操作手順を説明書で確認できます。

## 研修動画

- **生成AIを、薬剤師の力に**（MUSEバージョン　3分00秒）  
  [AI-Guidance-MUSE.mp4](https://github.com/fyuuchan-lgtm/pharmacy-tools/releases/download/v2026.12.30/AI-Guidance-MUSE.mp4)
- **生成AIの安全な使い方**（ChatGPTバージョン　4分23秒）  
  [AI-Guidance-Codex.mp4](https://github.com/fyuuchan-lgtm/pharmacy-tools/releases/download/v2026.12.30/AI-Guidance-Codex.mp4)
- **病院薬剤師のための生成AI活用ガイダンス**（MUSE版をChatGPTで自動再編集　3分15秒）  
  [GenAI-Pharmacy-MUSE-GPT.mp4](https://github.com/fyuuchan-lgtm/pharmacy-tools/releases/download/v2026.12.30/GenAI-Pharmacy-MUSE-GPT.mp4)
- **OTC類似薬の一部保険外療養（医師向け研修）**（5分30秒）  
  [OTC-Similar-Medicines.mp4](https://github.com/fyuuchan-lgtm/pharmacy-tools/releases/download/v2026.12.30/OTC-Similar-Medicines.mp4)

動画は音声付きです。MP4 対応のプレーヤーで再生できます。生成AIに関する動画は自主制作の研修資料です。OTC類似薬の動画には、収録時点の施設固有の採用例が含まれます。実務では最新の制度と自施設の運用を確認してください。

## 薬剤比較アプリ

### 地域フォーミュラリ使用量比較 VER1.2

地域ごとの使用量、製品内訳、出荷状況を比較し、PDF・Excel に保存できます。

[RegionalFormularyComparison-1.2-win-x64.zip](https://github.com/fyuuchan-lgtm/pharmacy-tools/releases/download/v2026.12.30/RegionalFormularyComparison-1.2-win-x64.zip)

### 後発品選定システム 1.0.5

商品名・成分名で検索し、通年と最新3か月のデータを比較できます。

[GenericComparison-1.0.5-win-x64.zip](https://github.com/fyuuchan-lgtm/pharmacy-tools/releases/download/v2026.12.30/GenericComparison-1.0.5-win-x64.zip)

### 両アプリに共通する利用条件

各 ZIP は約134 MiB です。Python と実行に必要なファイルを同梱しています。Python の追加インストールは不要です。医薬品の公開データ本体は同梱していないため、初回起動時や公式データの確認時にはインターネット接続が必要です。

## アプリの起動方法

1. 旧版が起動している場合は終了します。ダウンロードした ZIP を右クリックし、**すべて展開**を選びます。
2. 展開したフォルダーを開き、次の実行ファイルをダブルクリックします。実行ファイルだけを移動せず、フォルダー一式を同じ場所に保ってください。
   - 地域フォーミュラリ使用量比較は `RegionalFormularyComparison\RegionalFormularyComparison.exe`
   - 後発品選定システムは `GenericComparison\GenericComparison.exe`
3. 公式データの確認が終わったら、商品名または成分名を検索します。地域フォーミュラリ使用量比較では、地域を選んで比較する品目を追加し、集計します。

詳しい手順は各フォルダーの「はじめに.txt」、同梱ソフトウェアのライセンスは `licenses` フォルダーで確認できます。

## 更新とデータの保存

設定と保存データは Windows ユーザーごとに次の場所に残ります。旧版から更新する場合は、必要なデータを事前にバックアップしてください。

- 地域フォーミュラリ使用量比較　`%LOCALAPPDATA%\RegionalFormularyComparison`
- 後発品選定システム　`%LOCALAPPDATA%\GenericComparison`

## データを読むときの注意

非公表の数量はゼロを意味しません。比較時には対象期間、地域、数量単位、データの更新日を確認してください。医薬品の採用や処方変更の最終判断は、最新の公式情報と各施設の状況を確認したうえで、医師・薬剤師などの専門職が行ってください。

**[ダウンロード一覧を開く](https://github.com/fyuuchan-lgtm/pharmacy-tools/releases/latest)**

## ファイルの整合性の確認

保存先で PowerShell を開き、次の例のファイル名をダウンロードした ZIP または MP4 に置き換えて実行します。表示されたハッシュ値を、同じリリースの [SHA256SUMS](https://github.com/fyuuchan-lgtm/pharmacy-tools/releases/download/v2026.12.30/SHA256SUMS) にある該当行と照合してください。

```powershell
Get-FileHash -Algorithm SHA256 .\RegionalFormularyComparison-1.2-win-x64.zip
```
