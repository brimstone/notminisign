# notminisign

A small command-line tool for generating Ed25519 key pairs and signing
and verifying files with them. Keys and signatures are encoded as
base58check strings (version byte `0`).

It was primarily designed for use with
[github.com/brimstone/pcd](https://github.com/brimstone/pcd).

This is not a replacement for
[minisign](https://github.com/jedisctoo/minisign): it does not use
minisign's file formats or key-file layout. It signs the raw file
contents directly.

## Requirements

- Go 1.27 or later (see `go.mod`).

## Build

```sh
go build -v -o notminisign .
```

Or, using the provided `Makefile` (which builds inside a Docker
container):

```sh
make notminisign
```

## Usage

### Generate a key pair

```sh
notminisign genkey
```

Prints `PUBLIC=<key>` and `SECRET=<key>` to stdout. With `-p` and
`-s`, the keys are written to files instead:

```sh
notminisign genkey -p public.key -s secret.key
```

### Sign a file

```sh
notminisign sign -i <file> -s <secret-key>
```

`-s` accepts either the secret key itself or the path to a file
containing it. Prints `SIGNATURE=<signature>` to stdout, or writes
the signature to a file with `-o`:

```sh
notminisign sign -i <file> -s secret.key -o <file>.sig
```

### Verify a signature

```sh
notminisign verify -i <file> -p <public-key> -s <signature>
```

`-p` and `-s` accept either the value itself or the path to a file
containing it. Prints `Signature verification passed` on success, or
an error if verification fails.

## Commands

| Command  | Flags                                        | Description                          |
|----------|----------------------------------------------|--------------------------------------|
| `genkey` | `-p, --public`  `-s, --secret`               | Generate an Ed25519 key pair         |
| `sign`   | `-i, --input` `-o, --output` `-s, --secret`  | Sign a file                          |
| `verify` | `-i, --input` `-p, --public` `-s, --sig`     | Verify a file's signature            |

## License

GNU Affero General Public License v3 or later — see [LICENSE](LICENSE).
