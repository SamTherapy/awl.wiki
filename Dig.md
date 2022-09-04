# Dig Compatibility

awl is designed to be compatible with dig.

Flags and `-flags` taken from the
[OpenBSD manpage](https://man.openbsd.org/dig.1)

## Regular POSIX flags

| Flag | Supported              |
| ---- | ---------------------- |
| `-4` | Yes, 0.2.0 and newer   |
| `-6` | Yes, 0.2.0 and newer   |
| `-b` | No                     |
| `-c` | Yes, 0.2.0 and newer   |
| `-f` | No                     |
| `-h` | Yes, 0.2.0 and newer   |
| `-i` | No, obsolete           |
| `-k` | No                     |
| `-p` | Yes, 0.2.0 and newer   |
| `-q` | Yes, 0.2.0 and newer   |
| `-t` | Yes, 0.2.0 and newer   |
| `-u` | No, automatically done |
| `-x` | Yes, 0.2.0 and newer   |
| `-y` | No                     |

## Dig +[no]flags

| d-opt             | Supported                           |
| ----------------- | ----------------------------------- |
| `+[no]aaflag`     | Yes, 0.2.0 and newer                |
| `+[no]aaonly`     | Yes, 0.2.0 and newer                |
| `+[no]additional` | Yes, 0.2.0 and newer                |
| `+[no]adflag`     | Yes, 0.2.0 and newer                |
| `+[no]all`        | Yes,                                |
| `+[no]adflag`     | Yes, 0.2.0 and newer                |
| `+[no]authority`  | Yes, 0.2.0 and newer                |
| `+[no]badcookie`  | No                                  |
| `+[no]besteffort` | No                                  |
| `+bufsize`        | Yes, 0.3.0 and newer                |
| `+[no]cdflag`     | Yes, 0.2.0 and newer                |
| `+[no]class`      | Yes                                 |
| `+[no]cmd`        | No                                  |
| `+[no]comments`   | Yes,                                |
| `+[no]cookie`     | Yes,                                |
| `+[no]crypto`     | No                                  |
| `+[no]defname`    | No                                  |
| `+[no]dnssec`     | Yes, 0.2.0 and newer                |
| `+[no]domain`     | No                                  |
| `+[no]edns`       | Yes, setting versions as well       |
| `+ednsflags`      | Yes, 0.3.0 and newer                |
| `+[no]expire`     | Yes, not displayed                  |
| `+[no]fail`       | No, will not query more on SERVFAIL |
| `+[no]idnin`      | Yes, automatically (no flag set)    |
| `+[no]idnout`     | Yes                                 |
| `+[no]ignore`     | Yes, 0.2.0 and newer                |
| `+[no]keepopen`   | Yes, 0.3.0 and newer                |
| `+[no]multiline`  | No                                  |
| `+ndots`          | No                                  |
| `+[no]nsid`       | Yes, 0.3.0 and newer                |
| `+[no]nssearch`   | No                                  |
| `+[no]onesoa`     | No                                  |
| `+[no]opcode`     | No                                  |
| `+[no]qr`         | Yes, 0.3.0 and newer                |
| `+[no]question`   | Yes, 0.2.0 and newer                |
| `+[no]rdflag`     | Yes, 0.2.0 and newer                |
| `+[no]recurse`    | Yes, 0.2.0 and newer                |
| `+retry`      | Yes, 0.2.0 and newer                |
| `+[no]rrcomments` | No                                  |
| `+[no]search`     | No                                  |
| `+[no]short`      | Yes, 0.2.0 and newer                |
| `+[no]showsearch` | No                                  |
| `+[no]split`      | No                                  |
| `+[no]stats`      | Yes, 0.2.0 and newer                |
| `+[no]subnet`     | Yes, 0.3.0 and newer                |
| `+[no]tcp`        | Yes, 0.2.0 and newer                |
| `+timeout`        | Yes, 0.2.0 and newer                |
| `+[no]trace`      | No                                  |
| `+tries`          | Yes, 0.2.0 and newer                |
| `+[no]ttlid`      | Yes                                 |
| `+[no]ttlunits`   | Yes                                 |
| `+[no]vc`         | Yes, 0.2.0 and newer                |
