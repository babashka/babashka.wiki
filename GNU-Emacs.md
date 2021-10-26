# Start a babashka nREPL server for the current project and connect to it

Similar to the `cider-jack-in-clj` function you can add the
following to your config to start an babashka nREPL server for the
current project and connect to it.

``` emacs-lisp
(defun cider-jack-in-babashka ()
  "Start an babashka nREPL server for the current project and connect to it."
  (interactive)
  (let* ((default-directory (project-root (project-current t)))
         (process-filter (lambda (proc string)
                           "Run cider-connect once babashka nrepl server is ready."
                           (when (string-match "Started nREPL server at .+:\\([0-9]+\\)" string)
                             (cider-connect-clj (list :host "localhost"
                                                      :port (match-string 1 string)
                                                      :project-dir default-directory)))
                           ;; Default behavior: write to process buffer
                           (internal-default-process-filter proc string))))
    (set-process-filter
       (start-file-process "babashka" "*babashka*" "bb" "--nrepl-server" "0")
       process-filter)))
```

# Emacs, Clomacs, Clojure and Babashka

The [Clomacs](https://github.com/clojure-emacs/clomacs) library allows comunication between elisp and a Clojure from a nrepl-server. This [repository](https://github.com/davidpham87/prelude/blob/749a2aa5101f7685542a0acf26d9435ce4027646/personal/clomacs/README.md) illustrate how Babashka could be leveraged to create elisp functions for converting between file formats or transform string inputs.
