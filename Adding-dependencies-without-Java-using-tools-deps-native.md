The following adds dependencies to a babashka script using [tools-deps-native](https://github.com/babashka/tools-deps-native).
This should be considered experimental.

``` clojure
(require '[babashka.pods :as pods]
         '[babashka.fs :as fs]
         '[clojure.edn :as edn]
         '[clojure.java.io :as io])

(def lazy-create-basis
  (delay
    (pods/load-pod 'org.babashka/tools-deps-native "0.1.0")
    (requiring-resolve 'clojure.tools.deps/create-basis)))

(require '[babashka.classpath :as cp])

(defn cksum
  [deps]
  (let [hashed (.digest (java.security.MessageDigest/getInstance "MD5")
                        (.getBytes (str deps)))
        sw (java.io.StringWriter.)]
    (binding [*out* sw]
      (doseq [byte hashed]
        (print (format "%02X" byte))))
    (str sw)))

(defn add-deps [deps]
  (let [hash (cksum deps)
        hash-file (fs/file (System/getProperty "user.home") ".babashka"  ".cpcache" (str hash ".cp.edn"))
        cp (if (fs/exists? hash-file)
             (edn/read-string (slurp hash-file))
             (let [cp (->> (@lazy-create-basis {:project
                                               `{:aliases {:my-deps {:replace-deps ~deps
                                                                     :replace-paths []
                                                                     :classpath-overrides {org.clojure/spec.alpha ""
                                                                                           org.clojure/core.specs.alpha ""
                                                                                           org.clojure/clojure ""}}}}
                                               :aliases [:my-deps]})
                           :classpath-roots)]
               (io/make-parents hash-file)
               (spit hash-file cp)
               cp))]
    (run! cp/add-classpath cp)))

(add-deps '{medley/medley {:mvn/version "1.4.0"}})

(require '[medley.core :as medley])

(prn (medley/find-first odd? [2 3 1]))
```