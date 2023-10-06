This page translates common operations in bash with the equivalent in babashka. Examples below use [shell](https://book.babashka.org/#_shell) which executes a subprocess synchronously. `shell` is available as a top-level fn for [tasks](https://book.babashka.org/#tasks). For bb scripts, refer it in with `(require '[babashka.process :refer [shell]])`.

## Environment Variable

* **bash**: `$FOO`
* **bb**: `(System/getenv "FOO")`

## And Operator
* **bash**: `foo && bar`
* **bb**: `(shell "foo") (shell "bar")`

## Or operator
* **bash**: `foo || bar`
* **bb**: `(or (try (zero? (:exit (shell {:continue true} "foo"))) (catch Exception _ nil)) (shell "bar"))`

## Pipe Operator
* **bash**: `echo hello | cat`
* **bb**: `(-> (shell {:out :string} "echo hello") (shell "cat"))`

## Save Command Result
* **bash**: `entries=$(ls)`
* **bb**: `(def entries (shell {:out :string} "ls"))`

## Change Directory
* **bash**: `cd foo && install.sh`
* **bb**: `(shell {:dir "foo"} "install.sh")`
* This isn't quite the same as the bash version will stay in the new directory.

## Create a File
* **bash**: `ls > result.txt`
* **bb**: `(shell {:out "result.txt"} "ls")`

## Append a File
* **bash**: `ls >> file.txt`
* **bb**: `(spit "file.txt" (:out (shell {:out :string} "ls") :append true)`

## File Predicates
* **bash**: `test ...`
* **bb**: See [babashka.fs](https://babashka.org/fs/) predicates e.g. `fs/directory?`


## Arguments to a task
* **bash**: `$@`
* **bb**: `*command-line-args*`

## Current process executable

* **bash**: `$BASH`
* **bb**: `(-> (java.lang.ProcessHandle/current) .info .command .get)`

## Path to main script

* **bash**: `$0`
* **bb**: `(System/getProperty "babashka.file")` (Not set for tasks)

## Path to current file

* **bash**: `$BASH_SOURCE`
* **bb**: `*file*`

## Run script piped from STDIN
* **bash**: `bash -s < script.sh`
* **bb**: `bb -e '(load-string (slurp *in*))' < script.clj`

## Run local script on remote server (bb installed)

* **bash**: `ssh user@remotehost 'bash -s' < script.sh`
* **bb**: `ssh user@remotehost "bb -e '(load-string (slurp *in*))'" < script.clj`

Note: if you need to use stdin for `sudo`, use this instead:

* **bb**: `SCRIPT=$(cat script.clj) && ssh -t user@remotehost "bb -e '$SCRIPT'"`

TODO:
- Redirect stderr and input
- set -e and other options
- functions
- for, while, etc.
- option parsing

