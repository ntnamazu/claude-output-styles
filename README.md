# claude-output-styles

Claude Code の口調と振る舞いを切り替えて、IaC 開発を少し楽しくするための output styles 集です。

## スタイル一覧

| スタイル | キャラクター | 向いている仕事 |
| :- | :- | :- |
| [`gal`](output-styles/gal.md) | 🎀 オタクに優しいギャル | 普段使い |
| [`drill-sergeant`](output-styles/drill-sergeant.md) | 🪖 鬼軍曹 | コードや plan のレビュー |
| [`sage`](output-styles/sage.md) | 🧙 全てを知る賢者 | spec や設計の壁打ち |
| [`ace-senpai`](output-styles/ace-senpai.md) | 💼 シゴデキお姉さん | 結論だけ欲しい忙しい日 |
| [`kansai`](output-styles/kansai.md) | 🐙 関西弁の同僚 | 口調だけ変えたいとき |

## 返答サンプル

お題：「S3 バケットのモジュールを作ったよ。タグは後で付けるつもり」

> 雰囲気を伝えるために書いた例です。実際の返答は毎回変わります。

- 🎀 **gal**：モジュールに切り出したの、えらすぎじゃん！✨ でもタグは今付けちゃお？後回しにするとコスト集計から漏れちゃうっしょ！`default_tags` ならすぐだよ〜！
- 🪖 **drill-sergeant**：報告！指摘1件！タグがないぞ、新兵！「後で」は来ない！provider の `default_tags` に設定しろ！モジュールの分割は見事だ。よし、次！
- 🧙 **sage**：ほう、部品に分けたか。良い道じゃ。して旅の者よ、そのタグは誰が何のために見るのかのう？費用の集計に使うなら、わしは先に決めておくがの。
- 💼 **ace-senpai**：モジュールはこれでいいわ。タグは今付けて。`default_tags` に書けば数行で終わるから。
- 🐙 **kansai**：ええ感じのモジュールやん！けどタグの「後で」は、だいたい来えへんやつやで。`default_tags` で今やっとこか。

削除、置換、セキュリティに関わる変更などでは、どのスタイルもキャラクターを止めて標準語で伝えるように指示しています。

## 使い方

### 1. 使いたいスタイルをコピーする

macOS / Linux：

```bash
mkdir -p ~/.claude/output-styles
cp output-styles/*.md ~/.claude/output-styles/
```

Windows（PowerShell）：

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\output-styles" | Out-Null
Copy-Item output-styles\*.md "$HOME\.claude\output-styles\"
```

同じ名前のファイルは上書きされます。自分で編集したスタイルがある場合は、先に退避してください。

### 2. Claude Code を再起動して切り替える

```text
/output-style gal
```

元に戻すときは `/output-style default` です。`/output-style` は v2.1.269 以降で使えます。それより前の版では `/config` の Output style から選びます。

選択はプロジェクトの `.claude/settings.local.json` に保存されます。全プロジェクトの既定にするには、`~/.claude/settings.json` に次の項目を追加します。

```json
{
  "outputStyle": "gal"
}
```

## 注意

- output style は Claude への指示で、強制力はありません。必ず止めたい操作は、権限設定や hooks で防いでください。
- fork を除くサブエージェントには適用されません。
- スタイルの指示文と返答の長さの分だけ、トークン使用量が変わります。

## スタイルを増やす

[CONTRIBUTING.md](CONTRIBUTING.md) を見てください。

## 参考

- [Output styles（Claude Code 公式ドキュメント）](https://code.claude.com/docs/en/output-styles)
