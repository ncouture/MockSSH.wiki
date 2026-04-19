# Advanced Configuration

## Security & Crypto

MockSSH prioritizes modern security defaults. By default, it generates and supports the following host key algorithms:
*   `ssh-ed25519`
*   `ecdsa-sha2-nistp256`
*   `rsa-sha2-256`
*   `rsa-sha2-512`

### Managing Host Keys
The `getHostKeys(keypath)` function automatically generates missing keys in the specified directory. This ensures that your mock server has a persistent identity across restarts if desired.

### Disabling Weak Protocols
MockSSH explicitly disables legacy protocols like `ssh-rsa` (SHA-1) and `diffie-hellman-group-exchange-sha1` to align with modern OpenSSH client requirements.

## Dynamic Prompts
You can change the shell prompt dynamically within a command by modifying `instance.protocol.prompt`. This is useful for simulating state changes (e.g., entering "configure terminal" mode).

```python
def enter_config_mode(instance):
    instance.protocol.prompt = "hostname(config)# "
```
