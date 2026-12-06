# キリン麻雀 紹介ページ(https://lichtenlab.com/kirin-mahjong/)App Store リンク更新

対象: 固定ページ「キリン麻雀」。コードエディターで以下の2箇所を差し替える。
App Store の URL: https://apps.apple.com/jp/app/id6821770212 (iOS 17 以上、2026-10-13 公開)

紹介ページへの反映状況(2026-12-06 時点の公開ページ):

- 1 / 2(日本語・English の App Store リンク): 反映済み。
- 3(本文先頭の作業メモ): 未対応。HTML コメントがページのソースに残っている。

## 1. 日本語「ダウンロード」節

置換前:

```html
<!-- wp:list-item -->
<li>App Store (iPhone): 準備中</li>
<!-- /wp:list-item -->
```

置換後:

```html
<!-- wp:list-item -->
<li>App Store (iPhone): <a rel="nofollow noopener" href="https://apps.apple.com/jp/app/id6821770212" target="_blank">キリン麻雀 – App Store</a></li>
<!-- /wp:list-item -->
```

## 2. English「Download」節

置換前:

```html
<!-- wp:list-item -->
<li>App Store (iPhone): coming soon</li>
<!-- /wp:list-item -->
```

置換後:

```html
<!-- wp:list-item -->
<li>App Store (iPhone): <a rel="nofollow noopener" href="https://apps.apple.com/jp/app/id6821770212" target="_blank">Kirin Mahjong on the App Store</a></li>
<!-- /wp:list-item -->
```

## 3. 任意: 本文先頭のメモ(HTML コメント)

本文先頭に「iOS 版の App Store 公開後は…差し替える」という作業メモが HTML コメントとして残っている。
公開ページでは表示されないが、差し替えが済んだので該当の 2 行を削除するか、コメントごと削除してよい。
