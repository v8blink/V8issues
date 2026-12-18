# Chromium Issue 544787343

V8 evaluated the same JavaScript source twice in its read–eval–print loop (REPL). The first evaluation decremented `repl_v1` from 0 to −1. The second triggered a debug assertion during numeric conversion. The interpreter trace and the V8 source show that both evaluations used the same load instruction with the same operands. On the second evaluation, however, the current lexical environment led to a newly created script context, while the binding for the name still lived in the script context that first declared it. The analysis in this post is based on trace data collected during a single debugging session on Windows x64. The V8 source used for that session was based on commit `77663b3a043`. [Execution trace](./trace.log)

Generating this `trace.log` required changes to the V8 source and the `--trace-ignition` flag. [the patch](./v8-repl-context-trace.patch).
```text
//payload
function fun_test(fun_args) {
    %RuntimeEvaluateREPL(`
let repl_v1 = 0;
for (let [m, n] = (() => {
  for (let i5 = Date; i5; i5--) {
    repl_v1--;
    eval("");
  }
  return [0, 1];
})(); n;) {
  n--;
}
`);
    fun_args();
}
fun_test(fun_test);
```

## 1. Tracing the decrement back to the variable load

### The value passed to each decrement

The debug assertion provides a starting point for tracing the failure. Lines 6266–6267 report a failed type check at `objects.cc:363`. The call stack shows that Ignition’s decrement handler entered `Runtime_ToNumeric`, and the assertion fired in `Object::ConvertToNumeric`. Earlier in the trace, lines 6238–6239 show the decrement instruction and its input. The accumulator already held `the_hole_value`, an internal sentinel that V8 uses to mark the state of a slot. This sentinel is distinct from `undefined` and is invisible to JavaScript code. [Decrement instruction and accumulator, lines 6238–6239](./trace.log#L6238) · [Assertion and call stack, lines 6266–6283](./trace.log#L6266)

The table compares the two executions at the same bytecode.

| Observation | First REPL evaluation | Second REPL evaluation |
|---|---|---|
| Bytecode listing, offset 72 | `LdaLookupContextSlot [4:"repl_v1"], [2], [4]`, [line 264](./trace.log#L264) | Same instruction and operands, [line 5014](./trace.log#L5014) |
| Load instruction during execution | [Line 1358](./trace.log#L1358) | [Line 6214](./trace.log#L6214) |
| Four links out from the current context | `slot[2]` of `0x38801025d45` holds a `ContextCell` containing 0, [lines 1370–1371](./trace.log#L1370) | `slot[2]` of `0x3880102605d` holds `the_hole_value`, [lines 6226–6227](./trace.log#L6226) |
| Next instruction, offset 76 | `Dec` receives 0, [lines 1380–1381](./trace.log#L1380) | `Dec` receives `the_hole_value`, [lines 6238–6239](./trace.log#L6238) |

The `LdaLookupContextSlot`’s three operands are the constant-pool index of the name, the target slot index in that context, and the context depth, in that order. The final `[4]` tells the interpreter to start at the current context, at depth 0, and follow four `previous` links outward. The bytecode thus locates `repl_v1` relative to the current context. On each execution, the interpreter starts from the context that is current at that moment, follows the four links, and reads `slot[2]` of the context it reaches. Even with the same depth and slot index, the value being read depends on the starting context and the chain leading out from it.

The trace records the chain immediately before each load. In each snapshot, `depth=0` identifies the starting context, `depth=4` identifies the context reached after following four `previous` links, and the `slot[2]` line immediately below it shows the slot’s contents. On the first load, `depth=4` is the script context that first declared `repl_v1`, and the slot holds the `repl_v1` with the value `0`. On the second load, the same depth leads to the script context created for the new evaluation. Its slot at the same index still holds `the_hole_value`.

#### On the first load, the previous chain reaches the environment of the original declaration

The following trace excerpt from the load instruction through to the input of the next decrement instruction. `BEFORE` means the snapshot was taken before the `LdaLookupContextSlot` executed. [Trace, lines 1358–1381](./trace.log#L1358)

```text
 -> 0x33b01000378 @   72 : 2c 04 02 04       LdaLookupContextSlot [4:"repl_v1"], [2], [4]
  [repl-context] BEFORE script_id=4 function=0x3880104b17d bytecode_offset=72 : 2c 04 02 04       LdaLookupContextSlot [4:"repl_v1"], [2], [4]
    current previous-chain:
      depth=0 context=0x3880104b1c1 [BlockContext] previous=0x03880104b1ad <BlockContext[3]>
        slot[2] name=0x038801025b55 <String[2]: #i5> raw=0x038801011905 <JSFunction Date (sfi = 00000388003B0935)>
      depth=1 context=0x3880104b1ad [BlockContext] previous=0x03880104b199 <FunctionContext[3]>
        slot[2] name=0x038801025b55 <String[2]: #i5> raw=0x038801011905 <JSFunction Date (sfi = 00000388003B0935)>
      depth=2 context=0x3880104b199 [FunctionContext] previous=0x03880104b165 <BlockContext[4]>
        extension=0x038800000011 <undefined>
      depth=3 context=0x3880104b165 [BlockContext] previous=0x038801025d45 <ScriptContext[3]>
        slot[2] name=0x038800003425 <String[1]: #m> raw=0x03880002fffd <the_hole_value>
        slot[3] name=0x038800003435 <String[1]: #n> raw=0x03880002fffd <the_hole_value>
      depth=4 context=0x38801025d45 [ScriptContext] previous=0x03880100c5b9 <NativeContext[308]>
        slot[2] name=0x038801025b41 <String[7]: #repl_v1> raw=0x03880104b14d <ContextCell[const=0]>
      depth=5 context=0x3880100c5b9 [NativeContext] previous=0
      chain-end=0
    native=0x3880100c5b9 ScriptContextTable=0x3880101d099 (table entries, not previous-chain edges):
      table[0] context=0x3880101d1fd [ScriptContext] previous=0x03880100c5b9 <NativeContext[308]>
        slot[2] name=0x0388000056a9 <String[4]: #this> raw=0x03880100c559 <JSGlobalProxy>
      table[1] context=0x38801025d45 [ScriptContext] previous=0x03880100c5b9 <NativeContext[308]>
        slot[2] name=0x038801025b41 <String[7]: #repl_v1> raw=0x03880104b14d <ContextCell[const=0]>
  [/repl-context]
 -> 0x33b0100037c @   76 : 5c 03             Dec FBV[3]
      [ accumulator -> 0 ]
```

The `depth=4` line gives the context address, and the `slot[2]` line immediately below it gives the contents of that context’s slot. The address `0x38801025d45` matches the context in `table[1]`. Both `raw` fields point to the `ContextCell` at `0x03880104b14d`. The label `const=0` describes the cell’s internal state and value at that moment. The declaration in the JavaScript source remains `let`. The separate `accumulator -> 0` line after the snapshot shows the result of the load. The first decrement received the number 0.

#### On the second load, the previous chain reaches the new evaluation’s context

[Trace, lines 6214–6239](./trace.log#L6214)

```text
 -> 0x33b01000650 @   72 : 2c 04 02 04       LdaLookupContextSlot [4:"repl_v1"], [2], [4]
  [repl-context] BEFORE script_id=6 function=0x3880104c0e5 bytecode_offset=72 : 2c 04 02 04       LdaLookupContextSlot [4:"repl_v1"], [2], [4]
    current previous-chain:
      depth=0 context=0x3880104c129 [BlockContext] previous=0x03880104c115 <BlockContext[3]>
        slot[2] name=0x038801025b55 <String[2]: #i5> raw=0x038801011905 <JSFunction Date (sfi = 00000388003B0935)>
      depth=1 context=0x3880104c115 [BlockContext] previous=0x03880104c101 <FunctionContext[3]>
        slot[2] name=0x038801025b55 <String[2]: #i5> raw=0x038801011905 <JSFunction Date (sfi = 00000388003B0935)>
      depth=2 context=0x3880104c101 [FunctionContext] previous=0x03880104c0cd <BlockContext[4]>
        extension=0x038800000011 <undefined>
      depth=3 context=0x3880104c0cd [BlockContext] previous=0x03880102605d <ScriptContext[3]>
        slot[2] name=0x038800003425 <String[1]: #m> raw=0x03880002fffd <the_hole_value>
        slot[3] name=0x038800003435 <String[1]: #n> raw=0x03880002fffd <the_hole_value>
      depth=4 context=0x3880102605d [ScriptContext] previous=0x03880100c5b9 <NativeContext[308]>
        slot[2] name=0x038801025b41 <String[7]: #repl_v1> raw=0x03880002fffd <the_hole_value>
      depth=5 context=0x3880100c5b9 [NativeContext] previous=0
      chain-end=0
    native=0x3880100c5b9 ScriptContextTable=0x3880101d099 (table entries, not previous-chain edges):
      table[0] context=0x3880101d1fd [ScriptContext] previous=0x03880100c5b9 <NativeContext[308]>
        slot[2] name=0x0388000056a9 <String[4]: #this> raw=0x03880100c559 <JSGlobalProxy>
      table[1] context=0x38801025d45 [ScriptContext] previous=0x03880100c5b9 <NativeContext[308]>
        slot[2] name=0x038801025b41 <String[7]: #repl_v1> raw=0x03880104b14d <ContextCell[smi=0]>
      table[2] context=0x3880102605d [ScriptContext] previous=0x03880100c5b9 <NativeContext[308]>
        slot[2] name=0x038801025b41 <String[7]: #repl_v1> raw=0x03880002fffd <the_hole_value>
  [/repl-context]
 -> 0x33b01000654 @   76 : 5c 03             Dec FBV[3]
      [ accumulator -> 0x03880002fffd <the_hole_value> ]
```

The address at depth 4 is now `0x3880102605d`, the context in `table[2]`. Its `slot[2]` directly holds `the_hole_value`. In the same snapshot, `table[1]` still points to `0x38801025d45`, and the original cell at `0x03880104b14d` now displays `smi=0`. Both slots carry the same variable name. Only the slot from the first evaluation contains the number. The last line shows that the second decrement received the `the_hole_value` held in the slot of the context at `table[2]`.

### Where the second initialization writes

V8’s REPL allows a later evaluation to redeclare a top-level `let` binding introduced by an earlier evaluation with a `let` declaration of the same name. A comment in `Context::Lookup` describes this rule. 

```cpp
// Re-direct lookup to the ScriptContextTable in case we find a hole in
// a REPL script context. REPL scripts allow re-declaration of
// script-level let bindings. The value itself is stored in the script
// context of the first script that declared a variable, all other
// script contexts will contain 'the hole' for that particular name.
```

Here, *first script* means the first script to declare **this particular name**. In this trace, the slot in `table[0]` holds the global `this` binding, and `repl_v1` first appears in `table[1]`. Under this rule, the second initialization updates the binding in `table[1]`, while the slot for the same name in `table[2]` continues to hold `the_hole_value`.

Two snapshots taken on either side of the second initialization show the rule in effect. At lines 5199–5201, the runtime store function receives the name `repl_v1` and the value 0. The table compares the state immediately before that call with the state immediately before the next bytecode instruction. [Store instruction and its arguments](./trace.log#L5199)

| Location in the script context | Before the store, lines 5211–5214 | After the store, lines 5226–5229 |
|---|---|---|
| First REPL evaluation’s `slot[2]` | `ContextCell[smi=-1]` | `ContextCell[smi=0]` |
| Second REPL evaluation’s `slot[2]` | `the_hole_value` | `the_hole_value` |

The first evaluation left −1 in the slot before returning. The second initialization wrote 0 back to that same slot. The runtime store function implements the behavior seen in the snapshots. It looks up the name in the script context table, then uses the returned context index and slot index to write the value. When the second load executes, 0 is still in the first REPL evaluation’s script context. The trace therefore identifies both the location written and the location subsequently read. [Before the first return, lines 4794–4797](./trace.log#L4794) · [Before the store](./trace.log#L5211) · [After the store](./trace.log#L5226)

### How the compiler selects the load instruction

The compiler selects the load instruction based on scope analysis. The parser records a direct `eval` call inside the arrow function. In non-strict mode, such a call can introduce a variable of the same name into the function’s declaration scope. `RecordEvalCall()` locates the declaration scope that contains the call and marks it accordingly. When resolving the reference to `repl_v1`, the compiler searches outward through the lexical scopes and takes the following branch when it reaches the arrow function’s declaration scope.

```cpp
if (scope->is_declaration_scope() &&
    scope->AsDeclarationScope()->sloppy_eval_can_extend_vars()) {
  return LookupSloppyEval(proxy, scope, outer_scope_end, access_position,
                          cache_scope, force_context_allocation);
}
```

The two conditions test whether the scope can host declarations and whether a direct `eval` can extend its set of variables. Both hold for the arrow function’s scope in this case. The compiler must then determine where the reference should read its value if no declaration of the same name shadows the outer binding at runtime.

`LookupSloppyEval` first searches outward and finds the declaration for `let repl_v1`. This version of V8 then classifies the reference as follows.

```cpp
if (var->IsGlobalObjectProperty()) {
  Scope* target = cache_scope == nullptr ? scope : cache_scope;
  var = target->NonLocal(proxy->raw_name(), VariableMode::kDynamicGlobal);
}

if (var->is_dynamic()) return var;

Variable* invalidated = var;
if (cache_scope != nullptr) cache_scope->variables_.Remove(invalidated);

Scope* target = cache_scope == nullptr ? scope : cache_scope;
var = target->NonLocal(proxy->raw_name(), VariableMode::kDynamicLocal);
var->set_local_if_not_shadowed(invalidated);

return var;
```

The table follows the checks and operations in source order.

| Check or operation | Result in this case | Effect on the load |
|---|---|---|
| `var->IsGlobalObjectProperty()` | `false`. The top-level `let` is a lexical binding. | Skips the branch that classifies global object properties as `kDynamicGlobal`. |
| `var->is_dynamic()` | `false`. At this point, `var` points to the outer `kLet` declaration. | Continues and saves the original declaration in `invalidated`. |
| `target->NonLocal(..., kDynamicLocal)` | Creates a `kDynamicLocal` lookup record for the inner reference. | Bytecode generation treats it as a dynamic local reference. |
| `set_local_if_not_shadowed(invalidated)` | Associates the original declaration with this lookup record. | Uses the scope and slot from the original declaration if the name is unshadowed. |

Two compiler objects are involved. The outer declaration retains its `kLet` mode. The inner function’s reference to the same name receives the `kDynamicLocal` classification. This version of V8 explicitly handles global object properties but overlooks top-level REPL lexical bindings.

Next, `BytecodeGenerator::BuildVariableLoad` retrieves the declaration saved in the previous step. The following statements in the `kDynamicLocal` branch generate the load instruction.

```cpp
Variable* local_variable = variable->local_if_not_shadowed();
int depth =
    execution_context()->ContextChainDepth(local_variable->scope());
ContextMode context_mode =
    (local_variable->scope()->has_context_cells()
         ? ContextMode::kHasContextCells
         : ContextMode::kNoContextCells);
builder()->LoadLookupContextSlot(variable->raw_name(), typeof_mode,
                                 context_mode,
                                 local_variable->index(), depth);
```

`local_variable->index()` supplies the slot index, and `ContextChainDepth(...)` supplies the depth from the current environment to the declaration scope. `context_mode` determines whether the load instruction needs to handle a `ContextCell`. Both bytecode listings specify slot 2 and depth 4. The two executions start from current context objects at different addresses and reach slot 2 in different script contexts. The values in those slots account for the different inputs to the decrement. [First bytecode listing](./trace.log#L264) · [Second bytecode listing](./trace.log#L5014)

The upstream V8 fix adds a check for top-level REPL bindings and classifies this kind of dynamic reference as `kDynamicGlobal`. When the name is unshadowed, the load can then find the previously registered binding by name. Here, “global” describes the lookup strategy. The top-level `let` remains a lexical binding. The fix addresses the discrepancy seen in the trace. The store already followed the REPL binding rule, and the change corrects the path the compiler selects for the load. [V8 fix, commit 2eedf561](https://chromium.googlesource.com/v8/v8/+/2eedf561ebd7dfb8394aa6ae47962f578bdf368b)

## 2. How V8 manages the current context and script bindings

### The current context and the lexical environment chain

*Structure and Interpretation of Computer Programs* describes how names are evaluated using a chain of environment frames. Each frame holds the bindings introduced at that level and refers to its enclosing environment. The counterpart of that reference in V8 is the `previous` field. It points to the next enclosing lexical scope with an actual context object. V8 creates contexts only for scopes that need a separate environment. When calculating depth, the compiler counts only those scopes for which `NeedsContext()` holds. [SICP, Section 3.2](https://sicp.sourceacademy.org/chapters/3.2.html)

A context is a heap object. When V8 creates a closure, it stores a reference to the current context in the function object. On Windows x64, V8 loads the context field from the function object into `rsi`. The two excerpts below show the register convention and the load that uses it.

```cpp
constexpr Register kContextRegister = rsi;
```

```cpp
__ LoadTaggedField(rsi, FieldOperand(rdi, JSFunction::kContextOffset));
```

The Ignition entry code then saves the caller’s frame pointer, establishes the base of the new frame using `rsp`, and pushes the callee’s context reference onto that frame. The `kContextRegister` on the third line is the `rsi` register defined above.

```cpp
__ pushq(rbp);  // Caller's frame pointer.
__ movq(rbp, rsp);
__ Push(kContextRegister);                 // Callee's context.
```

During bytecode interpretation, `Register::current_context()` corresponds to a fixed slot in current stack. `GetContext()` reads the reference from the slot, and `SetContext()` writes it back. A single function invocation can therefore update its current environment as execution enters and leaves blocks. The call stack records the function’s caller. The context previous chain retains the outer environment captured when the closure was created.

```cpp
TNode<Context> InterpreterAssembler::GetContext() {
  return CAST(LoadRegister(Register::current_context()));
}

void InterpreterAssembler::SetContext(TNode<Context> value) {
  StoreRegister(value, Register::current_context());
}
```

#### Context changes on entering and leaving a block

Let A denote the current environment before entry into the block, and B the newly created block environment. The table follows the bytecode operations that create the new environment, switch to it, and restore the previous one.

| Bytecode | Operation on context references | Current context after execution |
|---|---|---|
| `CreateBlockContext` | Allocates B on the heap, sets `B.previous = A`, and places B in the accumulator. | A |
| `PushContext r8` | Saves A in bytecode register `r8` and writes B from the accumulator into the frame’s current-context slot. | B |
| `PopContext r8` | Reads the saved A from `r8` and writes it back into the frame’s current-context slot. | A |

The second evaluation’s trace shows when the switch takes effect. Line 5216 creates the block environment. At line 5231, just before `PushContext r8` executes, the accumulator already holds block environment B, while script context A is still current. Line 5258 is the first snapshot after the switch to show B at depth 0, with `B.previous` pointing back to A. The third row describes how the interpreter restores the earlier environment on normal block exit. The first evaluation executes `PopContext r8` at line 4629. Here `r8` is an Ignition bytecode register. [Block creation](./trace.log#L5216) · [Before the switch](./trace.log#L5231) · [After the switch](./trace.log#L5258) · [Block exit in the first evaluation](./trace.log#L4629)

### Two relationships in the same snapshot

![Context relationships before the second load. Solid arrows follow the lexical chain outward. Dashed arrows connect the NativeContext to the registered environments through the script context table.](./Context-chain-and-script-context-table.png)

*Figure 1. The context chain and script context table immediately before the second load. Solid arrows represent `previous` links. Dashed arrows represent references to the table and its entries. Object addresses come from lines 6215–6236 of the trace.* [Snapshot shown in the figure](./trace.log#L6215)

The solid arrows in the figure lead from the current environment at the top left to each enclosing environment. The same snapshot, arranged by depth below, shows where the current frame stores its reference and where the `previous` fields link the heap objects. [Recorded context chain, lines 6217–6229](./trace.log#L6217)

```text
Context slot in the current interpreter frame
  └─points to→ BlockContext    0x3880104c129  depth=0  current iteration
           └─previous→ BlockContext    0x3880104c115  depth=1  outer loop block
             └─previous→ FunctionContext 0x3880104c101  depth=2  arrow function
               └─previous→ BlockContext    0x3880104c0cd  depth=3  block containing m and n
                 └─previous→ ScriptContext   0x3880102605d  depth=4  second REPL evaluation
                   └─previous→ NativeContext   0x3880100c5b9  depth=5  previous=0
```

The first arrow represents the reference read from the frame slot to obtain the current environment. From that object onward, each `previous` link counts as one level of depth. To read a slot at depth 4, the interpreter follows four `previous` links in sequence. The current frame still points to the block environment at depth 0.

The dashed arrows lead from the same `NativeContext` to its `ScriptContextTable` at `0x3880101d099`. Entry 0 is the script context that V8 creates at initialization for the global `this` binding. Its slot holds the global proxy object. Entry 1 is the script context that first declared `repl_v1`, and entry 2 is the script context for the second REPL evaluation. Both REPL contexts have `previous` links to the same `NativeContext`, so following the lexical chain outward from the second evaluation bypasses the first evaluation’s script context. [The three table entries, lines 6230–6236](./trace.log#L6230)

The table also maps names to script context indices. When registering the second evaluation, V8 appends the new script context and retains the existing index for each duplicate name. Looking up `repl_v1` by name therefore still selects entry 1, from which V8 obtains the slot index. The trace shows all three entries and their slot values. The source explains why lookup by name selects the first declaration.

## Conclusion

In this run, the second evaluation had its own script context and continued to use the `repl_v1` binding created by the first evaluation. Both initializations wrote to that binding. The internal sentinel passed to the second decrement came from the slot with the same index in the second evaluation’s script context. Taken together, the snapshots on either side of initialization and the accumulator value just before the decrement trace the numeric-conversion assertion back to the earlier variable load and the compiler’s classification of the reference. [Both slots after initialization](./trace.log#L5226) · [Accumulator before the decrement](./trace.log#L6238) · [Upstream fix](https://chromium.googlesource.com/v8/v8/+/2eedf561ebd7dfb8394aa6ae47962f578bdf368b)
