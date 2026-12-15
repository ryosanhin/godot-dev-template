# GDScriptコーディングスタイル

GDScriptのコーディングスタイルは基本的に https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html に従う。

## デフォルト引数

自作の関数・メソッドの定義ではデフォルト引数を使用しない。
ただし、Godotや外部ライブラリの仕様上必要な場合は例外とする。

引数はメソッドの処理内容と呼び出し側の意図を表す情報として扱う。
値を指定しないこと自体に意味がある場合も、`null`、空配列、`false` などを呼び出し側で明示する。

引数の組み合わせによって処理の意味が大きく異なる場合は、責務に応じたメソッドの分割を検討する。

## 状態を判定する公開API

外部から状態を問い合わせるための `bool` を返す公開APIは、原則としてメソッドで定義する。
内部で保持している値をそのまま返す場合も、複数の条件から判定する場合も同様とする。

判定内容に応じて、状態には `is_alive()`、所持・存在には `has_target()`、実行可否には `can_act()` のような名前を付ける。

外部から変更することを想定した設定値は、`bool` 型のプロパティとして公開してよい。

## メソッド定義時のドキュメントコメントについて

ドキュメントコメントは基本的に https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_documentation_comments.html に従う。

ドキュメントコメントは日本語で記載する。

ドキュメントコメントはメソッドの説明と引数の説明を記載する。

ドキュメントコメントの例を以下に示す。

```
## 与えられた値の和を二倍にして返す。[br]
## [param arg_a]: 対象の値。[br]
## [param arg_b]: 対象の値。
func example_method(arg_a: int, arg_b: int) -> int:
	return (arg_a + arg_b) * 2
```
