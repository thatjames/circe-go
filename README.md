# circe

[![CI](https://github.com/thatjames/circe-go/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/thatjames/circe-go/actions/workflows/ci.yml)
[![Vulnerabilities](https://github.com/thatjames/circe-go/actions/workflows/vuln.yml/badge.svg?branch=main)](https://github.com/thatjames/circe-go/actions/workflows/vuln.yml)
[![Go Reference](https://pkg.go.dev/badge/github.com/thatjames/circe-go.svg)](https://pkg.go.dev/github.com/thatjames/circe-go)
[![Lint](https://github.com/thatjames/circe-go/actions/workflows/lint.yml/badge.svg?branch=main)](https://github.com/thatjames/circe-go/actions/workflows/lint.yml)
[![Release](https://img.shields.io/github/v/release/thatjames/circe-go)](https://github.com/thatjames/circe-go/releases/latest)
[![Go version](https://img.shields.io/github/go-mod/go-version/thatjames/circe-go)](go.mod)
[![License: MIT](https://img.shields.io/github/license/thatjames/circe-go)](LICENSE)

## Important Notice

This is **NOT** an official Google tool, it is only based off of Google's APIs. I am just some dude, use your common sense when using random internet software.

## AI Disclosure

Every line of code (for all intents and purposes) was written by claude. I am a senior engineer and I am fully responsible for the code in this repository. Claude may have typed it, but I made the decisions. 

## What is circe?

`circe` is a command-line tool for [Tink](https://developers.google.com/tink)
keysets, written in Go on [tink-go](https://github.com/tink-crypto/tink-go).
It does what Tink's `tinkey` does: create and manage keysets, inspect and
convert them, and keep them encrypted with a key in GCP KMS, AWS KMS or
HashiCorp Vault. It also uses them: it encrypts, decrypts, signs,
verifies and computes MACs and PRFs with every Tink primitive, in Tink's
wire format.

## Tink's API, not Java tinkey's CLI

circe follows the Tink API, Tink's JSON and binary keyset formats and
Tink's key template names. A keyset written by circe can be read by any
Tink library, and the other way round. circe's commands and flags may
differ from those of the Java `tinkey` CLI. Where there is no reason to
differ, they keep tinkey's names.

## Install

circe supports Linux and macOS.

### With Go

```sh
go install github.com/thatjames/circe-go/cmd/circe@latest
```

Note the `/cmd/circe`: the module root is the library, not the command,
so `go install github.com/thatjames/circe-go@latest` fails with "not a
main package". The binary lands in `$(go env GOPATH)/bin` (usually
`~/go/bin`), which must be on your `PATH`. Building needs Go 1.27 or
later; circe is pure Go (`CGO_ENABLED=0`). Pin a version with
`@vX.Y.Z` in place of `@latest`.

### Without Go

Each [release](https://github.com/thatjames/circe-go/releases/latest)
has a static binary for linux and darwin, amd64 and arm64, as
`circe_<version>_<os>_<arch>.tar.gz` (version without the `v`), with
SHA-256 sums in `checksums.txt`:

```sh
VERSION=1.0.2 OS=linux ARCH=amd64
curl -fsSLO https://github.com/thatjames/circe-go/releases/download/v${VERSION}/circe_${VERSION}_${OS}_${ARCH}.tar.gz
curl -fsSLO https://github.com/thatjames/circe-go/releases/download/v${VERSION}/checksums.txt
sha256sum --ignore-missing -c checksums.txt   # macOS: shasum -a 256 --ignore-missing -c checksums.txt
tar -xzf circe_${VERSION}_${OS}_${ARCH}.tar.gz circe
install -m 0755 circe ~/.local/bin/   # or any directory on your PATH
```

## Usage

```sh
circe list-key-templates                                  # Tink template names
circe create-keyset --key-template AES256_GCM --out ks.json
circe list-keyset --in ks.json                            # key IDs, types, statuses; no key material
circe convert-keyset --in ks.json --out ks.bin --out-format binary

# Rotate: add a key, then make it the primary.
circe add-key --key-template AES256_GCM --in ks.json --out ks2.json
circe promote-key --key-id 1234567 --in ks2.json --out ks3.json
circe disable-key --key-id 7654321 --in ks3.json --out ks4.json   # also enable-key, delete-key

# The public half of a signature, hybrid or JWT signature keyset.
circe create-keyset --key-template ED25519 --out priv.json
circe create-public-keyset --in priv.json --out pub.json
```

### Encrypted keysets

Every command takes `--master-key-uri` (and `--credential`, a credentials
file) to read and write keysets encrypted with a KMS key, as Tink does:

```sh
circe create-keyset --key-template AES256_GCM \
  --master-key-uri gcp-kms://projects/p/locations/global/keyRings/r/cryptoKeys/k --out ks.json
circe list-keyset --in ks.json --master-key-uri gcp-kms://projects/p/locations/global/keyRings/r/cryptoKeys/k

# Move a keyset to another KMS key, or out of KMS (omit --new-master-key-uri).
circe convert-keyset --in ks.json --master-key-uri gcp-kms://... \
  --new-master-key-uri aws-kms://arn:aws:kms:eu-west-1:111122223333:key/... --out ks-aws.json
```

| Backend | URI | Credentials without `--credential` |
|---------|-----|------------------------------------|
| GCP KMS | `gcp-kms://projects/.../cryptoKeys/...` | Application Default Credentials |
| AWS KMS | `aws-kms://arn:aws:kms:...` | the AWS SDK default chain, with the profile `AWS_PROFILE` names |
| HashiCorp Vault | `hcvault://host:8200/transit/keys/<name>` | `VAULT_TOKEN` (token auth only) |

AWS uses the profile named by `AWS_PROFILE` (else `default`) from
`~/.aws/config` and `~/.aws/credentials`, SSO and assume-role profiles
included, as the AWS CLI does. The region comes from the key URI.
`--credential` takes either a CSV file of access keys as the IAM console
downloads it, or a shared credentials/config file. From a shared file
circe uses the `AWS_PROFILE` profile (else `default`), and a profile
missing from that file is an error:

```sh
AWS_PROFILE=prod circe list-keyset --in ks.json --master-key-uri aws-kms://arn:aws:kms:eu-west-1:111122223333:key/...
```

For GCP, `--credential` takes a service account key file or an
authorized-user file (`"type": "service_account"` or
`"authorized_user"`). Impersonated-service-account and external-account
(workload identity federation) configurations load only through
Application Default Credentials (`GOOGLE_APPLICATION_CREDENTIALS`).

`convert-keyset` reads both `--credential` and `--new-credential` with
the same `AWS_PROFILE`. To move a keyset between two AWS profiles, pass
each side its own file.

### Files and errors

Keysets are read from `--in` (default stdin) and written to `--out`
(default stdout) in Tink's `json` or `binary` format (`--in-format`,
`--out-format`). `--out` never overwrites an existing file. Errors exit
1; usage errors exit 2.

## Primitive commands

There is one command group per Tink primitive: `circe <primitive>
<operation>`. On these commands `--keyset` names the keyset (with
`--keyset-format`, `--master-key-uri` and `--credential` as above; the
keyset is only read), `--in` is the data (default stdin) and `--out` the
result (default stdout, never overwritten, mode 0600).

```sh
# AEAD and deterministic AEAD, with optional --associated-data or --associated-data-file.
circe aead encrypt --keyset aead.json --in secret.txt --out secret.enc
circe aead decrypt --keyset aead.json --in secret.enc
circe daead encrypt --keyset siv.json --associated-data users --encoding base64 <<< 'alice@example.com'

# Streaming AEAD for files of any size, in constant memory. Raw bytes only.
circe streaming-aead encrypt --keyset stream.json --in backup.tar --out backup.tar.enc

# MAC and PRF.
circe mac compute --keyset mac.json --in config.yaml --encoding hex > config.tag
circe mac verify --keyset mac.json --in config.yaml --tag config.tag --encoding hex
circe prf compute --keyset prf.json --output-length 16 --encoding hex <<< 'user-42'

# Signature: sign with the private keyset, verify with the public one.
circe signature sign --keyset priv.json --in release.tar --out release.sig
circe signature verify --keyset pub.json --in release.tar --signature release.sig

# Hybrid: encrypt to the public keyset, decrypt with the private one.
circe hybrid encrypt --keyset hpke-pub.json --context-info svc --in token.txt --out token.enc
circe hybrid decrypt --keyset hpke-priv.json --context-info svc --in token.enc

# JWT: claims JSON in, a compact JWT out; verify prints the verified claims.
echo '{"iss":"circe","aud":"svc","exp":1893456000}' | circe jwt-mac compute --keyset hs256.json > token.jwt
circe jwt-mac verify --keyset hs256.json --in token.jwt --expected-issuer circe --expected-audience svc
circe jwt-signature sign --keyset es256-priv.json --in claims.json > token.jwt
circe jwt-signature verify --keyset es256-pub.json --in token.jwt --expected-issuer circe --ignore-audiences
```

`--encoding raw|base64|hex` (default `raw`) is the encoding of the bytes
Tink makes: ciphertexts, tags, signatures and PRF output, both as output
and as the input of decrypt and verify. Encoded output ends in a newline.
Verify commands print nothing on success. Signature verify, hybrid
encrypt and JWT signature verify take only a public keyset; make it with
`circe create-public-keyset`.

Exit codes:

| Code | Meaning |
|------|---------|
| 0 | Success; for verify, the tag, signature or token is valid. |
| 1 | An error: unreadable keyset, a keyset of the wrong primitive or kind, bad encoding, I/O. |
| 2 | A usage error: unknown command or flag, a missing required flag. |
| 3 | The data did not decrypt or verify. |

So a script can tell an invalid signature from a broken call:

```sh
if circe signature verify --keyset pub.json --in release.tar --signature release.sig; then ...
```

`streaming-aead decrypt` to stdout writes plaintext as it goes. When the
stream turns out to be tampered with, the command exits 3, but the
plaintext it already wrote cannot be taken back. Decrypt to a file with
`--out` when that matters: the file appears only when the whole stream
has decrypted.

## Licence

MIT, see [LICENSE](LICENSE).
