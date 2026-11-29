# Changelog

All notable changes to irc-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.2

### Changed

- The private `hex_value` of `ircsupport` is `ascii.hex_value`, 12 lines; the device image of the probe is 24 bytes smaller.  No signature or answer of the package changed.
- The toolchain floor is 0.26.3, the release that has these calls.

## 0.1.1

### Changed

- The README program calls `irc_connect`, `irc_join`, `irc_privmsg` and its `hear` function without a binding.  No signature of the package changed.

## 0.1.0

The first release.

### Added

- **`ircwire`**, the message form of RFC 1459 and RFC 2812 with the IRCv3
  message tags, on fixed buffers and with no allocation: `IrcMsg`, the line
  assembler `irc_feed`, `irc_parse`, the accessors for the command, the
  numeric, the parameters, the prefix and the tags (escapes undone, the last
  of a repeated key counting), and `IrcTx`, the queue that lines are built in
  with their tags, prefix, command and parameters, all or nothing.
- **`ircmap`**, the case mappings `ascii`, `rfc1459` and `rfc1459-strict`, name
  comparison, the nickname rule of RFC 2812, and the match of a mask with `*`
  and `?`.
- **`ircnum`**, the numeric replies a client needs, as constants.
- **`ircsupport`**, the RPL_ISUPPORT tokens PREFIX, CHANTYPES, CHANMODES,
  NICKLEN, NETWORK and CASEMAPPING, with `\xHH` escapes and the `-` form, and
  the group of a channel mode.
- **`ircmode`**, the mode string of a MODE message, walked one change at a time
  with the argument each mode takes by the server's CHANMODES and PREFIX.
- **`ircctcp`**, CTCP with the low-level and the CTCP-level quoting, and the
  commands ACTION, VERSION, PING and TIME.
- **`ircsasl`**, SASL PLAIN's message, base64, and `AUTHENTICATE` lines of 400
  characters with the closing `+`, as a carrier for any mechanism.
- **`ircsess`**, the client session: registration with `PASS`, `CAP LS 302`,
  `NICK` and `USER`; PING and PONG; the nick in use retried nine times;
  capability negotiation with `LS` in several lines, `REQ`, `ACK`, `NAK`, `NEW`
  and `DEL`; SASL PLAIN; and the commands JOIN, PART, PRIVMSG, NOTICE, TOPIC,
  NAMES, NICK, PING, QUIT, and CTCP requests and replies.
- **`ircview`**, the accessors answering `Str`, for a host.
- `tests/embedded_probe.nv`, a firmware program that is compiled for a Cortex-M
  as part of the package's checks.

### Known

- A line's tag section is kept to 1,024 octets, not the 8,191 of IRCv3.
- The package is the client end only; SCRAM, EXTERNAL, DCC, batches and the
  grouping of a names list are not included. The README says so.
- Six lines that follow a loop which cannot end without returning carry a
  `cov: skip` marker with that reason.
