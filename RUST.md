# Rust Coding Guidelines

Favor correctness and clarity. Use types to show what callers can pass, what a function owns, and how it can fail.

## 1. Naming

Use names that describe the value or operation in the domain.

| Item | Convention |
| --- | --- |
| Modules, functions, methods, fields, and variables | `snake_case` |
| Types, traits, and enum variants | `UpperCamelCase` |
| Constants and statics | `SCREAMING_SNAKE_CASE` |

## 2. Types and contracts

| Need | Rust type |
| --- | --- |
| A group of named fields | `struct` |
| A set of valid states with different data | `enum` |
| Distinct identifiers or units with the same representation | A newtype such as `struct TokenId(u32)` |
| An optional value | `Option<T>` |
| A recoverable failure | `Result<T, E>` |

Keep fields private when they must satisfy an invariant. Establish the invariant when you construct the value. Use `From` for infallible, lossless conversions and `TryFrom` for conversions that can fail.

### Generics

- Use type parameters when the same operation applies to several types. Require only the trait bounds the API needs. Put long bounds in a `where` clause. [Generic parameters](https://doc.rust-lang.org/reference/items/generics.html)
- Use a named type parameter to link the types of inputs or outputs. Use `impl Trait` for an independent argument type or an opaque return type. Use `dyn Trait` for dynamic dispatch. [Impl trait](https://doc.rust-lang.org/reference/types/impl-trait.html)
- Use const generics when a compile-time value, such as an array length, is part of the type.
- Use lifetime elision when it expresses the relationship. Name a lifetime when the signature needs to show which input a result borrows from. [Lifetime elision](https://doc.rust-lang.org/reference/lifetime-elision.html)

## 3. Imports and exports

- Prefer explicit imports. Use `crate::` paths when they make the origin clear.
- Give items the narrowest visibility callers need. Use `pub(crate)` for crate-wide access.
- Use `pub` and `pub use` to expose the API that other crates can rely on.
- Mark public enums and structs that may gain members with `#[non_exhaustive]` so adding a variant or field is not a breaking change. [non_exhaustive](https://doc.rust-lang.org/reference/attributes/type_system.html)

## 4. Language idioms

Use `match` when several cases need their own behavior. Use `if let` for one conditional pattern or `let ... else` to exit early when it fails to match. Use `?` to propagate a failure or an absent value when the return type supports it.

Use slice methods such as `get` when a position can be out of bounds.

```rust
#[derive(Clone, Copy, Debug, PartialEq, Eq)]
struct TokenId(u32);

fn token_at(tokens: &[TokenId], index: usize) -> Option<TokenId> {
    tokens.get(index).copied()
}

assert_eq!(token_at(&[TokenId(7)], 0), Some(TokenId(7)));
assert_eq!(token_at(&[], 0), None);
```

### Macros

- Use functions for ordinary operations. Use `macro_rules!` when callers need repeated syntax that a function cannot express. Use an existing derive when it provides the trait implementation you need. [Macros by example](https://doc.rust-lang.org/reference/macros-by-example.html)
- Use a procedural macro when the transformation needs to inspect or generate syntax beyond what declarative rules can express. [Procedural macros](https://doc.rust-lang.org/reference/procedural-macros.html)
- Make a function-like macro evaluate each expression argument once when callers expect function behavior. For an exported `macro_rules!` macro, use `$crate::` to refer to helpers in its crate. Give those helpers the visibility the call site needs.
- Document the accepted forms. Test exported macros from caller code in another crate, including invalid forms when rejection is part of the contract.

## 5. Functions and control flow

- Use early returns for invalid input and simple exit conditions.
- Name intermediate values when the name explains a calculation or decision.
- Use iterator adapters for clear transformations. Use a `for` loop when each item needs side effects or several steps.
- Mark functions and types with `#[must_use]` when discarding the result is almost always a mistake. [must_use](https://doc.rust-lang.org/reference/attributes/diagnostics.html#the-must_use-attribute)

## 6. Design and architecture

- Keep each module focused on one responsibility. Add a trait when callers need a shared contract across implementations.
- Use safe Rust by default. Keep unsafe operations in small, explicit blocks, including inside unsafe functions. Explain how each block meets its preconditions in a `// SAFETY:` comment. Document caller obligations for public unsafe functions under `# Safety`. [Rust 2024 Edition Guide](https://doc.rust-lang.org/edition-guide/rust-2024/unsafe-op-in-unsafe-fn.html)
- Measure time and allocations before changing a hot path. Use caller-owned buffers when measurements justify reuse or callers need control over memory.
- Check optimized results against a simple reference implementation.

## 7. Ownership and mutation

- Use `&T` for shared access and `&mut T` for exclusive access. Accept borrowed strings and contiguous sequences as `&str` and `&[T]`. Take ownership to consume a value or store it independently.
- Keep mutation local. Clone data when an independent copy is needed. Use `Rc` for shared ownership within a thread. Use `Arc` to share ownership across threads when the inner type is `Send + Sync`. [Arc](https://doc.rust-lang.org/std/sync/struct.Arc.html)
- Use RAII guards for scope-based cleanup. Handle fallible steps, such as flushing a buffered writer, explicitly before the resource drops. [Drop](https://doc.rust-lang.org/std/ops/trait.Drop.html)

## 8. Validation and error handling

- Validate input at file, network, and other trust boundaries. Check lengths and offsets before indexing. Check arithmetic and enforce size limits before allocating buffers.
- Return errors for expected failures. Use error variants when callers need to handle them differently. Implement `std::error::Error` for public error types and preserve the original error as the source when adding context.
- Prefer concrete error enums in library crates so callers can match on the failure. A single opaque error type is acceptable at an application's top level, where callers only propagate and report.
- Use `debug_assert!` for additional invariant checks that can be disabled. Enforce input validation and safety preconditions in all builds. [Rust standard library](https://doc.rust-lang.org/std/macro.debug_assert.html)

```rust
fn buffer_size(elements: usize, element_size: usize, limit: usize) -> Option<usize> {
    let bytes = elements.checked_mul(element_size)?;
    (bytes <= limit).then_some(bytes)
}

assert_eq!(buffer_size(4, 8, 32), Some(32));
assert_eq!(buffer_size(4, 8, 31), None);
assert_eq!(buffer_size(usize::MAX, 2, usize::MAX), None);
```

## 9. Async work

- Use the project's async runtime for work that needs it. Run blocking operations through its blocking API or on a dedicated thread.
- Release blocking lock guards before `.await`. Bound concurrent work and make the owner of each spawned task responsible for failures and cancellation.
- Keep `.await` points cancellation-safe: a future may be dropped before it completes, so do not leave shared state partially updated across an await.

## 10. Anti-patterns

- Avoid `unwrap` and `expect` on external input and I/O results. Handle the failure or return it to the caller.
- Avoid `as` for numeric conversions. Use checked integer conversions when values may be outside the destination range, with `TryFrom` where it is available.
- Scope lint allowances to the code that needs them and record the reason.

## 11. Testing

- Test observable behavior, including boundary cases and expected failures. Add a regression test for each fix.
- Put unit tests in a `#[cfg(test)]` module beside the code and cross-crate behavior in the `tests/` directory. [Test organization](https://doc.rust-lang.org/book/ch11-03-test-organization.html)
- Use fixed seeds in randomized tests that must be reproducible. Use absolute or relative tolerances for approximate floating-point results. Test how numerical APIs handle non-finite inputs when relevant.
- Add runnable examples to public APIs when they clarify use.

## 12. Toolchain

Follow the project's Rust edition and minimum supported version. Cargo's `rust-version` field declares that minimum. [Cargo Book](https://doc.rust-lang.org/cargo/reference/rust-version.html)

Prefer additive Cargo features. Check the feature combinations the project supports and test the declared minimum Rust version. [Cargo features](https://doc.rust-lang.org/cargo/reference/features.html)

Use the project's check commands. These commands cover a Cargo workspace.

| Check | Command |
| --- | --- |
| Formatting | `cargo fmt --all -- --check` |
| Linting | `cargo clippy --workspace --all-targets -- -D warnings` |
| Type checking | `cargo check --workspace --all-targets` |
| Tests and doctests | `cargo test --workspace` |

Use rustdoc comments to explain public contracts, including units, errors, and panic conditions when they apply.

## References

- [Rust Engineering Best Practices](https://gist.github.com/auser/c3161f55a8393faa8af5ddda68c6befa)
- [Rust API Guidelines checklist](https://rust-lang.github.io/api-guidelines/checklist.html)
