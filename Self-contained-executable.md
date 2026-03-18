# Self-contained executable from uberjar (recommended)

You can make a self-contained binary using an uberjar. This uberjar can be made with babashka itself, see the [uberjar section in the book](https://book.babashka.org/#_uberjar).
Given an uberjar `uber.jar` that works with `bb --jar uber.jar`, download a version of babashka from [Github releases](https://github.com/babashka/babashka/releases). Pick version 1.3.186 or later.

```
$ curl -sLO https://github.com/babashka/babashka/releases/download/v1.12.200/babashka-1.12.200-macos-aarch64.tar.gz
$ tar xzvf babashka-1.12.200-macos-aarch64.tar.gz
$ cat ./bb uber.jar > my-binary
$ chmod +x ./my-binary
```

Now you can run `./my-binary` which invokes the `-main` function of your uberjar. This is effectively the same as running `./bb --jar uber.jar` but all within one self-contained-binary.

Note that you can build a binary for every OS and architecture that babashka is available on by downloading the specific version of babashka, regardless of the machine OS/arch you are building on.

## Tasks

To package babashka tasks along with your self-contained binary, copy `bb.edn` on to your classpath to `META-INF/bb.edn`, so if the `"resources"` directory is on your classpath, copy it to `resources/META-INF/bb.edn`.
Then create a `-main` function which invokes your tasks:

``` clojure
(ns uber
  (:require [babashka.tasks :as tasks]))

(defn -main [task & args]
  (binding [*command-line-args* args]
    (tasks/run (symbol task))))
```

# Caxa (deprecated)

With [caxa](https://github.com/leafac/caxa/issues/44#issuecomment-1046879087) it is possible to create a self-contained executable from your babashka project:

```
$ echo '(println "Hello world!")' > foo.clj
$ bash <(curl https://raw.githubusercontent.com/babashka/babashka/master/install) --dir .
$ ./bb foo.clj
Hello world!
$ npx caxa --input . --output hello -- "{{caxa}}/bb" "{{caxa}}/foo.clj"
npx: installed 96 in 4.544s
$ ./hello
Hello world!
``` 

If your project contains dependencies you can first create an uberjar from your dependencies:

```
$ bb uberjar deps.jar
``` 

and then produce the executable including the dependencies like this:

```
$ npx caxa --input . --output hello -- "{{caxa}}/bb" "-cp" "{{caxa}}/deps.jar" "{{caxa}}/foo.clj"
```

Things to note:

- Make sure you split command line arguments into separate strings, like: `"-cp" "{{caxa/deps.jar}}"` and not like: `"-cp {{caxa/deps.jar}}"`.
- With `--input .` caxa will include everything in the current directory. If you run caxa multiple times, it will also include the binary that it wrote previously into the new binary resulting an unnecessarily big binary, so make sure to clean up each time.