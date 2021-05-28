You can run the static builds of Babashka on Android inside Termux. However if you're using Android 8.0+, you may have the following error while trying to run them:

```
$ ./bb
Bad system call
```

This happens because of `seccomp` rules enforcement on newer versions of Android, as can be seem on [this link](https://toybox.landley.narkive.com/v0fQYJw7/android-o-xargs-bad-system-call#post8).

As a workaround, you can run Babashka inside `proot`, an user-space implementation of `chroot`. To do this, run:

```
$ pkg install proot
$ termux-chroot
$ ./bb
```

Note that only basic functionality was tested and this is completely unsupported.