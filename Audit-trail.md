> Diese Seite auf Deutsch: [[Nachweis|Nachweis]]

# Audit trail

> **In short**
> - Every decision is a signed event in a chain. A later change is noticed.
> - **Timestamps** from an independent service prove when a state existed.
> - The **verification tool** checks a reproduction package or a review file without the app.

![The Audit trail area](images/en/nachweis.png)

## Checking the hash chains

In the **Audit trail** area, **“Check now”** checks the checksum, signature and gapless sequence of every event. This takes a few seconds.

## Timestamps

The signatures prove **who** decided. The times, however, come from the team's computers. A timestamping service following RFC 3161 confirms from outside that a state existed at a point in time.

1. Under **Settings → Timestamps**, enter the address of a service, for instance that of your institution or its research network. The app does not come with one.
2. Stamping happens in reviews you own: when the protocol is registered, when a stage is closed, before a reproduction package and at the press of a button.

Only a hash value goes to the service, no content. A failed stamp never blocks the work; the app obtains it later.

A timestamp can be saved as a `.tst` file and checked independently, for example with `openssl ts -verify`.

## The verification tool

`ort-verify` is a small program for the command line (macOS, Linux, Windows). It checks a reproduction package or a review file without the app being installed:

```
ort-verify reproduktionspaket-2026-12-10/
ort-verify --owner-key <fingerprint> --lang en paket.ortpub
```

It checks hashes, signatures, chains, rights and rules, recomputes the numbers of the flow diagram and names the deviations from the protocol. With `--owner-key` and `--member-key` it additionally checks that the keys match the fingerprints the team has published.

| Result | Meaning |
|---|---|
| Return value 0 | everything in order |
| 1 | a check has failed |
| 2 | the file could not be read |

The verification tool is produced with every build of the project: as the artefacts `ort-verify-macos`, `ort-verify-linux` and `ort-verify-windows` on the runs under [Actions](https://github.com/dozwa/lamella/actions), or built yourself with `cargo build -p ort-verify --release`.

## What the audit trail does not do

- It shows that nothing was changed **afterwards**. It does not show whether a decision was right in substance.
- A timestamp proves that a state existed **at the latest** at a point in time. The app does not check the chain of certificates up to a root.
