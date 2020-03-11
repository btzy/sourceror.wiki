Wasmgen is a WebAssembly binary encoder.  It is best to illustrate with a simple example:

```rust
use wasmgen::*;
let mut module = WasmModule::new_builder().build();
let functype = FuncType::new(Box::new([]), Box::new([ValType::I32]));
let (_type_idx, func_idx) = module.register_func(&functype);
let mut code_builder = CodeBuilder::new(functype);
{
    let (_locals_builder, expr_builder) = code_builder.split();
    expr_builder.i32_const(42); // put 42 onto the stack
    expr_builder.end(); // return
}
module.commit_func(func_idx, code_builder);
module.export_func(func_idx, "main".to_string());
let mut receiver = std::vec::Vec::<u8>::new();
module.wasm_serialize(&mut receiver);
return receiver.into_boxed_slice();
```

The code above creates a WebAssembly binary that contains a single function that takes in zero parameters and returns one `i32` value, which is always 42 in this case.

It should be able to encode all things expressible in WebAssembly, including tables, memories, imports, globals, etc.