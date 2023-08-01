# Write code skeleton

English | [中文](https://github.com/cuppar/rtd/wiki/%5Bzh%5D04_%E4%BB%A3%E7%A0%81%E9%AA%A8%E6%9E%B6)

---
[< Prev](https://github.com/cuppar/rtd/wiki/%5Ben%5D03_Environment_prepare) | [Next >[TODO]]()

# Modules
We first add 4 files in the `src` directory, corresponding to the architecture layers in the design document:
```
main.rs
lib.rs
service.rs
model.rs
storage.rs
```

## Special files
Now Rust can only see `main.rs` and `lib.rs`, because these two are the default entry of `binary crate` and `library crate`, the other three files Rust does not know
- `crate` refers to the compilation unit, which is all the code that the Rust compiler can see in one compilation
- `binary crate` refers to a `crate` compiled into a binary executable
- `library crate` refers to a library `crate` that provides a reusable functional interface, compiled into `Rust library`


## Module link
So how to make Rust see all files?

### Modify lib.rs content

```Rust
mod service;
mod model;
mod storage;
```

In this way, when Rust compiles lib.rs, the contents of the files corresponding to these three modules will be inserted into the corresponding positions.
At this point our 5 files are divided into two crates
- binary crate
   - main.rs
- library crate
   - lib.rs
     - service.rs
     - model.rs
     - storage.rs

# Interface of each module
We write each interface in the design document into the corresponding file, only care about the interface, not how to implement it. Only care about the primary contradiction, not the secondary contradiction.

## storage.rs

```Rust
#![allow(unused)]

use std::fs::File;

pub fn add_item() {
     println!("add_item");
}

pub fn get_all() {}

//...

struct Csv {
     filename: String,
     file: File,
}

impl Csv {
     fn filename() {}

     //...
}
```

Here are some new things worth our attention:
- `#![...]`, is a file-level `property` used to tell Rust to do something
   - `#![allow(unused)]`, that is to say, there are things defined in our file but not used, let Rust not report warnings, otherwise Rust will say that you have defined some things but not used, so not good.
- `use std::fs::File`
   - `use`, is to use the code of other libraries/modules
   - `std`, the Rust standard library, is a `library crate`
   - `std::fs::File`, read as `File` under the `fs` module under the `std crate`
   - Regarding what `File` is, don’t worry about it now, the subsequent chapters will explain it in detail
- `pub fn add_item(){...}`
   - this is a function definition
   - `pub`, specifying that this function can be called by people outside the module, `pub` can also be used to modify other objects, such as `mod`, `struct`, `enum`, `struct member`, `enum variant`, etc.
   - `fn fn_name(){...}`, function definition
   - `xxx!()`, Something like function call and end with `!` are micro, macros are an advanced topic, don’t care about it for now, just understand it as a function call
- `struct Csv{...}`, structure definition, combining some objects to form a larger object
- `filename: String`, `variable: Type`
- `impl Csv {...}`, the implementation block of a certain structure, defines some functions associated with this structure, and can call the associated function through `Csv::filename()`
- Readers are advised to supplement other interface content as an exercise. After the supplement is completed, you can view the complete code of this chapter as a reference

## service.rs
```Rust
use crate::storage::{self, add_item as storage_add_item, update_item};

pub fn add_item() {
     storage_add_item();
}

//...
```
Here are some new things worth our attention:
- `use crate::...`, we can also `use` the `crate` where the file itself is located
- `...::storage{self, update_item}`, you can use this form to `use` multiple objects under a certain module or the module itself
- `add_item as storage_add_item()`, when `use`, you can use `as` to give the object of `use` an alias to avoid naming conflicts
- Readers are advised to supplement other interface content as an exercise. After the supplement is completed, you can view the complete code of this chapter as a reference

## model.rs
```Rust
#[allow(unused)]
pub struct Item {
     name: String,
}

#[allow(unused)]
impl Item {
     pub fn new() {
         todo!("implement new function");
     }

     pub fn to_prettier_string() {
         todo!();
     }
}

```
Here are some new things worth our attention:
- `#[...]`, attributes can also only modify an object, not the entire file, note that it is not `#![...]`
- `todo!()`, Rust has a built-in todo macro, which is convenient for us to organize the code. If the code containing todo is called during compilation, the compiler will remind you.

## lib.rs
```Rust
mod service;
mod model;
mod storage;

pub use service::*;
```
Here are some new things worth our attention:
- `pub use xxx`, import `xxx` into the module first, and then `pub` out immediately, which plays a forwarding role, and you can also use `as` to rename the forwarded content at this time
- `xxx::*`, specify all objects under the `xxx` module
- Here `lib.rs` aggregates all our module implementations and provides interfaces to the outside world

## main.rs
```Rust
use rtd::add_item;

fn main() {
     add_item();
}
```
Here are some new things worth our attention:
- `use rtd::xxx`, `rtd` is the name of `library crate` provided by our `lib.rs`, determined by `cargo new rtd`

# Run the code
Run the code, if you can see the following output, it means that the entire link from `main.rs` to `storage.rs` is connected

![cargo_run](https://github.com/cuppar/rtd/blob/master/Tutorial/doc/img/04/cargo_run.png)

# Summary
- [Complete code for this chapter](https://github.com/cuppar/rtd/tree/master/Tutorial/code/04/rtd)
- We have mapped the architecture and interfaces in the design document to the Rust module system one by one, and everything is very clear.
- But our current interface only has function names and lacks proper input and output definitions
- Alright, let's start refining our interface definition!

---
[< Prev](https://github.com/cuppar/rtd/wiki/%5Ben%5D03_Environment_prepare) | [Next >[TODO]]()