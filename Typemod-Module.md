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

## type_structure
* A structure is the highest level entity in an OCaml file, as specified in the [[Parsetree Module]]. Modules can contain structures, which are all the inner elements of the module.
* If we're asked to generate annotations, we save the location of every member in the structure using [[Stypes|Stypes Module]].record_phrase.
* We enter and leave a new scope for warnings using [[Typetexp|Typetexp Module]].warning_enter_scope and warning_leave_scope.
* We add to the saved types in the [[Cmt_format Module]] using get_saved_types and set_saved_types.
* For every member of the structure
    * We call [[Ctype|Ctype Module]].init_def with the current time from the [[Ident Module]]. This will be used as part of the scope limitation in the typing process.
    * We type the structure item, adding its description to the saved types in the [[Cmt_format Module]].
    * If the item is a Pstr_eval, it's a toplevel expression. We call [[Typecore||Typecore Module]].type_expression on it, returning Tstr_eval of the result.
    * A Pstr_value (value) gets its scope ([[Location|Location Module]].t) determined, and is passed on to [[Typecore|Typecore Module]].type_binding, to return a Tstr_value. We also add the signature of the value, which consists of the let-bound identifiers as looked up in the new environment.