# parseOpen(node)

対応する要素ないしその全子孫要素に対し呼ばれる

- 戻り値：??
- よくあるパターン
  - （Leafで無い限り：）いま子要素の処理中 (!!this.parser === true) なら、this.parser.parseOpen()に流す
  - 子要素の処理中でない（!!this.parser === false）なら
    - （要素に属性が期待される場合：）node.nameが自身なら、**modelに属性を反映し**、trueを返す（意味？）
    - （Leafで無い限り：）node.nameが自身以外なら、子要素の処理を始める（mapを見て対応するparseOpen()を呼ぶ）

# parseText()

- 戻り値なし

# parseClose(name)

- 戻り値：自身がcloseされたらfalseを返す、それ以外はtrueを返す
- よくあるパターン
  - （子要素の存在が期待される場合：）子要素の処理中 (!!this.parser === true) なら、this.parser.parseClose()に流す
    - その返り値がfalseの場合、子要素の処理完了を意味するので、this.parserにundefinedを代入する
      - このとき、parserのmodelを抽出すると良さそう？（あまり実装見かけないが）
  - 子要素の処理中でない (!!this.parser === false) なら
    - 自身の処理終了 (name === this.tag) なら、falseを返す
      - **このとき、parserたちのmodelを取り出して上げると良い**
    - それ以外はtrueを返す（これは、子要素の処理中でないのに自身以外のtagのcloseが来たということ）