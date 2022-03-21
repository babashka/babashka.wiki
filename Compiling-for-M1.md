# 1. Custom JDK
Download custom graal jdk from this post (only tested with OpenJDK 17):
[Graal M1 Issue](https://github.com/oracle/graal/issues/2666#issuecomment-1070515958) 


# 2. Clone and build GraalVM

`git clone https://github.com/oracle/graal`

`git clone https://github.com/graalvm/mx.git`


## 2.1

modify `graal/vm/mx.vm/libgraal` to also build native-image
```
DYNAMIC_IMPORTS=/compiler,/sdk,/substratevm,/truffle
COMPONENTS=cmp,dis,gu,gvm,lg,ni,nic,nil,nfi-libffi,poly,polynative,sdk,svm,svml,svmnfi,tfl,tflm
EXCLUDE_COMPONENTS=libpoly
NATIVE_IMAGES=lib:jvmcicompiler,native-image,lib:native-image-agent
DISABLE_INSTALLABLES=false
```
## 2.2 Build GraalVM

```
$ export JAVA_HOME=/path/to/downloaded/jdk
$ cd graal/vm
$ mx --env libgraal build
## Prints path of the build result
$ mx --env libgraal graalvm-home
## Sanity check, this should print GraalVM + version: 
$ $(mx --env libgraal graalvm-home)/bin/java -version
```

# 3. Build babashka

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