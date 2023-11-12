# ファイル読み取りの流れ

- XLSX#readFile() -> read() -> load() -> Xform呼び出し
- Xform
  - parseStream()
  - parse()：以下がXMLの階層に沿って再帰っぽく呼ばれていく
    - parseOpen()
    - parseText()
    - parseClose()
- TBW

# ファイル書き込みの流れ

- XLSX#writeFile() -> write() -> add*()
- Xform
  - prepare()
  - render()
- TBW