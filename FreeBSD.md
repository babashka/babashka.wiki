## Update June 1st 2026

Read the official install docs for FreeBSD here now: https://github.com/babashka/babashka#freebsd

## Minimal setup

Basically you just need to enable [Linux binary compatibility](https://docs.freebsd.org/en/books/handbook/linuxemu/) and download a babashka binary.

Enable Linux ABI and start service:

```sh
sysrc linux_enable="YES"
service linux start
pkg install linux_base-rl9
```

Fetch statically built babashka, then unpack it:

```sh
fetch https://github.com/babashka/babashka/releases/download/v1.13.230/babashka-1.13.230-linux-amd64.tar.gz
tar --gz -xf babashka-1.13.230-linux-amd64.tar.gz
```

Then run babashka:

```sh
./bb
```

## Install script

To use the official babashka install script, you need to install `bash` and `curl` or `wget`.

``` sh
pkg install curl bash
```

With that in place, the following should install the latest babaskha into `/usr/local/bin`:

```sh
pkg install curl bash linux_base-rl9 # if you want to use babashka.ffi
curl -sLO https://raw.githubusercontent.com/babashka/babashka/master/install
chmod +x ./install
./install
```

## See also

- https://github.com/babashka/freebsd-compat-test