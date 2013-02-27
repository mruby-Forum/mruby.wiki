# Build FAQ

## I got "Too many open files"

On building mruby with Rake, you may got "Too many open files" error.
This is harmless. Please re-run ./minirake (or make).

This issue is reported by [mruby/mruby#793](https://github.com/mruby/mruby/issues/783).

## I got "Don't know how to rake"

Maybe dependencies are corrupt. type ```./minirake clean```.
Or ```git clean -xdf``` also effective.