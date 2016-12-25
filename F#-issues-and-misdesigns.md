1. F# projects don't support folders.
1. Code files should be manually ordered within F# project.
1. There are built-in function to print to `stdout`: `printf` and `printfn`, but no symmetric functions to read from `stdin`.
1. `=` outside of `let` clause is equality testing, not assignment. Use `<-` for that.
1. You can't use a just initialized explicit field (`val`) value inside a `type`'s initializer body (`{}`).