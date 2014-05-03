## Source Code
```c
#include <stdio.h>
#include <mruby.h>
#include <mruby/compile.h>

int
main(void)
{
  mrb_state *mrb = mrb_open();
  if (!mrb) { /* handle error */ }
  puts("Executing Ruby code from C!");
  mrb_load_string(mrb, "p 'hello world!'");
  mrb_close(mrb);
  return 0;
}
```

## Compile & Link
```bash
$ gcc -Iinclude hello.c build/host/lib/libmruby.a -lm -o hello.out
```

## Execution
```bash
$ ./hello.out
Executing Ruby code from C!
"hello world!"
```

For more information on [getting started](http://matt.aimonetti.net/posts/2012/04/25/getting-started-with-mruby/), you can read this [introduction blog post](http://matt.aimonetti.net/posts/2012/04/25/getting-started-with-mruby/).