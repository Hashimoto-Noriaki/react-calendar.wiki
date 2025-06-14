event.preventDefault() は、HTMLのデフォルトの挙動（既定の動作）を止めたい時

よくある使用例
1. フォームの送信を止めたいとき
HTMLフォームは、<form onSubmit={...}> の中でボタンを押すと、デフォルトでページをリロードして送信します。
Reactなどの SPA では、これを止めたいので event.preventDefault() を使います。

```tsx
const handleSubmit = (event: FormEvent<HTMLFormElement>) => {
  event.preventDefault(); // ← ページリロードを防ぐ
  // フォームデータを処理する
}
```
2. リンク (<a>) をクリックしたときにページ遷移を止めたい
```tsx
const handleClick = (event: MouseEvent<HTMLAnchorElement>) => {
  event.preventDefault(); // ← 本来のリンク遷移を防ぐ
  // 代わりにReact Routerで画面遷移など
}
```

✅ まとめ：こんな時に使う
シチュエーション	なぜ preventDefault() が必要？
- <form> 送信	ページがリロードされてしまうから
- <a href=""> クリック	勝手に画面遷移してしまうから
- ドラッグ＆ドロップ	ブラウザがファイルを開いてしまうから

### ❗補足：event.stopPropagation() との違い
preventDefault() → ブラウザのデフォルト動作を止める

stopPropagation() → イベントの親要素への伝播（バブリング）を止める

必要なら図解付きで説明もできます！







