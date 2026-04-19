# Welcome to the MockSSH Wiki

MockSSH is a powerful Python library and Domain Specific Language (DSL) designed to mock SSH servers and the commands they support. It is an essential tool for developers needing to emulate network devices (like Cisco IOS or F5 BIG-IP) or other operating systems for automation testing without requiring access to physical hardware.

## Key Features
*   **Modern Security**: Native support for `ssh-ed25519`, `ecdsa-sha2-nistp256`, and modern RSA signatures.
*   **Interactive Command Emulation**: Build complex, multi-step command flows with stateful interactions.
*   **Flexible APIs**: Use the Python API for deep integration or the Hy DSL for declarative server configurations.
*   **Test-Ready**: Includes a threaded server designed specifically for end-to-end unit testing.

## Navigation
*   **[Getting Started](getting-started/Installation.md)**
    *   [Installation](getting-started/Installation.md)
    *   [Hello World Mock](getting-started/Hello-World.md)
*   **[Core Architecture](core-architecture/Overview.md)**
*   **[Defining Commands](defining-commands/Base-SSHCommand.md)**
    *   [Base SSHCommand](defining-commands/Base-SSHCommand.md)
    *   [PromptingCommand](defining-commands/PromptingCommand.md)
    *   [ArgumentValidatingCommand](defining-commands/ArgumentValidatingCommand.md)
*   **[Integration & Testing](testing/Threaded-Server.md)**
*   **[The Hy DSL](hylang/LISP-on-Python.md)**
*   **[Developer Guide](developer/Developer-Guide.md)**
