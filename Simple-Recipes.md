A page with some simple, common tasks.

### Batch image conversion

Batch convert a directory of images from one format to another with Imagemagick convert.

In this case we want to convert some old PCX files from DOS, whose names are capitalized, into png files with lower-case names.

This example illustrates : 

- grabbing a collection of filenames sent via a glob (and received in the script with the name `*command-line-args*`)
- using `sh` to run an external shell command
- standard Clojure string processing, as available within your script

Save the following in a file called `convert.clj` 

```
#!/usr/bin/env bb

(require 
  '[clojure.java.shell :refer [sh]]
  '[clojure.string :as string])


(doseq [f *command-line-args*]
  (let [root (-> f (string/split #"\.") first string/lower-case)
        (sh "convert" f "-resize" "200%" (str root ".png"))
  ))
```
And run with 

    ./convert.clj *PCX

### Local Editor, Server REPL

In this recipe, we use `ssh` to run an nrepl instance on a remote server.  This allows you to evaluate code on the server while using an editor/IDE on your local machine.

You must have `ssh` access to the remote server, and Babashka must be installed there.

```
echo "1777" > .nrepl-port
ssh -t -L1777:localhost:1667 my-host bb nrepl-server
rm .nrepl-port
```

The above `ssh` command connects to `my-host` and runs the Babashka nrepl server there.  The `-L1777:localhost:1667` parameter connects port 1777 on the local machine to the Babashka REPL on the server.  We also write the port number to `.nrepl-port` so that your editor/IDE knows how to connect.  Finally, the `-t` parameter is required so that terminating the `ssh` connection also terminates the REPL.