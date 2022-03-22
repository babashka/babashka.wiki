# 1. Download GraalVM dev build

Download GraalVM for M1 by following [these instructions](https://github.com/oracle/graal/issues/2666#issuecomment-1074884020).

# 2. Clone the babashka repo

See https://github.com/babashka/babashka/blob/master/doc/dev.md#clone-repository

# 3. Build babashka

Check out the `m1` branch.

Run:
```
$ export GRAALVM_HOME=/path/to/graal/Contents/Home
$ script/uberjar && script/compile
```

# More information:
[Compiling graal for m1](https://github.com/pminearo/labs_hotspot)