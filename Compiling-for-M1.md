# 1. Download GraalVM dev build

Download GraalVM for M1 by following [these instructions](https://github.com/oracle/graal/issues/2666#issuecomment-1074884020).

# 2. Build babashka

Modify `scripts/compile`:

Add the following to the args list at line 45:
```
"--initialize-at-build-time=jdk.internal.net.http.common.DebugLogger,jdk.internal.net.http.websocket.WebSocketImpl,jdk.internal.net.http.common.Utils"
```

Run:
```
$ scripts/uberjar
$ GRAAL_HOME=/path/to/compiled/graal scripts/compile
```

# More information:
[Compiling graal for m1](https://github.com/pminearo/labs_hotspot)