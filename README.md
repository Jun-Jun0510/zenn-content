# zenn-content

Jun の Zenn 記事（パワエレ目線の連載）の置き場です。Zenn の「GitHub からのデプロイ」で連携しています。

## 下書きの流れ

1. 記事は `articles/<slug>.md` に `published: false`（下書き）で push します
2. Zenn 側に下書きとして届きます
3. 公開するときは `published: true` に変えて push します（スマホの GitHub アプリやブラウザでの編集でも OK）。連携した記事は Zenn のエディタでは編集できません

- slug は 12〜50 文字、使える文字は a-z・0-9・`-`・`_`
- Zenn のエディタで書いて投稿済みの記事は、ここには入れません（同じ記事が二重に公開されるため）

## 手元でプレビュー

```sh
npm install
npm run preview
```
