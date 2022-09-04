# Doggo Compatibility

[Doggo](https://github.com/mr-karan/doggo) is another DNS tool

### Query Options

| Option               | Supported?                               |
| -------------------- | ---------------------------------------- |
| `-q`, `--query`      | Yes, 0.2.0 and newer                     |
| `-t`, `--type`       | Yes, as `-t`, `--qType`, 0.2.0 and newer |
| `-n`, `--nameserver` | No                                       |
| `-c`, `--class`      | Yes, 0.2.0 and newer                     |
| `-x`, `--reverse`    | Yes, 0.2.0 and newer                     |

### Resolver Options

| Option                         | Supported?           |
| ------------------------------ | -------------------- |
| `--strategy`                   | No, only random      |
| `--ndots`                      | No                   |
| `--search`                     | No                   |
| `--timeout`                    | Yes, 0.2.0 and newer |
| `--tls-hostname`               | Yes, 0.3.0 and newer |
| `--skip-hostname-verification` | Yes, 0.3.0 and newer |

### Output Options

| Option        | Supported?                         |
| ------------- | ---------------------------------- |
| `-J`, `-json` | Yes, `-j`,instead, 0.2.0 and newer |
| `--short`     | Yes, 0.2.0 and newer               |
| `--color`     | NO                                 |
| `--debug`     | No, use `-v` for verbosity instead |
| `--time`      | No                                 |
