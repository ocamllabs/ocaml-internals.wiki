This section gives an overview of the files in the [parsing](https://github.com/ocaml/ocaml/tree/trunk/parsing) directory of the OCaml repo.

As explained in the [Source code](https://github.com/ocamllabs/ocaml-internals/wiki/Source-code) section, an `.mly` file is used to generate a parser for a specified grammar.

[`parsing/parser.mly`](https://github.com/ocaml/ocaml/blob/trunk/parsing/parser.mly) has the full specification of the grammar.

The source code is transformed into an [Abstract Syntax Tree](https://en.wikipedia.org/wiki/Abstract_syntax_tree), specifically, this one in [`parsing/parsetree.mli`](https://github.com/ocaml/ocaml/blob/trunk/parsing/parsetree.mli).

The file is well commented (if not, contribute, or edit this page!) but this is a quick rundown of the main features of the AST.


* **`constant`**: integer, character, string and float literals.
* **`attribute`**: [attributes](http://caml.inria.fr/pub/docs/manual-ocaml/extn.html#sec246) are “decorations” of the syntax tree which are mostly ignored by the type-checker but can be used by external tools and are made of an identifier and a payload (any unrecognised ones are ignored)
* **`extension`**: [extensions](http://caml.inria.fr/pub/docs/manual-ocaml/extn.html#sec248) are generic placeholders in the syntax tree - rejected by the type-checker and are intended to be “expanded” by external tools such as -ppx rewriters.
* **`payload`**: contents of an `attribute` or an `extension` - a structure, signature, type or a pattern.

Now we get into the core language expressions [incomplete].
