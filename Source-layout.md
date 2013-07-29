## asmcomp
## asmrun
## boot
It contains ocamlc, ocamlrun, etc for building a new ocamlc from source.
## build
## bytecomp

lambda.ml defines the lambda intermediate language.

This is the place that translates core-expression to lambda
## byterun
## camlp4
## config
## debugger
## driver
## lex
## man
## stdlib
## ocamlbuild
## ocamldoc
## otherlibs
## parsing

add key words to lexer.mll

add token to parser.mly

add new data type to parsetree.mli

and pretty print for new data type to printast.ml
## tools
## toplevel

add new flag to topmain.ml and opttopmain.ml
## typing

Location.t is dropped after type inference/checking.

includemod.ml checks subtyping relation between inferred type and declared type

type_expect in typecore.ml does the type checking

type_exp in typecore.ml does the type inference

types.ml contains representation of types and declarations

typedtree.ml and typedtree.mli define core-expression

subst.ml renames bound ident in signature

unused_var.ml is called by ???
## utils

add new flag to clflags.ml clflags.mli

## win32caml

## yacc