## Overview

```
├── asmcomp
│   ├── amd64
│   ├── arm
│   ├── i386
│   ├── power
│   └── sparc
├── asmrun
├── boot
├── build
├── bytecomp
├── byterun
├── camlp4
│   ├── boot
│   ├── build
│   ├── Camlp4
│   │   ├── Printers
│   │   └── Struct
│   │       └── Grammar
│   ├── Camlp4Filters
│   ├── Camlp4Parsers
│   ├── Camlp4Printers
│   ├── Camlp4Top
│   ├── examples
│   ├── man
│   ├── test
│   └── unmaintained
├── compilerlibs
├── config
├── debugger
├── driver
├── emacs
├── experimental
├── lex
├── man
├── ocamlbuild
├── ocamldoc
├── otherlibs
│   ├── bigarray
│   ├── dynlink
│   ├── graph
│   ├── labltk
│   ├── num
│   ├── str
│   ├── systhreads
│   ├── threads
│   ├── unix
│   ├── win32graph
│   └── win32unix
├── parsing
├── stdlib
├── testsuite
├── tools
├── toplevel
├── typing
├── utils
└── yacc
```

## Details

### [asmcomp](https://github.com/ocaml/ocaml/tree/trunk/asmcomp)
Native-code compiler and linker

### [asmrun](https://github.com/ocaml/ocaml/tree/trunk/asmrun)
Native-code runtime library

### [boot](https://github.com/ocaml/ocaml/tree/trunk/boot)
Bootstrap compiler

### [build](https://github.com/ocaml/ocaml/tree/trunk/build)

### [bytecomp](https://github.com/ocaml/ocaml/tree/trunk/bytecomp)
Bytecode compiler and linker

### [byterun](https://github.com/ocaml/ocaml/tree/trunk/byterun)
Bytecode interpreter and runtime system

### [camlp4](https://github.com/ocaml/ocaml/tree/trunk/camlp4)
The Camlp4 preprocessor

### [config](https://github.com/ocaml/ocaml/tree/trunk/config)
Autoconfiguration stuff

### [debugger](https://github.com/ocaml/ocaml/tree/trunk/debugger)
Source-level replay debugger 

### [driver](https://github.com/ocaml/ocaml/tree/trunk/driver)
Driver code for the compilers

### [lex](https://github.com/ocaml/ocaml/tree/trunk/lex)
Lexer generator

### [man](https://github.com/ocaml/ocaml/tree/trunk/man)
Man pages

### [ocamlbuild](https://github.com/ocaml/ocaml/tree/trunk/ocamlbuild)
The OCamlBuild build system

### [ocamldoc](https://github.com/ocaml/ocaml/tree/trunk/ocamldoc)
Documentation generator

### [otherlibs](https://github.com/ocaml/ocaml/tree/trunk/otherlibs)
Several external libraries

