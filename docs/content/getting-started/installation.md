---
title: "Installation"
description: "Install f1000 from a release, with go install, or from source."
weight: 20
---

## Prebuilt binaries

Every [release](https://github.com/tamnd/f1000-cli/releases) carries archives for Linux, macOS,
and Windows on amd64 and arm64, plus deb, rpm, and apk packages for Linux.
Download, unpack, put `f1000` on your `PATH`, done. The `checksums.txt`
on each release is signed with keyless [cosign](https://docs.sigstore.dev/) if
you want to verify before running.

## With Go

```bash
go install github.com/tamnd/f1000-cli/cmd/f1000@latest
```

That puts `f1000` in `$(go env GOPATH)/bin`, which is `~/go/bin` unless
you moved it. Make sure that directory is on your `PATH`.

## From source

```bash
git clone https://github.com/tamnd/f1000-cli
cd f1000-cli
make build        # produces ./bin/f1000
./bin/f1000 version
```

## Container image

```bash
docker run --rm ghcr.io/tamnd/f1000:latest --help
```

## Checking the install

```bash
f1000 version
```

prints the version and exits.
