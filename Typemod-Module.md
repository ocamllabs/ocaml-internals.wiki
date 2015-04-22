The Typemod module is the entry point into the compiler's type system. It is in charge of converting untyped AST to typed AST for modules and everything they contain. The two main functions are type_interface and type_implementation.

## type_implementation
* Reset the delayed checks in the [[Typecore Module]].
* Something(?) is done with AST mapper.
* type_structure is called to type the AST.
* The resulting signature is fed to simplify_signature.
* The function now checks for the existence of a matching interface.
    * If one is found in [[Config|Config Module]].load_path, the signature is read via [[Env|Env Module]].read_signature.
    * We check that the module matches its signature via [[Includemod||Includemod Module]].compunit. 
    * We call force_delayed_checks, which also lets us know if anything is unused.
    * We save the .cmt file via [[Cmt_format|Cmt_format Module]].save_cmt.
    * We return the typed AST ([[Typedtree|Typedtree Module]].structure) and the coerced type ([[Typedtree|Typedtree Module]].module_coercion.
    * If we don't find a matching .cmi file, we call check_nongen_schemes on the typed structure and normalize the signature using normalize_signature.
    * We have no specific signature except for the simplified signature, so we feed that to [[Includemod|Includemod Module]].compunit.
    * We save the signature into a .cmi file using [[Env|Env Module]].save_signature
    * We save the .cmt file as above.
* In case we encountered an exception, we save a partial type into a .cmt file using [[Cmt_format|Cmt_format Module]].save_cmt.