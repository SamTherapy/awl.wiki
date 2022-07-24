# Installing

## From releases

Binaries for the major operating systems can be found at [https://git.froth.zone/sam/awl/releases](https://git.froth.zone/sam/awl/releases).

## From source
Dependencies:
 * Go >= 1.18
 * GNU Make (optional, for makefile)
 * Plan 9 Mk (optional, for makefile)
 * scdoc (optional, for the manpage)

### go install

Running Go >= 1.18:
```sh
go install git.froth.zone/sam/awl@latest
```
will install to your $GOPATH

## From repo
A GNU makefile and Plan 9 mkfile are provided:
```sh
[g]make install
```
```rc
mk install
```

For the documentation:
```sh
[g]make install_doc
```
```rc
mk install_doc
```
