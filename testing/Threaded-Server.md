# Integration & Unit Testing

MockSSH was designed with automated testing in mind. Its primary strength is the ability to run a mock SSH server in a separate thread within your test suite, allowing for true end-to-end verification of your automation logic.

## The Threaded Server

Unlike `runServer`, which blocks the main thread, `startThreadedServer` launches the Twisted reactor in a background thread.

### Basic Usage

```python
import MockSSH

# Start the server
server_port = MockSSH.startThreadedServer(
    commands,
    prompt="hostname>",
    interface="127.0.0.1",
    port=9999,
    **users
)

# ... run your tests ...

# Stop the server
MockSSH.stopThreadedServer(server_port)
```

## Reactor Lifecycle
Twisted's reactor has a critical limitation: **it cannot be restarted**. 

To handle this in a test suite, MockSSH recommends:
1.  Starting the reactor once at the beginning of the test session.
2.  Using `server_port.stopListening()` (wrapped in `stopThreadedServer`) to close specific ports between tests without stopping the global reactor.
