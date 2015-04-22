The Typing/Predef Module handles the types for builtin types such as bools and ints. 

## build_initial_env
This function is called from the Compilation Driver via the route CompMisc.initial_env -> Env.initial_(un)safe_string. To prevent circular inclusion, the function takes an add_type and add_exception parameter, which refer to the [[Env|Env Module]].add_type and add_extension functions, respectively.