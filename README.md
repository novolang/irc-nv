# irc-nv

IRC is a text protocol in which a client sends a line, a server sends lines
back, and each line is a command with parameters
([RFC 1459](https://www.rfc-editor.org/rfc/rfc1459),
[RFC 2812](https://www.rfc-editor.org/rfc/rfc2812)). IRCv3 adds tags in front
of a line, capability negotiation after the connection opens, and SASL for
logging in to an account. This package brings that to novo-lang as a session
a caller drives over bytes it moves itself, for the client end of a
connection.

## What it is

A program that talks to an IRC server needs five things: to cut the stream of
bytes into lines and the lines into parts, to answer what the protocol
requires without being asked (the `PING` that closes the connection if it is
not answered, the nick that is already taken), to build commands that cannot
carry a second command inside an argument, to compare names the way the
server does, and to read what the server says about itself. This package is
those five.

The package has no socket and no clock. A program that uses it reads a byte
from its connection and gives it to `irc_rx_byte`, writes the bytes
`irc_next` hands back, and sends commands by calling `irc_join`,
`irc_privmsg` and the others, which queue lines. **Nothing is allocated.** A
client is a `@value` of 4,104 bytes. The package builds for a Cortex-M with
no heap, so a status bot can run on the board that has the modem.

One module, `ircview`, answers `Str` and is for a host that has a heap. It is
`@tier(app)`, and the device build leaves it out.

## Install

```
novo pkg add irc-nv
```

## Example

A client registers as `bob`. The server has the nick, so the client sends
`bob_` by itself. The server welcomes it, the client joins a channel and
speaks, and the server then sends a message with a tag and a prefix, which is
read in place.

```novo
use std.str
use ircsess
use ircview
use ircwire

// Give the client the bytes of a line from the server.
fn hear(var c: IrcClient, line: Str) -> Int
    var ev = 0
    for k in 0..str.len(line)
        ev = ircsess.irc_rx_byte(var c, str.byte_at_or(line, k, 0))
    ev

// What the client has queued to send, one line to a row.
fn sent(var c: IrcClient) -> Str
    str.replace_all(ircview.irc_tx_str(var c.tx), "\r\n", " | ")

fn main() [io]
    var c = ircsess.irc_client("bob", "bob", "Bob Jones")
    let _ = ircsess.irc_connect(var c)
    println(sent(var c))   // NICK bob | USER bob 0 * :Bob Jones |

    // The server has the nick: the client sends a new one by itself.
    let _ = hear(var c, ":irc.example 433 * bob :Nickname is already in use\r\n")
    println(sent(var c))   // NICK bob_ |

    // The welcome completes registration; the client joins and speaks.
    let ev = hear(var c, ":irc.example 001 bob_ :Welcome\r\n")
    let _ = ircsess.irc_join(var c, "#novo", "")
    let _ = ircsess.irc_privmsg(var c, "#novo", "hello, channel")
    println("${ev == ircsess.IRC_EV_REGISTERED} ${c.state == ircsess.IRC_ST_ONLINE}")   // true true
    println(sent(var c))   // JOIN #novo | PRIVMSG #novo :hello, channel |

    // A tagged message with a prefix is located in place and read by part.
    let _ = hear(var c, "@time=2026-11-11T12:00:00.000Z :alice!al@host.example PRIVMSG #novo :hi bob_\r\n")
    println(ircview.irc_nick_str(var c.rx))   // alice
    println(ircview.irc_param_str(var c.rx, 1))   // hi bob_
    println(ircview.irc_tag_str(var c.rx, "time") ?? "no time")   // 2026-11-11T12:00:00.000Z
```

Build and test with `novo pkg build` and `novo test tests`.

## What the package contains

| Module | Contents |
| --- | --- |
| `ircsess` | The session, `irc_client`: `irc_connect` for the registration, `irc_rx_byte` for the stream, `irc_next` for the queue, and the commands `irc_join`, `irc_part`, `irc_privmsg`, `irc_notice`, `irc_topic_query`, `irc_topic_set`, `irc_names`, `irc_nick`, `irc_ping`, `irc_quit`, `irc_action`, `irc_ctcp_request` and `irc_ctcp_reply`. It answers PING, retries a nick in use, negotiates capabilities and logs in with SASL PLAIN. |
| `ircwire` | The message form: `IrcMsg`, the line assembler `irc_feed`, `irc_parse`, the accessors for the command, the parameters, the prefix and the tags (with their escapes undone), and `IrcTx`, the queue that lines are built in. |
| `ircmap` | The case mappings `ascii`, `rfc1459` and `rfc1459-strict`, name comparison, the nickname rule, and the match of a mask with `*` and `?`. |
| `ircnum` | The numeric replies a client needs, as the constants of RFC 2812: 001 to 005, 324, 331, 332, 353, 366, 372 to 376, 432, 433, 451, 461, 462, 464, 471 to 475 and the SASL replies 900 to 908. |
| `ircsupport` | The tokens of RPL_ISUPPORT (005) read into `IrcSupport`: PREFIX, CHANTYPES, CHANMODES, NICKLEN, NETWORK and CASEMAPPING, and the group of a channel mode. |
| `ircmode` | The mode string of a MODE message, walked one change at a time with the argument each mode takes. |
| `ircctcp` | CTCP: encode and decode with both kinds of quoting, and ACTION, VERSION, PING and TIME. |
| `ircsasl` | SASL as IRCv3 carries it: the PLAIN message, base64, and `AUTHENTICATE` lines of 400 characters. |
| `ircview` | The same accessors answering `Str`, for a host. |

Every `pub` declaration is documented where it is declared, and
[the package's page](https://novo-lang.org/packages/irc-nv) is that
reference.

## The rules a user needs

1. **The caller moves the bytes.** `irc_rx_byte` takes one octet and answers
   an event: `IRC_EV_NONE` while a line is incomplete, `IRC_EV_MSG` for a
   message the session did not answer (it is in `c.rx`), and a value of its own
   for the messages the session handled: `IRC_EV_REGISTERED` (001),
   `IRC_EV_ISUPPORT` (005), `IRC_EV_PING`, `IRC_EV_CAP`, `IRC_EV_NICK_RETRY`,
   `IRC_EV_SASL_OK`, `IRC_EV_SASL_FAIL`, `IRC_EV_CLOSED` (the server sent
   ERROR) and `IRC_EV_ERROR` (a line was dropped; `c.rx.err` says why). Every
   message stays readable in `c.rx` until the next octet.
2. **Empty the queue.** What the session and the commands queue goes out
   through `irc_next`, which answers an octet or -1. The queue holds 1,024
   octets. A line that does not fit is not queued at all, the command answers
   `IRC_ERR_FULL`, and `c.tx.lost` counts it.
3. **A line is at most 512 octets with its CRLF,** tags not counted. A command
   that would make a longer one answers `IRC_ERR_LONG` and queues nothing. A
   line from the server that is longer is dropped whole, and the session reads on
   at the next one.
4. **An argument cannot carry a second command.** A NUL, a CR or an LF in an
   argument is refused with `IRC_ERR_ARG`, and so is a space in a parameter
   that is not the last one, an empty one, and one that begins with a colon.
   The text of a message may hold spaces and colons.
5. **Tags are kept to 1,024 octets.** IRCv3 allows 8,191. A line whose tag
   section is longer than 1,024 is refused with `IRC_ERR_TAGS_LONG`. The
   escapes of a tag value (`\:`, `\s`, `\\`, `\r`, `\n`) are undone as it is
   copied out, a backslash before any other octet is dropped, and when a key is
   sent twice the last one counts, as the specification asks. Tag names are
   compared as written.
6. **Spaces between the parts may be many.** RFC 1459 allows more than one,
   RFC 2812 does not, and servers send them. The command is any run of octets
   up to a space; `irc_numeric` answers its number when it is three digits.
7. **Registration is `irc_connect` and then the stream.** It queues `PASS`
   when `irc_set_pass` was called, `CAP LS 302` when a capability or SASL was
   asked for, `NICK` and `USER`. A 433 before the welcome is answered with the
   nick and an underscore, then, at the longest nick the server announced, the
   nick with its last octet replaced by a digit; nine tries are made.
8. **Capabilities are asked for and then offered.** `irc_want_caps` takes the
   sum of `IRC_CAP_` values the program wants. The session requests those the
   server lists, in one `CAP REQ`, and sends `CAP END` when the answer comes.
   `c.cap_offered` and `c.cap_on` say what the server has and what is in force,
   and `CAP NEW` and `CAP DEL` keep them current.
9. **SASL PLAIN is the one mechanism the session runs.** `irc_set_sasl` asks
   for the capability and sets the credentials, and the exchange of
   `AUTHENTICATE PLAIN`, the server's `+`, the message and 903 or 904 to 907
   is the session's. A server that lists `sasl=` without PLAIN is not asked.
   A mechanism with a conversation, SCRAM, is the caller's: it computes each
   message with `scram-nv` and `irc_tx_authenticate` puts it on the wire.
10. **Names are compared under the server's mapping.** `c.isup.casemapping`
    holds it after 005; it is `rfc1459` before. `irc_names_equal`,
    `irc_name_is` and `irc_mask_match` take the mapping as an argument.
11. **A mode letter has a group.** `irc_mode_kind` says whether the letter is a
    status mode, a list, a setting with an argument, a setting that has one
    only when set, or a flag, from the server's PREFIX and CHANMODES; a letter
    the server did not announce is read as having no argument.
12. **A reply to a CTCP request is a NOTICE.** `irc_ctcp_request` sends a
    PRIVMSG and `irc_ctcp_reply` a NOTICE, so that two clients cannot answer
    each other for ever. The text is quoted at the CTCP level and the low
    level, and `ctcp_decode` undoes both.

## Running on a microcontroller

All the modules but `ircview` are `@tier(embedded)` throughout and allocate
nothing, and the package declares no effects. `tests/embedded_probe.nv` is a
firmware program for a status bot on a board with a UART to a bridge. It plays
the server from memory and checks eighteen things: that registration goes out
and a 433 is answered, that a tagged line with a prefix is read, that the 005
line and a mode string are read with the arguments they take, that PING is
answered and a nick is compared under rfc1459, that a CTCP ACTION round-trips,
that SASL PLAIN's base64 and an exchange are right, and that the arena was asked
for no bytes. Then it prints `PASS: irc-embedded` and runs the bot: it logs in
over the UART as `novobot`, joins `#novo` at the welcome, and answers `!ping`
with a NOTICE. It is compiled for a Cortex-M as part of this package's checks,
so the claim is built rather than asserted.

It builds for `nrf52-qemu`, where it prints the verdict. The image is 35,524
bytes of flash and 520 bytes of static RAM, including the runtime and the
board's startup code; the program's own code is 24,524 bytes of that flash. The
stack of `main` is the larger cost: the probe holds a client in a frame and
copies it when `irc_client` answers it, and the largest frame is 14,088 bytes.
A bot that builds its client once and passes it with `var` needs the 4,104 bytes
of the client and little else. The sizes are `IrcClient` 4,104 bytes, `IrcMsg`
1,920, `IrcTx` 1,104 and `IrcSupport` 592.

The device effects are the caller's. The package reads no register and no clock,
so a call costs what its caller's transport costs. When to send a PING, when
to give up on a silent server, and how to reconnect are the caller's too.

## What is not included

- **A socket,** TLS and the clock. A connection to a server that needs TLS
  runs IRC over the caller's TLS.
- **The server end.** The package is a client. `IrcTx` writes a prefix so that a
  bridge or a test can write what a server sends, and nothing more of a server is
  here.
- **SCRAM and EXTERNAL.** The carrier is here; the messages of SCRAM are
  `scram-nv`'s, and EXTERNAL needs a certificate that the TLS layer owns.
- **DCC.** Its commands parse as CTCP with the command `DCC`; the offers and
  the connections are not read.
- **Tag data over 1,024 octets,** as rule 5 says, and capability values other than
  `sasl`: `CAP LS 302` values such as `draft/multiline` are read as names.
- **IRCv3 batches, labeled responses and message ids.** The tags that carry them
  are read like any tag; nothing groups the messages.
- **Names lists and WHO replies.** `NAMES` is sent. The 353 reply is a message
  with parameters, and splitting its nicks, with their status characters, is the
  caller's, with `irc_prefix_mode` for the characters.
- **Flood control.** The caller paces what it sends.

## Tests

The suite is ten files under `tests/`. What they assert comes from the RFCs,
from the IRCv3 specifications and from a public vector set rather than from an
implementation.

`tests/ircparse_tests.nv` and `tests/ircmask_tests.nv` hold the vectors of the
ircdocs parser-tests repository (<https://github.com/ircdocs/parser-tests>, commit
`6b417e666de20ba677b14e0189213b3706009df6`, public domain): the 35 cases of
`msg-split.yaml`, the 18 of `msg-join.yaml`, the 7 of `userhost-split.yaml` and the
6 of `mask-match.yaml`. They are generated from those files, one test for each case.

`tests/ircwire_tests.nv` holds the faults and the limits of the message form
(RFC 2812 section 2.3.1) and the tag escapes of the IRCv3 message-tags
specification (<https://ircv3.net/specs/extensions/message-tags.html>, the page
as served on 2026-11-11): every refusal of the parser and the builder, 512
octets exactly and one more, fifteen parameters and a sixteenth, a full queue, and a line longer than the buffer.

`tests/ircmap_tests.nv` holds the three case mappings pair by pair
(RFC 1459 section 2.2), the nickname rule, the mask wildcards and the numerics.

`tests/ircsupport_tests.nv` holds 005 lines with the tokens that change a feature,
take it back with `-` or a missing value, or carry an `\xHH` escape, and mode strings
walked under the defaults and under an announced PREFIX and CHANMODES, with a missing
argument as a fault.

`tests/ircctcp_tests.nv` holds the octets of both quotings written out from the
CTCP specification, and the sizes at which a message stops fitting.

`tests/ircsasl_tests.nv` holds the base64 vectors of RFC 4648 section 10, the PLAIN
messages of RFC 4616 section 4 and the 400-character lines of the SASL
specification.

`tests/ircsess_tests.nv` holds the session: registration with and without a
password and capabilities, the nick in use to the tenth try, PING, `CAP LS` in two
lines, `ACK`, `NAK`, `NEW` and `DEL`, SASL success and failure, a negotiation
whose request does not fit the queue, and every command.

`tests/ircview_tests.nv` holds the `Str` face. `tests/embedded_probe.nv` is the
microcontroller program described above.

`tests/coverage.sh` merges the line coverage of the suites over `src/` and prints
it; it reads 100%, with six lines excused, each a statement after a loop that
cannot end without returning (the reason is at the line).

## Licence

Apache-2.0. See `LICENSE`.
