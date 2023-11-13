# parseOpen(node)

- 戻り値：??
- よくあるパターン
  - node.nameが自身なら、modelに属性を反映し、trueを返す（意味？）
  - node.nameが自身以外なら、mapを見てparserがあればそれのparseOpen()を呼ぶ

# parseText()

- 戻り値なし

# parseClose(name)

- 戻り値：falseなら、parse()がmodelを返して終了
- よくあるパターン
  - parserありで呼ばれた場合、そいつのparseClose()を呼んで、falseが変えればundefinedを代入（意味？）
  - それ以外
    - nameが自身なら、parserのmodelを抽出し、falseを返す