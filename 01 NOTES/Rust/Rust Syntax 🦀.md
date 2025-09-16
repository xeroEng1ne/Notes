
### Core Syntax

**Variables**

There is concept of mutability in rust. By default varibles are *immutable* (like const in C++). To make them mutable we need to add keyword mut
```rust
fn main(){
	let x=5; //immutable
	let mut y=5; //mutable
}
```

**Printing output**

```rust
let a = 42;
println!("Answer = {a}");         // template string
println!("{:04}", a);            // width = 4, zero-pad
println!("{a:?} ⇒ binary {a:b}"); // debug & binary formats

```

**Taking input**

```rust
use std::io::{self, Read};

fn read_i64() -> i64 {
    let mut s = String::new();
    io::stdin().read_line(&mut s).unwrap();
    s.trim().parse().unwrap()
}
```

if else in rust is similar to C++

for loop : `for i in start..end` -> runs from start to end-1

