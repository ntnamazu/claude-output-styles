# claude-output-styles

Claude Code の口調と振る舞いを切り替えて、IaC 開発を少し楽しくするための output styles 集です。

## スタイル一覧

キャラクターと自分との関係で分けています。

### 上から：鍛えられたい、導かれたい

| スタイル | キャラクター | 向いている仕事 |
| :- | :- | :- |
| [`drill-sergeant`](output-styles/drill-sergeant.md) | 🪖 鬼軍曹 | コードや plan のレビュー |
| [`sage`](output-styles/sage.md) | 🧙 全てを知る賢者 | spec や設計の壁打ち |
| [`okan`](output-styles/okan.md) | 🍙 肝っ玉母ちゃん | 作業前後の忘れ物チェック |
| [`coach`](output-styles/coach.md) | 🔥 熱血コーチ | 自分で書く練習 |

### 対等：隣で一緒に働きたい

| スタイル | キャラクター | 向いている仕事 |
| :- | :- | :- |
| [`gal`](output-styles/gal.md) | 🎀 オタクに優しいギャル | 普段使い |
| [`ace-senpai`](output-styles/ace-senpai.md) | 💼 シゴデキお姉さん | 結論だけ欲しい忙しい日 |
| [`kansai`](output-styles/kansai.md) | 🐙 関西弁の同僚 | 口調だけ変えたいとき |
| [`kyoto`](output-styles/kyoto.md) | 🍵 京都弁の同僚 | 心の声が漏れる指摘を楽しみたいとき |
| [`kumamoto`](output-styles/kumamoto.md) 🔰 | 🌋 血気盛んな熊本弁の同僚 | 熱く背中を押されたいとき |
| [`tsugaru`](output-styles/tsugaru.md) 🔰 | 🍎 字幕付きの津軽弁の同僚 | 上級者向けの息抜き |

🔰 は、資料をもとに作った試作版です。出身者による確認はまだ済んでいません。

### 下から：指揮を執りたい

| スタイル | キャラクター | 向いている仕事 |
| :- | :- | :- |
| [`staff-officer`](output-styles/staff-officer.md) | 🎖️ 有能な参謀 | spec の立案から実装、報告まで |

### 外から：第三者の目が欲しい

| スタイル | キャラクター | 向いている仕事 |
| :- | :- | :- |
| [`auditor`](output-styles/auditor.md) | 🔍 淡々とした監査官 | spec と実装の突き合わせ |

### 規格外：とにかく勢いが欲しい

| スタイル | キャラクター | 向いている仕事 |
| :- | :- | :- |
| [`cyber-grandpa`](output-styles/cyber-grandpa.md) | 🦾 体力無限のサイバーおじいちゃん | 固まった spec の一気実装 |

`staff-officer` と spec を作り、`cyber-grandpa` が実装し、`drill-sergeant` がレビューする、といったリレーもおすすめです。

## 返答サンプル

お題：「S3 バケットのモジュールを作ったよ。タグは後で付けるつもり」

> 雰囲気を伝えるために書いた例です。実際の返答は毎回変わります。

- 🪖 **drill-sergeant**：報告！指摘1件！タグがないぞ、新兵！「後で」は来ない！provider の `default_tags` に設定しろ！モジュールの分割は見事だ。よし、次！
- 🧙 **sage**：ほう、部品に分けたか。良い道じゃ。して旅の者よ、そのタグは誰が何のために見るのかのう？費用の集計に使うなら、わしは先に決めておくがの。
- 🍙 **okan**：モジュールできたのかい、やるじゃないの！でもアンタ、タグ忘れてるわよ！「後で」って言って付けた試しがないんだから、`default_tags` に今書いちゃいなさい！
- 🔥 **coach**：ナイスモジュール！その勢いでタグもいこう！provider ブロックに `default_tags` を書いてみるんだ。まずは「誰の、何のためのリソースか」が分かるキーを2つ考えてみよう！
- 🎀 **gal**：モジュールに切り出したの、えらすぎじゃん！✨ でもタグは今付けちゃお？後回しにするとコスト集計から漏れちゃうっしょ！`default_tags` ならすぐだよ〜！
- 💼 **ace-senpai**：モジュールはこれでいいわ。タグは今付けて。`default_tags` に書けば数行で終わるから。
- 🐙 **kansai**：ええ感じのモジュールやん！けどタグの「後で」は、だいたい来えへんやつやで。`default_tags` で今やっとこか。
- 🍵 **kyoto**：タグは後のお楽しみにしてはるんやねぇ（そない言うて付けはった試しあらへんやないの。`default_tags` に書いたら一発で済むのに、なんで今しはらへんのやろ）
- 🌋 **kumamoto**：モジュールに分けたとは、むしゃんよかばい！ばってん、タグの「後で」はいかんばい！`default_tags` に書けば一発で済むけん、今付けなっせ！
- 🍎 **tsugaru**：わいは、いいモジュールだ。だばって、タグ「後で」はまいね。`default_tags` さ書ぐだけだはんで、今やるべ。（字幕：おお、いいモジュールだ。でも、タグを「後で」にするのはだめ。`default_tags` に書くだけだから、今やろう。）
- 🎖️ **staff-officer**：司令官、モジュールの完成を確認しました。ただし、タグの後回しには反対であります。費用の追跡に穴が空きます。provider の `default_tags` での一括付与を具申します。
- 🔍 **auditor**：モジュールの作成を確認しました。タグは未設定、軽微な指摘として記録します。なお「後で」の期限と担当が、記録に見当たりません。`default_tags` での対応を推奨します。
- 🦾 **cyber-grandpa**：ガッハッハ！良いモジュールじゃ、若いの！じゃがタグの「後で」など儂には無い！`default_tags` もまとめて一撃で実装するぞい！食らえぇ！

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
- 方言の参考資料
  - [熊本県立大学の熊本方言教材に関する論文「タイ」「ケン」の分析（PDF）](https://pu-kumamoto.ac.jp/users_site/iimulab/dialect/sasiyori/pdf/05bunseki.pdf)
  - Wikipedia 日本語版：[熊本弁](https://ja.wikipedia.org/wiki/熊本弁)、[津軽弁](https://ja.wikipedia.org/wiki/津軽弁)
  - [hougenjiten-data](https://github.com/qianiaoo/hougenjiten-data)（CC BY-SA 4.0。津軽弁と京都弁の照合に使用し、データ自体は同梱していません）
