# Caxa

With [caxa](https://github.com/leafac/caxa/issues/44#issuecomment-1046879087) it is possible to create a self-contained executable from your babashka project:

```
$ echo '(println "Hello world!")' > foo.clj
$ bash <(curl https://raw.githubusercontent.com/babashka/babashka/master/install) --version 0.7.6-SNAPSHOT --dir .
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