# Feature list

Inspired by https://github.com/natesales/q#feature-comparison

## DNS RFCs

| RFC             | Supported?                       |
| --------------- | -------------------------------- |
| RFC1034 (TCP)   | Yes, `--tcp` or `+tcp`           |
| RFC7858 (TLS)   | Yes, `--tls` or `+tls`           |
| RFC8484 (HTTPS) | Yes, `--https` or `+https`       |
| RFC7858 (QUIC)  | Yes, `--quic` or `+quic`         |
| nil (DNSCrypt)  | Yes, `--dnscrypt` or `+dnscrypt` |

## Output Types

| Format         | Supported?           |
| -------------- | -------------------- |
| Dig-style      | Yes                  |
| Colours        | _**NO**_             |
| JSON           | Yes, `-j` or `+json` |
| XML <!--why--> | Yes, `-X` or `+xml`  |
| YAML (QUIC)    | Yes, `-y` or `+yaml` |

## Output options

| Toggle...  | Supported?                                |
| ---------- | ----------------------------------------- |
| Header     | No :(                                     |
| Question   | Yes, `--no-question` or `+noquestion`     |
| Answer     | Yes, `--no-answer` or `+noanswer`         |
| Authority  | Yes, `--no-authority` or `+noauthority`   |
| Additional | Yes, `--no-additional` or `+noadditional` |
| Statistics | Yes, `--no-statistics` or `+nostats`      |

## Query flags

| Flag | Supported? |
| ---- | ---------- |
| AA   | Yes        |
| AD   | Yes        |
| CD   | Yes        |
| RD   | Yes        |
| RA   | Yes        |
| QR   | Yes        |
| Z    | Yes        |
| TC   | Yes        |
| DO   | Yes        |
