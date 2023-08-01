# Rust development environment preparation

English | [中文](https://github.com/cuppar/rtd/wiki/%5Bzh%5D03_%E7%8E%AF%E5%A2%83%E5%87%86%E5%A4%87)

---
[< Prev](https://github.com/cuppar/rtd/wiki/%5Ben%5D02_Design) | [Next >](https://github.com/cuppar/rtd/wiki/%5Ben%5D04_Code_skeleton)

# Install Rust
According to the operating system used by the reader, one-click installation of Rust on the [Rust official website](https://www.rust-lang.org/tools/install)

# Editor
- Any editor is fine, notepad is fine in theory, but not practical.
   - [`VS Code`](https://code.visualstudio.com/), simple and convenient
   - [`Vim`](https://www.vim.org/), powerful customization
   - [`Emacs`](https://www.gnu.org/software/emacs/), God's editor
   - [`IntelliJ IDEA`](https://www.jetbrains.com/idea/), an integrated development environment that supports Rust
   -...
- If you are an experienced developer, just choose your favorite editor.
- If you are new to programming, it is recommended to use [`VS Code`](https://code.visualstudio.com/) + [`rust-analyzer`](https://marketplace.visualstudio.com/items?itemName=rust-lang.rust-analyzer) plug-in, because the configuration is simple, powerful.

# Hello world
- Choose the directory where you want to save the project code, and initialize the project
```
cd <your-projects-dir>
cargo new rtd
```

![cargo_new](https://github.com/cuppar/rtd/blob/master/Tutorial/doc/img/03/cargo_new.png)

- `Cargo` will help you create a good project structure and build a `Hello world` program.
   - `Cargo.toml`, configuration file of Rust project, manages project meta information/dependencies/build, etc.
   - `src` , the source code directory, where our code will be
     - `main.rs`, the program entry file, where the program starts to execute

- Enter the newly created project path and run the project
```
cd rtd
cargo run
```

![cargo_run](https://github.com/cuppar/rtd/blob/master/Tutorial/doc/img/03/cargo_run.png)
![cargo_dir_after_run](https://github.com/cuppar/rtd/blob/master/Tutorial/doc/img/03/cargo_dir_after_run.png)

- `Cargo` will help you compile the code into an executable program, and help you run the generated executable file
   - `Cargo.lock`, the dependency details generated and managed by `Cargo`, to ensure the reproducibility of the project after distribution, do not manually modify this file, and should add it to the version control system for management.
   - `target`, the generated executable and some other target content
     - `debug`, the directory containing the debug build target files, since `cargo run` defaults to a debug build
       - `examples`, If your project is a library, you can write some example programs, they will be compiled here, and can be run by `cargo run --example <example-name>`
       - `rtd`, our `Hello world` executable

# Summary
- [Complete code for this chapter](https://github.com/cuppar/rtd/tree/master/Tutorial/code/03/rtd)
- We set up a Rust development environment and successfully ran the first Rust program.
- Is not it simple? There is no need to consider complicated construction/compilation processes, `Cargo` handles them for us.
- Alright, let's start implementing our design!

---
[< Prev](https://github.com/cuppar/rtd/wiki/%5Ben%5D02_Design) | [Next >](https://github.com/cuppar/rtd/wiki/%5Ben%5D04_Code_skeleton)