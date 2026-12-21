# rattle-http2

Sans-I/O **RFC 9113 HTTP/2** binary framing, stream & connection flow-control state machine, and **RFC 7541 HPACK** header compression written in pure Rattle (`x86_64-linux`, Bazel `9.3.1`).

## Features

- **RFC 9113 Binary Framing**: Streaming 9-byte frame parser & encoder (`DATA`, `HEADERS`, `PRIORITY`, `RST_STREAM`, `SETTINGS`, `PUSH_PROMISE`, `PING`, `GOAWAY`, `WINDOW_UPDATE`, `CONTINUATION`) with strict stream-ID and frame-size enforcement.
- **RFC 7541 HPACK**: Full 61-entry static table, bounded FIFO dynamic table with size updates, prefix integer codec, and full 257-symbol RFC 7541 Appendix B Huffman encoder & decoder.
- **Sans-I/O `H2ClientConn`**: Connection preface, automatic `SETTINGS`/`PING` ACKs, flow-control window accounting, and multiplexed HTTP/2 & gRPC stream helpers.
