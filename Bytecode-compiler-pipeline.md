The Bytecode compiler translates Lambda AST to a simple stack-based bytecode to be run by the Bytecode Runtime.

It's highly instructive to observe0 the compilation stage (bytecomp/{bytegen.ml, emitcode.ml}) together with the runtime stage (byterun/interp.c), as they are closely inter-related.

The Bytecode consists of the following instructions (to be found in bytecomp/instruct.ml). Many of the instructions have shortened common variants for a certain number of arguments and for combining instructions together, allowing for better performance, since less memory needs to be read.

* Kacc/ACC: load the accumulator from a location on the stack (shortcuts exist up to ACC7).
* Kconst/CONST: a constant value. Shortcuts for numbers 1-3.
* Kpush/PUSH: push the accumulator onto the stack, decrementing the stack pointer.
  * Shortcuts exist for PUSHACC_(1-7), allowing to push and load the accumulator in one instruction.
* Kapply/APPLY: apply a function. The accumulator serves as the new PC as well as the environment.
* Kccall/C_CALL: perform a call of a C function. On the C side, shortcuts exist up to C_CALL5, whereas higher arities require another argument.