### [parsing](https://github.com/ocaml/ocaml/tree/trunk/parsing)
Syntax analysis
* [asttypes.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/asttypes.mli): Utility types for the parse tree and typed parse tree
* [lexer.mll](https://github.com/ocaml/ocaml/tree/trunk/parsing/lexer.mll) / [lexer.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/lexer.mli): The lexer
* [location.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/location.ml) / [location.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/location.mli): The location type and utilities
* [longident.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/longident.ml) / [longident.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/longident.mli): The longident type (for e.g. `M.N.F(X).t`) and utilities
* [parse.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/parse.ml) / [parse.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/parse.mli): Entry points for the parser
* [parser.mly](https://github.com/ocaml/ocaml/tree/trunk/parsing/parser.mly): The parser
* [parsetree.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/parsetree.mli): The parsetree
* [pprintast.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/pprintast.ml) / [pprintast.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/pprintast.mli): Pretty printer for the parsetree
* [printast.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/printast.ml) / [printast.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/printast.mli): Debug printer for the parsetree
* [syntaxerr.ml](https://github.com/ocaml/ocaml/tree/trunk/parsing/syntaxerr.ml) / [syntaxerr.mli](https://github.com/ocaml/ocaml/tree/trunk/parsing/syntaxerr.mli): Type and printer for syntax errors

### [stdlib](https://github.com/ocaml/ocaml/tree/trunk/stdlib)
Standard library

### [tools](https://github.com/ocaml/ocaml/tree/trunk/tools)
Various utilities

### [toplevel](https://github.com/ocaml/ocaml/tree/trunk/toplevel)
Interactive system 

### [typing](https://github.com/ocaml/ocaml/tree/trunk/typing)
Typechecking

* [annot.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/annot.mli): Output ".annot" files
* [btype.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/btype.ml) / [btype.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/btype.mli): Basic operations on core types
* [cmi_format.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/cmi_format.ml) / [cmi_format.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/cmi_format.mli): The format of ".cmi" files
* [cmt_format.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/cmt_format.ml) / [cmt_format.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/cmt_format.mli): The format of ".cmt" files
* [ctype.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/ctype.ml) / [ctype.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/ctype.mli): Operations on core types (including expansion, unification, subtyping, etc.)
* [datarepr.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/datarepr.ml) / [datarepr.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/datarepr.mli): Compute constructor and label descriptions from type declarations, determining their representation.
* [envaux.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/envaux.ml) / [envaux.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/envaux.mli): Auxiliary operations on environments
* [env.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/env.ml) / [env.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/env.mli): The environment
* [ident.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/ident.ml) / [ident.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/ident.mli): Identifiers (unique names)
* [includeclass.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/includeclass.ml) / [includeclass.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/includeclass.mli): Inclusion checks on class types
* [includecore.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/includecore.ml) / [includecore.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/includecore.mli): Inclusion checks on core types
* [includemod.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/includemod.ml) / [includemod.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/includemod.mli): Inclusion checks on module types
* [mtype.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/mtype.ml) / [mtype.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/mtype.mli): Operations on module types
* [oprint.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/oprint.ml) / [oprint.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/oprint.mli): Pretty printer for outcome trees
* [outcometree.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/outcometree.mli): Results displayed at the top level
* [parmatch.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/parmatch.ml) / [parmatch.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/parmatch.mli): Exhaustivity checks for pattern matching
* [path.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/path.ml) / [path.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/path.mli): Operations on paths (unique long identifiers)
* [predef.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/predef.ml) / [predef.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/predef.mli): Defines the predefined types
* [primitive.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/primitive.ml) / [primitive.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/primitive.mli): Operations on primitive (external) values
* [printtyped.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/printtyped.ml) / [printtyped.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/printtyped.mli): Debug printer for the typed tree
* [printtyp.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/printtyp.ml) / [printtyp.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/printtyp.mli): Pretty printer for types
* [stypes.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/stypes.ml) / [stypes.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/stypes.mli): Recording and dumping (partial) type information for ".annot" files
* [subst.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/subst.ml) / [subst.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/subst.mli): Path substitutions 
* [typeclass.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typeclass.ml) / [typeclass.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typeclass.mli): Type-checking of classes
* [typecore.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typecore.ml) / [typecore.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typecore.mli): Type-checking of expressions and patterns
* [typedecl.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typedecl.ml) / [typedecl.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typedecl.mli): Type-checking of declarations
* [typedtreeIter.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtreeIter.ml) / [typedtreeIter.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtreeIter.mli): Iterator functor for the typed tree
* [typedtreeMap.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtreeMap.ml) / [typedtreeMap.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtreeMap.mli): Map functor for the typed tree 
* [typedtree.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtree.ml) / [typedtree.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typedtree.mli): The typed tree
* [typemod.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typemod.ml) / [typemod.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typemod.mli): Type-checking of modules
* [types.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/types.ml) / [types.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/types.mli): The types
* [typetexp.ml](https://github.com/ocaml/ocaml/tree/trunk/typing/typetexp.ml) / [typetexp.mli](https://github.com/ocaml/ocaml/tree/trunk/typing/typetexp.mli): Type-checking of type expressions

### [utils](https://github.com/ocaml/ocaml/tree/trunk/utils)
Utility libraries 

### [yacc](https://github.com/ocaml/ocaml/tree/trunk/yacc)
Parser generator 
