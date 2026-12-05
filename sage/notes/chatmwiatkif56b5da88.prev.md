<!-- lh-notes updated:1795382695 written:1796422681 answers:25 -->
# Go value model, method sets & interfaces — revision notes

## Concept map
- **The value model — bytes, copies, pointers** — level 4/5 (solid; addressability is the one hole) (slipped in review — `&m["k"]` came back in `ml`)
- **Methods, receivers, method sets** — level 3/5 (receiver-as-parameter landed; method-set edges still guessed)
- **Interface zoo — structural satisfaction** — level 3/5 (declaration model dead; typed-nil and assertion semantics still open)

## Concepts

### The value model — bytes, copies, pointers
Go has no reference types: every assignment, argument and return copies a value, and the value's **type** — never its contents — fixes the byte count. Slice = 24 bytes `{ptr, len, cap}`; string = 16 `{ptr, len}` with `len` in **bytes**; map = 8 (one pointer to the table); structs and arrays travel inline. *"the reallocation of array and copying and return of new descriptor only happened to the b slice"*; *"len of string is basically 6 as it is essentially counting all bytes and rune is counting all code points."*

Slicing **aliases**, it does not copy — `s[i:j]` is a second descriptor on the same array, $\text{len}(t)=j-i$, $\text{cap}(t)=\text{cap}(s)-i$. `append` allocates only when `len == cap`, and its return must be assigned. `&x` requires a location that stays put: variables, fields, slice/array elements, composite literals — never a map entry, because a rehash relocates it.

Worked example: `s := []int{1,2,3}; b := append(s, 4); b[0] = 99` → `s` prints `[1 2 3]`. Change line one to `make([]int, 3, 4)` and it flips to `[99 2 3]`.

Formula: geometric growth ⇒ $O(1)$ amortised per append; capacity only ever grows, never shrinks.

### Methods, receivers, method sets
The receiver is an ordinary first parameter: `func (c Counter) Inc()` ≡ `func Inc(c Counter)`. Value receiver works on a copy and its mutations die at the closing brace; pointer receiver works on 8 bytes that locate the original. *"it is defined on the value of the Counter and not the pointer … it will just copy the value so the original remains the same."*

Method set: `T` gets value-receiver methods, `*T` gets both (a `*T` can always dereference into a copy; a `T` cannot always produce an address). Interface satisfaction is a subset check on those sets — nothing is declared. *"Inc is over Counter pointer not over Counter, so Counter does not implement that method."*

The compiler inserts `&`/`*` only when the operand is **addressable**: `counters[i].Inc()` runs and increments, `m["a"].Inc()` is a compile error. If any method takes a pointer receiver, give them all pointer receivers; moving a receiver pointer→value *adds* it to `T`'s set, value→pointer removes it.

Worked example: `A` value receiver, `B` pointer receiver ⇒ `Thing` satisfies `interface{A()}` only, `*Thing` satisfies `interface{A(); B()}`. Fix: make `B` a **value** receiver.

### Interface zoo — structural satisfaction
An interface value is two words: the **type word** (concrete type + method table, the itab) and the **data word** (pointer to a boxed copy — or the pointer itself when the dynamic type is a pointer). Assignment boxes a copy, so `var a any = p` freezes `p` while `var b any = &p` tracks it → `1 99`.

Satisfaction is by having the methods, and the interface lives with the consumer, not the implementer. *"the pointer can be dereferenced to satisfy `A()`, but value cannot get to the pointer."*

A nil pointer in a filled box is not a nil interface: `(*MyErr, nil) != nil`. Type assertions read the type word at runtime — `i.(T)` panics on mismatch, `v, ok := i.(T)` does not, and a type switch takes the **first** matching case in source order.

Worked example: `var e *MyErr = nil; return e` from a `func() error` gives `err == nil` → `false`; `err` prints as `*MyErr`.

## Mistakes you made
- `len("héllo")` → answered **5**. Model: `len` counts characters. Fix: strings are bytes; `é` is 2 bytes in UTF-8, so 6 — `
