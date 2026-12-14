# GDScriptコーディングスタイル

GDScriptのコーディングスタイルは基本的に https://docs.godotengine.org/en/stable/tutorials/scripting/gdscript/gdscript_styleguide.html に従う。

## デフォルト引数

関数・メソッドの定義ではデフォルト引数を使用しない。
この規則は定義を対象とし、Godot標準APIや外部ライブラリを呼び出す際の省略可能な引数について、一律に明示することは求めない。

引数はメソッドの処理内容と呼び出し側の意図を表す情報として扱う。
値を指定しないこと自体に意味がある場合も、`null`、空配列、`false` などを呼び出し側で明示する。

引数の組み合わせによって処理の意味が大きく異なる場合は、デフォルト引数による省略を行わず、メソッドの責務や命名の分離を検討する。

エンジンや外部ライブラリの仕様によって必要となる場合は例外とする。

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
