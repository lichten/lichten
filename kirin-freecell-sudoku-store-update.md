# キリンフリーセル / キリン数独 紹介ページ ストアリンク更新

各固定ページをコードエディターで開き、以下の箇所を差し替える。

公開状況(2026-12-06 調査):

| アプリ | Google Play | App Store |
|---|---|---|
| キリンフリーセル | 公開中 https://play.google.com/store/apps/details?id=com.lichtenlab.kirinfreecell | 公開中 https://apps.apple.com/jp/app/id6824374926(2026-11-10 公開) |
| キリン数独 | 公開中 https://play.google.com/store/apps/details?id=com.lichtenlab.kirinsudoku | 公開中 https://apps.apple.com/jp/app/id6807668677(iOS 14 以上) |

紹介ページへの反映状況(2026-12-06 時点の公開ページ):

- キリンフリーセル: Google Play のリンクは反映済み。App Store は「準備中」「coming soon」のまま → 下記 1 が未対応。
- キリン数独: ストアリンクと iOS の対応環境は反映済み。Android の `[[最小バージョン]]` / `[[minimum version]]` がプレースホルダーのまま公開されている → 下記 2-2 / 2-4 の残作業。

---

# 1. キリンフリーセル(https://lichtenlab.com/kirin-freecell/)

Google Play の「(準備中)」「(coming soon)」は削除済み。App Store が公開されたので、残りの2箇所をリンクに差し替える。

## 1-1. 日本語「ダウンロード」節

置換前:

```html
<!-- wp:list-item -->
<li>App Store (iPhone): 準備中</li>
<!-- /wp:list-item -->
```

置換後:

```html
<!-- wp:list-item -->
<li>App Store (iPhone): <a rel="nofollow noopener" href="https://apps.apple.com/jp/app/id6824374926" target="_blank">キリンフリーセル – App Store</a></li>
<!-- /wp:list-item -->
```

## 1-2. English「Download」節

置換前:

```html
<!-- wp:list-item -->
<li>App Store (iPhone): coming soon</li>
<!-- /wp:list-item -->
```

置換後:

```html
<!-- wp:list-item -->
<li>App Store (iPhone): <a rel="nofollow noopener" href="https://apps.apple.com/jp/app/id6824374926" target="_blank">Kirin FreeCell on the App Store</a></li>
<!-- /wp:list-item -->
```

## 1-3. 本文先頭の作業メモ(HTML コメント)

「ストア公開後は「準備中」「coming soon」の箇所を各ストアのリンクに差し替える。」というコメントが残っている。両ストアとも公開されたので、1-1 / 1-2 の差し替えと合わせて削除してよい。

---

# 2. キリン数独(https://lichtenlab.com/kirin-sudoku/)

Google Play と App Store の両方が公開済み。2-1 / 2-3(ストアリンク)と iOS の対応環境は公開ページに反映済み。残っているのは 2-2 / 2-4 の Android 最小バージョンのプレースホルダーのみ。

## 2-1. 日本語「ダウンロード」節

置換前:

```html
<!-- wp:list-item -->
<li>Google Play: 準備中</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>App Store: 準備中</li>
<!-- /wp:list-item -->
```

置換後:

```html
<!-- wp:list-item -->
<li>Google Play: <a rel="nofollow noopener" href="https://play.google.com/store/apps/details?id=com.lichtenlab.kirinsudoku" target="_blank">キリン数独 – Google Play</a></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>App Store (iPhone): <a rel="nofollow noopener" href="https://apps.apple.com/jp/app/id6807668677" target="_blank">キリン数独 – App Store</a></li>
<!-- /wp:list-item -->
```

「Web 版 / PC 版: 準備中」はそのまま。

## 2-2. 日本語「対応環境」節

置換前:

```html
<!-- wp:list-item -->
<li>Android [[最小バージョン]] 以上</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>iOS / macOS / Windows / Web は順次対応予定</li>
<!-- /wp:list-item -->
```

置換後(Android の最小バージョンは Play ストアの公開情報から確認できなかったため、[[最小バージョン]] を実際の値に置き換えること):

```html
<!-- wp:list-item -->
<li>Android [[最小バージョン]] 以上</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>iOS 14 以上</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>macOS / Windows / Web は順次対応予定</li>
<!-- /wp:list-item -->
```

## 2-3. English「Download」節

置換前:

```html
<!-- wp:list-item -->
<li>Google Play: [[Play Store link / badge]]</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>App Store: coming soon – Web / Desktop: coming soon</li>
<!-- /wp:list-item -->
```

置換後:

```html
<!-- wp:list-item -->
<li>Google Play: <a rel="nofollow noopener" href="https://play.google.com/store/apps/details?id=com.lichtenlab.kirinsudoku" target="_blank">Kirin Sudoku on Google Play</a></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>App Store (iPhone): <a rel="nofollow noopener" href="https://apps.apple.com/jp/app/id6807668677" target="_blank">Kirin Sudoku on the App Store</a></li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>Web / Desktop: coming soon</li>
<!-- /wp:list-item -->
```

## 2-4. English「Requirements」節

置換前:

```html
<!-- wp:list-item -->
<li>Android [[minimum version]] or later</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>iOS / macOS / Windows / Web coming soon</li>
<!-- /wp:list-item -->
```

置換後([[minimum version]] は実際の値に置き換えること):

```html
<!-- wp:list-item -->
<li>Android [[minimum version]] or later</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>iOS 14 or later</li>
<!-- /wp:list-item -->

<!-- wp:list-item -->
<li>macOS / Windows / Web coming soon</li>
<!-- /wp:list-item -->
```
