## asmcomp
native-code compiler and linker

## asmrun
native-code runtime library

## boot
bootstrap compiler

## build

## bytecomp
bytecode compiler and linker

## byterun
bytecode interpreter and runtime system

## camlp4
the Camlp4 preprocessor

## config
autoconfiguration stuff

## debugger
source-level replay debugger 

## driver
driver code for the compilers

## lex
lexer generator

## man
manpages

## ocamlbuild

## ocamldoc
documentation generator

## otherlibs
several external libraries

## parsing
syntax analysis
* asttypes.mli : Utility types for the parse tree and typed parse tree
* lexer.ml(l/i): The lexer
* location.ml(i): The location type and utilities
* longident.ml(i): The longident type (for e.g. `M.N.F(X).t`) and utilities
* parse.ml(i): Entry points for the parser
* parser.mly: The parser
* parsetree.mli: The parsetree
* pprintast.ml(i): Pretty printer for the parsetree
* printast.ml(i): Debug printer for the parsetree
* syntaxerr.ml(i): Type and printer for syntax errors

## stdlib
standard library

## tools
various utilities

## toplevel
interactive system 

## typing
typechecking

* annot.mli: Output ".annot" files
* btype.ml(i): Basic operations on core types
* cmi_format.ml(i): The format of ".cmi" files
* cmt_format.ml(i): The format of ".cmt" files
* ctype.ml(i): Operations on core types (including expansion, unification, subtyping, etc.)
* datarepr.ml(i): Compute constructor and label descriptions from type declarations, determining their representation.
* envaux.ml(i): Auxiliary operations on environments
* env.ml(i): The environment
* ident.ml(i): Identifiers (unique names)
* includeclass.ml(i): Inclusion checks on class types
* includecore.ml(i): Inclusion checks on core types
* includemod.ml(i): Inclusion checks on module types
* mtype.ml(i): Operations on module types
* oprint.ml(i): Pretty printer for outcome trees
* outcometree.mli: Results displayed at the top level
* parmatch.ml(i): Exhaustivity checks for pattern matching
* path.ml(i): Operations on paths (unique long identifiers)
* predef.ml(i): Defines the predefined types
* primitive.ml(i): Operations on primitive (external) values
* printtyped.ml(i): Debug printer for the typed tree
* printtyp.ml(i): Pretty printer for types
* stypes.ml(i): Recording and dumping (partial) type information for ".annot" files
* subst.ml(i): Path substitutions 
* typeclass.ml(i): Type-checking of classes
* typecore.ml(i): Type-checking of expressions and patterns
* typedecl.ml(i): Type-checking of declarations
* typedtreeIter.ml(i): Iterator functor for the typed tree
* typedtreeMap.ml(i): Map functor for the typed tree 
* typedtree.ml(i): The typed tree
* typemod.ml(i): Type-checking of modules
* types.ml(i): The types
* typetexp.ml(i): Type-checking of type expressions

## utils
utility libraries 

## yacc
parser generator 