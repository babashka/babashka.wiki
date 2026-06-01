## Update June 1st 2026

Read the official install docs for FreeBSD here now: https://github.com/babashka/babashka#freebsd

## Minimal setup

Basically you just need to enable [Linux binary compatibility](https://docs.freebsd.org/en/books/handbook/linuxemu/) and use statically compiled babashka version.

Enable Linux ABI and start service:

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

## Install script

To use the official babashka install script, you need to install `bash` and `curl` or `wget`.

``` sh
pkg install curl bash
```

With that in place, the following should install the latest babaskha into `/usr/local/bin`:

```sh
curl -sLO https://raw.githubusercontent.com/babashka/babashka/master/install
chmod +x ./install
./install
```

## See also

- https://github.com/babashka/freebsd-compat-test