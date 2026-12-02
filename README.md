# RM Text Bridge — RPG Maker MV/MZ ⇄ Excel Translation Tool

**RM Text Bridge is a free, offline tool that exports all dialogue and database text from an RPG Maker MV or MZ game to an Excel (.xlsx) sheet and writes the translated sheet back into the game's `data` folder.** It is for indie developers and translators localizing RPG Maker games, and runs as a single HTML file in any browser on Windows, macOS or Linux.

**Download (free, name your own price):** [yoookurigmailcom.itch.io/rm-text-bridge](https://yoookurigmailcom.itch.io/rm-text-bridge)

[日本語](#日本語) · [中文](#中文) · [RPG terms glossary](glossary/) · [Japanese → Chinese localization service](LOCALIZATION_SERVICE.md)

![Export RPG Maker text to Excel](https://img.itch.zone/aW1nLzMyNzQwMTAwLnBuZw==/original/yxy2HP.png)

## How to use

1. **Export**: open `RM_Text_Bridge.html` in your browser, choose the game's `data` folder and download the .xlsx.
2. **Translate**: fill in the Translation column in Excel, Google Sheets, LibreOffice, memoQ or Trados. Leave the Key column as it is. A line break in a cell is a line break in the message window.
3. **Import**: load the same `data` folder, then choose the translated sheet. A zip with the updated `data` folder downloads. Back up your original folder before you replace it.

![Screenshot 1](https://img.itch.zone/aW1hZ2UvNTQzMzI3OC8zMjc0MDEwNS5wbmc=/original/DdHMR%2F.png)
![Screenshot 2](https://img.itch.zone/aW1hZ2UvNTQzMzI3OC8zMjc0MDEwNy5wbmc=/original/4Wppi%2B.png)
![Screenshot 3](https://img.itch.zone/aW1hZ2UvNTQzMzI3OC8zMjc0MDEwNi5wbmc=/original/aZh%2BJI.png)

## What it exports

Show Text (with MZ speaker names), choices, scrolling text, name / nickname / profile changes, map display names, database names and descriptions (actors, classes, skills, items, weapons, armors, enemies, states), common events, troop events and system terms.

Not included: plugin commands and parameters, script calls, text inside images.

Nothing is uploaded anywhere. Identical lines can be merged into one row, empty rows are skipped, and if the game's original text has changed since export, that row is skipped and listed in `warnings.txt`.

## FAQ

- **Can I translate an RPG Maker MZ game with Excel?** Yes. Export to .xlsx, fill the Translation column, then import. Google Sheets and LibreOffice also work.
- **Does it work with RPG Maker MV?** Yes, MV and MZ. VX Ace and older are not supported.
- **Does it keep control codes like `\V[1]` or `\C[2]`?** They stay in the cell as text. Keep them in your translation and they work in game.
- **Does it translate automatically?** No. It moves text in and out. You can paste DeepL or ChatGPT drafts into the sheet.
- **Is my game uploaded anywhere?** No. Everything runs offline in your browser.
- **What text is not included?** Plugin commands and parameters, script calls, and text inside images.
- **Can it make a Japanese → Chinese version?** Yes. I also offer [Japanese → Simplified / Traditional Chinese localization](LOCALIZATION_SERVICE.md) for RPG Maker games.
- **Is it free?** Yes, name your own price on itch.io. A Pro version with plugin text and auto line wrap is planned.
- **Where is the source code?** This repository holds documentation and free resources only. The tool is downloaded from itch.io.

---

## 日本語

**RM Text Bridge は、RPGツクールMV/MZ のゲーム内テキスト（会話・データベース）を Excel（.xlsx）に書き出し、翻訳したシートをゲームの `data` フォルダへ書き戻す無料ツールです。** ブラウザだけで動く HTML ファイル1つで、オフラインで使えます（Windows / macOS / Linux）。

- ダウンロード（無料）：https://yoookurigmailcom.itch.io/rm-text-bridge
- 使い方：①`data` フォルダを選んで .xlsx を書き出す → ②Translation 列に訳文を入力 → ③同じ `data` フォルダと訳したシートを読み込み、更新済み `data` フォルダを zip でダウンロード
- 対象：文章の表示（MZ の名前欄含む）、選択肢、スクロール文章、名前・二つ名・プロフィール変更、マップ表示名、データベースの名前と説明、コモンイベント、敵グループのイベント、用語
- 対象外：プラグインコマンド・パラメータ、スクリプト、画像内の文字
- `\V[1]` などの制御文字はセルにそのまま残ります

日本語ゲームの中国語（簡体字・繁体字）ローカライズも承っています → [ローカライズのご依頼](LOCALIZATION_SERVICE.md#日本語)

## 中文

**RM Text Bridge 是一款免费离线工具，可以把 RPG Maker MV/MZ 游戏里的对话和数据库文本导出成 Excel（.xlsx），翻译后再写回游戏的 `data` 文件夹。** 只是一个 HTML 文件，用浏览器打开即可，支持 Windows / macOS / Linux。

- 下载（免费）：https://yoookurigmailcom.itch.io/rm-text-bridge
- 用法：①选择 `data` 文件夹导出 .xlsx → ②在 Translation 列填写译文 → ③载入同一个 `data` 文件夹和译好的表格，下载更新后的 `data` 文件夹（zip）
- 导出范围：显示文章（含 MZ 名字框）、选项、滚动文章、名字/称号/简介变更、地图显示名、数据库名称与说明、公共事件、敌群事件、系统用语
- 不包含：插件指令与参数、脚本、图片里的文字
- `\V[1]` 等控制符会原样保留在单元格中

承接日文游戏的简体/繁体中文本地化 → [本地化服务](LOCALIZATION_SERVICE.md#中文)

---

## About

Made by **kinoko**: RPG Maker tools, pixel game assets, and Japanese → Chinese game localization.

- itch.io: https://yoookurigmailcom.itch.io
- Contact: yoookuri@gmail.com

AI disclosure: the tool's code and this documentation were written with AI assistance and tested and edited by me.

RPG Maker is a trademark of Gotcha Gotcha Games Inc. This project is not affiliated with or endorsed by them.
