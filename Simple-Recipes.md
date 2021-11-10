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

