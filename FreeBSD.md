## Minimal setup

Basically you just need to enable [Linux binary compatibility](https://docs.freebsd.org/en/books/handbook/linuxemu/) and use statically compiled babashka version.

Enable Linux API and start service:

```sh
sysrc linux_enable="YES"
service linux start
```

Fetch statically built babashka, then unpack it:

```sh
fetch https://github.com/babashka/babashka/releases/download/v1.12.204/babashka-1.12.204-linux-amd64-static.tar.gz
tar --gz -xf babashka-1.12.204-linux-amd64-static.tar.gz
```

Install `rlwrap` (optional):

```sh
pkg install rlwrap
```

Finally run babashka:

```sh
rlwrap ./bb
```


## See also

Here are some rough notes:

- https://x.com/undume/status/1940451165113844068
- https://x.com/undume/status/1940464904156373113

Hopefully someone with a FreeBSD system can turn these rough notes into a set of steps for this wiki.