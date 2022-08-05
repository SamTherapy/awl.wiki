# Dog Compatibility

[Dog](https://github.com/ogham/dog) is another DNS tool

### Query Options

| Option           | Supported?           |
| ---------------- | -------------------- |
| -q, --query      | Yes, 0.2.0 and newer |
| -t, --type       | Yes, 0.2.0 and newer |
| -n, --nameserver | No                   |
| --class          | Yes, 0.2.0 and newer |

### Sending Options

| Option | Supported?                |
| ------ | ------------------------- |
| --edns | No, follows dig instead   |
| --txid | No                        |
| -Z     | No, This isn't documented |

### Protocol Options

| Option      | Supported?                       |
| ----------- | -------------------------------- |
| -U, --udp   | Default, no                      |
| -T, --tcp   | Yes, --tcp only: 0.2.0 and newer |
| -S, --tls   | Yes, -T, --tls:0.2.0 and newer   |
| -H, --https | Yes, 0.2.0 and newer             |

### Output Options

| Option            | Supported?                                   |
| ----------------- | -------------------------------------------- |
| -1, --short       | Yes, -s. --short, +short: 0.2.0 and newer    |
| -J, --json        | Yes, -j, --json, +json: Yes, 0.2.0 and newer |
| --color, --colour | NO                                           |
| --seconds         | No                                           |
| --time            | No                                           |

(Meta options omitted)
