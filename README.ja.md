Here is the translated markdown chunk in Japanese:

# table-view
The Japanese README is here: [README.ja.md](README.ja.md)

Webに表示するCSVデータを表示するための簡単なテーブルビューアコンポーネントです。

## 機能
- CSVファイルのデータをテーブル形式で表示
- 列ヘッダーをクリックしてカラムでソートできる
- キーワードや日付範囲でデータをフィルタリングできる
- テーブルを分割して1度に表示する行数を制限
- テーブルの外観や動作をカスタマイズできるオプションを提供

## 使用方法
`table-view`コンポーネントを使用するには、HTMLファイルに`table-view.js`ファイルを含め、適切な属性を持つ`<table-view>`要素を作成する必要があります:

```html
<table-view src="./company2.csv" sortkey=moddate sortkey=corporateID sortdesc></table-view>
```

`src`属性は表示するCSVファイルのURLを指定します。`sortkey`属性は初期ソートキーを設定し、`sortdesc`属性は降順でソートするように設定します。

また、`TableView`コンストラクタにオプションを渡すことで、テーブルの動作をカスタマイズすることもできます:

```javascript
const opts = {
  appendHeader: () => { /* カスタムヘッダー */ },
  appendColumn: (data) => { /* カスタム列 */ },
};
const tableView = new TableView(data, opts);
```

## データ/API
`table-view`コンポーネントは以下のライブラリとAPIを使用しています:

- `stdcomp.js`: 標準UIコンポーネントの作成用
- `CSV.js`: CSVデータの解析と操作用
- `DateTime.js`: 日付と時間の処理用
- `input-date.js`: 日付入力フィールドの提供用
- `mojikiban/indexOfIgnoreZenHan.js`: 大文字小文字を区別しない文字列マッチング用

以下の README Markdown チャンクを英語から日本語に翻訳します。
規則:
- 同じMarkdownの構造、見出しレベル、リスト、セクションの順序を維持する。
- すべてのリンクとURLを正確に保持する。
- コードブロックを正確に保持する(コードは翻訳しない)。
- 文章を落とさない。
- Markdownのみ出力する。

日本語 Markdown チャンク:

## ライセンス
このプロジェクトは [MIT License](LICENSE) のもとで公開されています。
