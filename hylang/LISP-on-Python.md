# The Hy DSL

MockSSH includes a Domain Specific Language (DSL) built on **Hy** (a LISP dialect that compiles to Python bytecode). This allows you to define mock servers in a declarative style that resembles a configuration file rather than a script.

## LISP on Python
Because Hy is fully integrated with Python, the DSL has direct access to the entire `MockSSH` library while providing a cleaner syntax for nested command definitions.

## Key Macros

### `mock-ssh`
The top-level macro used to launch a server.

```clojure
(mock-ssh :users {"admin" "1234"}
          :host "127.0.0.1"
          :port 2222
          :prompt "hostname>"
          :commands [...])
```

### `command`
Defines a standard `ArgumentValidatingCommand`.

```clojure
(command :name "wr"
         :type "write"
         :on-success ["write" "[OK]"]
         :on-failure ["write" "Usage: wr m"])
```

### `prompting-command`
Defines a `PromptingCommand` flow.

```clojure
(prompting-command :name "enable"
                   :output "Password: "
                   :required-input "secret"
                   :on-success ["prompt" "admin#"]
                   :on-failure ["write" "Denied."])
```
