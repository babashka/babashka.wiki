# Start a babashka nREPL server for the current project and connect to it

Similar to the `cider-jack-in-clj` function you can add the
following to your config to start an babashka nREPL server for the
current project and connect to it.

(Code from [corgi](https://github.com/lambdaisland/corgi-packages/blob/main/corgi-clojure/corgi-clojure.el#L192-L211))

``` emacs-lisp
(defun cider-jack-in-babashka (&optional project-dir)
    "Start a utility CIDER REPL backed by Babashka, not related to a specific project."
    (interactive)
    (lexical-let ((project-dir (or project-dir (project-root (project-current t)))))
      (nrepl-start-server-process
       project-dir
       "bb --nrepl-server 0"
       (lambda (server-buffer)
         (cider-nrepl-connect
          (list :repl-buffer server-buffer
                :repl-type 'clj
                :host (plist-get nrepl-endpoint :host)
                :port (plist-get nrepl-endpoint :port)
                :project-dir project-dir
                :session-name "babashka"
                :repl-init-function (lambda ()
                                      (setq-local cljr-suppress-no-project-warning t
                                                  cljr-suppress-middleware-warnings t)
                                      (rename-buffer "*babashka-repl*"))))))))
```

# Using Builtin cider-jack-in-universal

Cider also supports an interactive universal method of connecting to a babashka project with [Universal Jack In](https://docs.cider.mx/cider/basics/up_and_running.html#universal-jack-in). A TLDR from the docs would use their example and bind `F12` to jack-in to a Babashka repl with the following snippet.

``` emacs-lisp
(global-set-key (kbd "<f12>") (lambda ()
                                (interactive)
                                (cider-jack-in-universal 3)))
```

# Emacs, Clomacs, Clojure and Babashka

The [Clomacs](https://github.com/clojure-emacs/clomacs) library allows comunication between elisp and a Clojure from a nrepl-server. This [repository](https://github.com/davidpham87/prelude/blob/749a2aa5101f7685542a0acf26d9435ce4027646/personal/clomacs/README.md) illustrate how Babashka could be leveraged to create elisp functions for converting between file formats or transform string inputs.
