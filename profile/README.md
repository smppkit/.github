<p align="center">
  <img src="https://raw.githubusercontent.com/smppkit/.github/main/profile/logo.svg" width="120" alt="smppkit logo">
</p>

<h1 align="center">smppkit</h1>

<p align="center">
  <b>Simple, testable SMPP for Rust.</b><br>
  Client, server and built-in mock SMSC, for SMPP 3.3, 3.4 and 5.0.
</p>

<p align="center">
  <a href="https://crates.io/crates/smppkit"><img src="https://img.shields.io/crates/v/smppkit.svg" alt="crates.io"></a>
  <a href="https://docs.rs/smppkit"><img src="https://img.shields.io/docsrs/smppkit" alt="docs.rs"></a>
  <a href="https://github.com/smppkit/smppkit/actions/workflows/ci.yml"><img src="https://github.com/smppkit/smppkit/actions/workflows/ci.yml/badge.svg" alt="CI"></a>
</p>

SMPP is the protocol that applications use to send SMS through an operator or an
aggregator. [smppkit](https://github.com/smppkit/smppkit) is an open source Rust library
to speak it, and to test your code without a real SMSC.

- **Client**: send messages and receive delivery receipts with `async`/`await`. Long messages, encodings and reconnection are handled.
- **Mock SMSC**: runs inside `cargo test`, or from the command line for an application in any language.
- **Server**: write your own SMSC by implementing one trait.
- **Small**: tokio is the only dependency unless you need TLS. No `unsafe`.

## New to SMPP? Watch the basics

<p align="center">
  <a href="https://youtu.be/uUJlSHH1l-I">
    <img src="https://raw.githubusercontent.com/smppkit/.github/main/profile/video.png" width="640" alt="Watch the video on YouTube: SMPP, the basics">
  </a>
</p>

In 8 minutes: who talks to whom, the bind, what is inside a PDU, `submit_sm`, why a text
holds 160 characters or 70, and delivery receipts.

## Get started

```sh
cargo add smppkit
```

[Quick start](https://github.com/smppkit/smppkit#quick-start) ·
[API documentation](https://docs.rs/smppkit) ·
[Examples](https://github.com/smppkit/smppkit/tree/main/crates/smppkit/examples) ·
[Report an issue](https://github.com/smppkit/smppkit/issues)
