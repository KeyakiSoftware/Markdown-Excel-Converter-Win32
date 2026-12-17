# Markdown Excel Converter

**Markdown と Excel を、ドロップするだけで相互に変換。**

Markdown Excel Converter は、Markdown（.md）を Excel（.xlsx）に、Excel を Markdown に変換する Windows 用の無料ツールです。Markdown の表を Excel で集計したいときや、Excel の表を README・Wiki・AI への質問に貼りたいときに、表を作り直す必要がなくなります。変換はすべてパソコンの中で行い、ファイルを外部に送りません。

[English](#english)

![ファイルをドロップして「変換」を押すだけ。Markdown と Excel をまとめて相互に変換できます](docs/images/ja-app.png)

## ダウンロード

### Microsoft Store 版（おすすめ）

<a href="https://apps.microsoft.com/detail/9PCLTBHHLM31?hl=ja-jp&gl=JP&ocid=pdpshare"><img src="https://get.microsoft.com/images/ja%20dark.svg" alt="Microsoft Store から入手" width="200"></a>

- 無料です。インストールも更新も自動で、署名の警告は出ません。

### zip 版（インストール不要）

**[最新版をダウンロード（Releases）](https://github.com/KeyakiSoftware/Markdown-Excel-Converter-Win32/releases/latest)** — `MarkdownExcelConverter_<バージョン>_x64.zip`

- 無料です。広告もありません。インストーラーはありません（zip を展開して使います）。
- このリポジトリは実行ファイルの配布用です。ソースコードは公開していません。

## 主な機能

- **向きは自動** — .md は Excel に、.xlsx は Markdown に変換します。混ざっていても、まとめて変換できます
- **見出しごとにシートを分割** — 1 枚のシートにまとめることもできます
- **数値と日付は計算に使える値に** — 「007」のような番号は、先頭の 0 を残して文字のまま入れます
- **長い文章も全体が見える** — 表のセルは折り返して表示します
- **フォントを選べます** — 変換後の Excel で使うフォントを、PC に入っているものから選べます
- **見たままの表示で Markdown に** — 桁区切り、％、和暦など、Excel の表示形式どおりに書き出します。数式は計算結果になります
- **結合セルや 2 段の見出しも読みやすく** — 各行に値を入れ、見出しは 1 行にまとめます
- **書式も引き継ぎ** — Markdown の太字・箇条書き・チェックボックス・コード・引用・リンクを Excel で見やすく表現します
- **元のファイルはそのまま** — 同じ名前のファイルがあるときは、別名で保存するか上書きするかを選べます
- **Excel がなくても変換できます**
- **ライト／ダークモード、日本語／英語に対応**

| Markdown → Excel | Excel → Markdown |
|---|---|
| ![Markdown の見出しごとにシートを分け、数値や日付は計算に使える値として書き込みます](docs/images/ja-md2xl.png) | ![Excel の表を、見たままの表示形式で Markdown に変換します](docs/images/ja-xl2md.png) |

## 動作環境

- Windows 10 バージョン 2004 以降、Windows 11（x64。ARM64 版は用意していません）
- .NET などのランタイムを別途入れる必要はありません（zip に含まれています）

## インストール（zip 版）

Microsoft Store 版は、[ストアのページ](https://apps.microsoft.com/detail/9PCLTBHHLM31?hl=ja-jp&gl=JP)からインストールするだけです。以下は zip 版の手順です。

1. [Releases](https://github.com/KeyakiSoftware/Markdown-Excel-Converter-Win32/releases/latest) から zip をダウンロードします。
2. **zip を展開する前に**、zip を右クリック →「プロパティ」→ 下の「セキュリティ: 許可する」にチェック → OK。
   （実行ファイルにデジタル署名をしていないため、これをしないと警告が出ることがあります）
3. 展開した `MarkdownExcelConverter` フォルダーを好きな場所に置き、`MarkdownExcelConverter.exe` を起動します。

> **「Windows によって PC が保護されました」と表示されたら**
> 署名のないアプリに対する Windows SmartScreen の警告です。「詳細情報」→「実行」で起動できます。
> Windows 11 の「スマート アプリ コントロール」がオンの PC では、署名のないアプリは起動できません。[Microsoft Store 版](https://apps.microsoft.com/detail/9PCLTBHHLM31?hl=ja-jp&gl=JP)をお使いください。

ダウンロードしたファイルが本物かどうかは、Releases に書いてある SHA-256 と比べて確かめられます。

```powershell
Get-FileHash .\MarkdownExcelConverter_1.1.0_x64.zip
```

## 使い方

1. 変換したいファイルをウィンドウにドロップします（フォルダーを入れると、その直下のファイルが対象になります）。
2. 必要なら、シートの分け方や保存先を選びます。
3. 「変換」を押します。できたファイルは「開く」「フォルダーを表示」から確認できます。

対応形式: `.md` `.markdown` `.txt`（UTF-8、Shift_JIS） / `.xlsx` `.xlsm`

![保存先や、同じ名前のファイルの扱いを選べます。ダークモードにも対応](docs/images/ja-options.png)

## ご注意

- Excel の画像、グラフ、色、列幅は Markdown に残りません。
- 古い形式の .xls と、パスワードの付いた Excel ファイルには対応していません。
- 表の配置が複雑な Excel ファイルでは、変換後に手直しが必要なことがあります。
- 設定画面の「Microsoft Store で評価」は Store 版向けの項目です。

## アップデートとアンインストール

Microsoft Store 版は自動で更新されます。

zip 版に自動更新はありません。新しいバージョンは [Releases](https://github.com/KeyakiSoftware/Markdown-Excel-Converter-Win32/releases) で公開します（右上の「Watch」→「Custom」→「Releases」で通知を受け取れます）。更新するときは、アプリを終了してフォルダーごと置き換えてください。

Microsoft Store 版は、Windows の「設定」→「アプリ」→「インストールされているアプリ」から削除します。zip 版をアンインストールするときは、`MarkdownExcelConverter` フォルダーを削除します。設定も消すときは `%LOCALAPPDATA%\Keyaki Software\Markdown Excel Converter` を削除してください。

## プライバシー

変換するファイルの内容やファイル名が、開発者や第三者に送られることはありません。広告、利用状況の解析、クラッシュ情報の送信も行いません。設定とエラーの記録は、お使いの PC の中にだけ保存します。

設定画面から選んだときに限り、Ko-fi のページ、Microsoft Store、メールソフトを開きます。

## 不具合の報告・お問い合わせ

- [Issues](https://github.com/KeyakiSoftware/Markdown-Excel-Converter-Win32/issues) にお寄せください。Windows とアプリのバージョン、起きたこと・再現手順を書いていただけると助かります。公開の場所なので、社外秘のファイルは添付しないでください。
- メール: keyakisoftware@gmail.com

## 開発者を支援

Markdown Excel Converter は無料です。気に入っていただけたら、[Ko-fi](https://ko-fi.com/keyaki_software) で開発を支援していただけるとうれしいです。

## 使用許諾

無料で使用できます（個人・法人、私用・業務用を問いません）。再配布には許可が必要です。詳しくは [LICENSE](LICENSE) をご覧ください。
利用しているオープンソースソフトウェアのライセンスは、設定画面の「ライセンス」で確認できます。

Microsoft、Excel は Microsoft Corporation の商標または登録商標です。本ソフトウェアは Microsoft Corporation とは関係ありません。

Copyright (c) 2026 Keyaki Software. All rights reserved.

---

<a id="english"></a>

## English

**Convert Markdown to Excel, and Excel to Markdown. Just drop your files.**

Markdown Excel Converter is a free Windows tool that converts Markdown (.md) to Excel (.xlsx) and back. Calculate with a table from a README, or paste a spreadsheet into a wiki, a pull request or an AI chat, without rebuilding the table by hand. Everything is converted on your PC, and your files are never uploaded.

![Drop your files and press Convert. Markdown and Excel files can be converted together](docs/images/en-app.png)

### Download

**Microsoft Store (recommended)** — installs and updates automatically:

<a href="https://apps.microsoft.com/detail/9PCLTBHHLM31"><img src="https://get.microsoft.com/images/en-us%20dark.svg" alt="Get it from Microsoft" width="200"></a>

**Zip version** — [latest release](https://github.com/KeyakiSoftware/Markdown-Excel-Converter-Win32/releases/latest), `MarkdownExcelConverter_<version>_x64.zip`. Free, no ads, no installer.

This repository hosts the executables only; the source code is not public.

### Features

- The direction is automatic: .md becomes Excel and .xlsx becomes Markdown. Mix them and convert many files at once
- One sheet per heading, or everything on a single sheet
- Numbers and dates are stored as real values; codes such as 007 keep their leading zeros
- Long text in table cells wraps, so all of it is visible
- Choose the font used in the Excel file
- Excel values are written the way Excel shows them, and formulas become their results
- Merged cells and two-row headers turn into readable tables
- Bold text, lists, check boxes, code, quotes and links carry over to Excel
- Original files are never changed; keep both files or overwrite when the name already exists
- Microsoft Excel is not required
- Light and dark mode; English and Japanese

| Markdown to Excel | Excel to Markdown |
|---|---|
| ![One sheet per heading, with numbers and dates stored as real values](docs/images/en-md2xl.png) | ![Excel tables become Markdown just as they look](docs/images/en-xl2md.png) |

### Requirements

Windows 10 version 2004 or later, or Windows 11 (x64; there is no ARM64 build). No runtime to install: it is included in the zip.

### Install (zip version)

1. Download the zip from [Releases](https://github.com/KeyakiSoftware/Markdown-Excel-Converter-Win32/releases/latest).
2. Before extracting it, right-click the zip → Properties → tick "Unblock" → OK (the executables are not code-signed).
3. Put the extracted `MarkdownExcelConverter` folder anywhere you like and start `MarkdownExcelConverter.exe`.

If Windows SmartScreen says "Windows protected your PC", choose "More info" → "Run anyway". With Smart App Control on (Windows 11), unsigned apps cannot run: please use the [Microsoft Store version](https://apps.microsoft.com/detail/9PCLTBHHLM31). You can check the download against the SHA-256 in the release notes with `Get-FileHash`.

### Use

Drop files onto the window (for a folder, the files directly inside it are added), choose the options you need, and press Convert. Supported files: `.md` `.markdown` `.txt` (UTF-8, Shift_JIS) and `.xlsx` `.xlsm`.

Notes: pictures, charts, colors and column widths in Excel files are not kept in Markdown. The old .xls format and password-protected workbooks are not supported. Workbooks with a complex layout may need some touch-up. "Rate on Microsoft Store" in the settings window is meant for the Store version.

### Update / uninstall

The Microsoft Store version updates automatically and is uninstalled from Windows Settings > Apps. For the zip version there are no automatic updates: watch this repository's releases. To update, close the app and replace the folder. To uninstall, delete the folder (and `%LOCALAPPDATA%\Keyaki Software\Markdown Excel Converter` to remove the settings).

### Privacy

The contents and names of your files are never sent to us or to anyone else. No ads, analytics or crash reports. Settings and an error log are stored only on your PC. The app opens the Ko-fi page, the Microsoft Store or your email app only when you choose to from the settings window.

### Support

Report problems in [Issues](https://github.com/KeyakiSoftware/Markdown-Excel-Converter-Win32/issues) (it is public, so please do not attach confidential files), or write to keyakisoftware@gmail.com. If you like the app, you can support its development on [Ko-fi](https://ko-fi.com/keyaki_software).

### License

Free to use, for personal or business use; redistribution requires permission. See [LICENSE](LICENSE). Licenses for the open source software it uses are in the settings window under Licenses.

Microsoft and Excel are trademarks of the Microsoft group of companies. This app is not affiliated with Microsoft.

Copyright (c) 2026 Keyaki Software. All rights reserved.
