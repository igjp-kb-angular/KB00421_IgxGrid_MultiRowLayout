# IgxGrid 複数行レイアウトを利用する方法

IgxGrid で、1 件のデータレコードを複数行にわたって表示するサンプルです。
`igx-grid` の下に `igx-column-layout` を置き、その下に列を定義します。
各列には、`rowStart`、`rowEnd`、`colStart`、`colEnd` でレイアウト上の位置を指定します。

詳しい解説は、KB 記事「[IgxGrid 複数行レイアウトを利用する方法](https://kb.jp.infragistics.com/?p=421)」を参照してください。

## ポイント

- [src/app/home/home.html](src/app/home/home.html): `igx-column-layout` の中に 7 つの列を配置しています。各列の `rowStart`、`rowEnd`、`colStart`、`colEnd` で、2 行 5 列のレイアウト内の位置を決めています。ContactTitle 列と Address 列は、複数の列にまたがっています。
- [src/app/home/home.ts](src/app/home/home.ts): 表示するデータ (顧客情報) を定義しています。

## 実行方法

Node.js と npm が必要です。以下のコマンドで実行できます。

```powershell
npm ci
npm run dev
```

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
