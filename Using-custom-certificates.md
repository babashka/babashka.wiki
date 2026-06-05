Sometimes, often in corporate environments, certain internal https resources use internal certificates. Other times, the corporation use a MITM proxy for inspecting https traffic to outside the company. Babashka in some cases will need to access some of these resources and it might need a bit of help to trust these certificates.

This wiki assumes the reader can and has set up their Java key store (using `keytool -import ...`).

There are two environment variables that cover different parts of a `bb` invocation:

1. `CLJ_JVM_OPTS` - [this controls](https://github.com/borkdude/deps.clj/commit/4417bb69a665a6787e3c05b0ab94a3620510fb62) what Babashka's dependency resolution process using `deps.clj` understands.
2. `BABASHKA_PRELOADS` - this is effectively code `bb` will run after dependency resolution, but [before anything else](https://book.babashka.org/#_preloads), in the GraalVM process
   - in some contexts, setting `JAVA_TOOL_OPTIONS` the same way as `CLJ_JVM_OPTS` might also work in place of this

The following (dockerfile) example _sets_ (and not appends, that's left to the reader in case it's important in their case) these two environment variables, so both `deps.clj` and `bb`'s GraalVM use the Java key store set up earlier.

```Dockerfile
ENV CLJ_JVM_OPTS="-Djavax.net.ssl.trustStore=$JAVA_HOME/lib/security/cacerts"
ENV BABASHKA_PRELOADS='(System/setProperty "javax.net.ssl.trustStore" (str (System/getenv "JAVA_HOME") "/lib/security/cacerts"))'
```

This should cover all subsequent `bb` invocations where these environment variables are available.