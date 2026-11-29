# Changelog

All notable changes to redis-nv are recorded here. The format is
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this
package follows [Semantic Versioning](https://semver.org/spec/v2.0.0.html)
with the pre-1.0 rule that a breaking change bumps the MINOR number.

## 0.1.1 — 2026-11-29

### Changed

- `rdcluster.crc16_xmodem` calls `crc.crc16_xmodem().checksum` of crc-nv 0.2.0 in place of its own bitwise loop; the 16-bit one-shot checksum builds no table. No signature and no answer changed. The dependency is `crc-nv = "^0.2.0"` and the `novo` floor is `>= 0.26.3`.
- Internal: the calls of `push_bytes` in `rdcmd` pass their `var` argument with the `var` marker, so the package builds with no E2050 warning.

## 0.1.0 — 2026-11-03

### Fixed

- **`rdcluster.hash_tag` stops at an empty first pair.**  The cluster
  specification hashes the whole key when the first `{` is followed
  directly by `}`, so `foo{}{bar}` hashes `foo{}{bar}` (slot 8363) and
  not `bar` (slot 5061).  `key_slot`, `same_slot`, `command_slot` and
  the multi-key builders in `rdcmd` route on this answer, so a key of
  that shape now goes to the node a real cluster names, and
  `MGET foo{}{bar} bar` is no longer reported as one slot.  README
  rule 10 and the module comment state the corrected rule, and the
  case in `tests/rdcluster_tests.nv` that asserted `bar` now asserts
  the whole key, its slot, and `foo{bar}{zap}` hashing `bar`.
- A reply nested more than 128 levels deep, a line that exceeds the frame ceiling without ending, and a bulk length near the largest Int are refused or awaited instead of recursing without bound, buffering without bound or overflowing the offset sum.

This release requires novo 0.23.0 or later.

## 0.1.0 — 2026-10-13

The **implementation**: every declared function has a body, and the
suites that were red on the `not implemented` panic are green.
`novo.toml` moves to `0.1.0` and `stability = "experimental"`, and the
`novo` floor is the version the work was verified against, `0.20.2`.

### Added

- `rdclient.options_for(host, port, user, password, database,
  read_timeout_ms)` — the shorthand for the one thing a caller almost
  always wants to change.  `default_options` hard-codes 127.0.0.1:6379,
  and the only other way to name a server was the ten-field struct
  literal, four of whose fields (`want_resp3`, `client_name`,
  `max_frame_bytes`, `connect_timeout_ms`) a caller has to reproduce
  from the defaults in order to change the other six.  Six of the ten
  fields; the other four stay at the defaults.
- `rdclient.read_frame(c, timeout_ms)` — the frame-level read a
  subscriber needs.  The declared interface had no way to read a PUSH,
  which is the only kind of frame a subscribed connection receives:
  `read_reply` reads past pushes by design and answers the frame that
  belongs to a command, so a `pump` built on it waits for a reply that
  is never coming and loses the messages it read on the way.

### Changed

- **A `!` bulk error decodes as its payload, not its length line.**  The
  `!` arm answered `line_text`, which is the "19" of
  `!19\r\nERR unknown command\r\n`: the frame's text was a LENGTH, so
  `rderror.of_error_reply` read the number as the code word — a run of
  digits passes `is_code_word` — and the error arrived with no message
  and a code of "19".  `bulk_error_text` reads the declared bytes
  instead.  No oracle suite sends a `!`.
- **`decode` measures an attribute by its own pairs.**  The `|` branch
  used `frame_size` for the attribute, and an attribute's frame size is
  the size of the attribute AND the frame it annotates — a skip has to
  land past both — so the second `decode_at` ran past the reply and off
  the end of the buffer: any attribute frame failed to decode.  The
  attribute's own size is `group_size`'s, and
  `tests/redis_nv_cover_tests.nv` pins a `|1` frame decoding as the
  annotated reply with the pair beside it.  Attributes are what Redis 7
  sends for client-side caching, and no oracle suite decoded one.
- `rdscript`: a second, uncalled `push_bytes` helper is deleted;
  `push_blob` is the one `counted_command` uses.
- **The handle is `net.Sock`, not the declared `Int`** — four places —
  and the three `RdTransport` slots declare `[net]`.  A `Sock` is an
  opaque boxed descriptor with no conversion to or from an `Int`, so an
  `Int` handle cannot be implemented against any socket this language
  exposes (E3004 for a stored function that omits the effect).  Nothing
  else about the interface moved; every call site already declared
  `[net]`.
- **The transport calls in `send_command`, `pipeline` and `read_within`
  go through two private pass-through helpers**, `sent_over` and
  `read_over`.  A `match` whose subject is a call through a fn-typed
  struct field, and whose arms rebuild the answer, leaks one cell per
  call on the 0.20.2 toolchain: the edge suite's exchanges ended
  `11 passed, 0 failed` beside a leak report naming
  `76 object(s) leaked — exit 23`.  Moving the call out from under the
  match is the measured workaround in
  `bugs/memory-perceus/closed/a-match-that-rebuilds-the-result-of-a-call-through-a-fn-typed-struct-field-leaks.md`
  (`fixed_in: 0.20.3`, and still reproduced here on 0.20.2).  Each
  helper names the filing at the site.
- **The three oracle suites lost their release stamps** — "RED ON
  PURPOSE", "every assertion here reaches a `not implemented` panic" —
  and the twenty-two `x == false` comparisons in them are now the
  linter's `not x` (`redundant-bool`).  Every site is pre-existing
  (confirmed against `HEAD`: 9 in `rdresp_tests.nv`, 5 in
  `rdcluster_tests.nv`, 8 in `rdhost_tests.nv`) and no assertion
  changed meaning.  `tests/redis_nv_cover_tests.nv` is new: the lines
  the oracle suites do not reach — the RESP3 type bytes nothing asked
  the codec for, every fault's sentence, the option-carrying command
  builders, and the connected paths, driven through a transport that
  answers from a literal so no test needs a `redis-server`.
- `README.md`: the status block and the implementation-status table are
  deleted, and the Tests section no longer claims no test opens a
  socket.

### Known

- **An error reply with no code word gets a sentence with a space in
  front of it.**  `of_error_reply("hello world")` has no code word to
  split off, so the code is empty and `two_parts` still writes the
  separator: `describe` answers `" hello world"`.  Real servers always
  send a code, so this is only reachable from a synthesized
  `RdServerError(code: "", …)`, and the space is left in place rather
  than special-cased here.
- **`foo{}{bar}` hashes `bar` here and the whole key in Redis.**  The
  rule this package implements keeps looking past an empty `{}` pair;
  Redis's own `keyHashSlot` hashes the whole key when the first pair is
  empty, so such a key lands in a different slot here than against a
  real cluster.  README rule 10 and `rdcluster_tests.nv`'s assertion
  both state `bar`, so the implementation follows them, and the
  deviation from the cluster specification is recorded here rather than
  silently resolved.
- **`RdConn.broken` is never set true.**  A field of a public struct
  that nothing writes: a connection that lost its socket answers
  `RdConnectionLost` from the read, and no later call marks the
  connection unusable.

## 0.0.2 — 2026-09-15

README rewritten to the package README style guide (docs/writing-a-readme.md).

`RdFault` now declares the `impl Error` its own `Result` positions
require.  `Result<T, E>` has carried the bound `E: Error` since SPEC
§ 3.4, and the compiler enforced it only when `E` was declared in the
module that named it — so `Result<_, rderror.RdFault>` was accepted
across modules with no impl anywhere.  The impl is the signature this
package always meant; nothing else about the interface changed.

## 0.0.1 — 2026-09-11

The **interface**: every signature and every effect row, and no bodies.
`stability = "draft"`, and the release is recorded `implemented = false`.

### Added

- `rdresp` — all twelve RESP type bytes in one decoder, the framing
  check against the caller's ceiling, `is_push`, and the readers that
  hide the two places RESP2 and RESP3 differ from a caller.
- `rdcmd` — a command as a list of byte strings, typed builders for
  the string, hash, list, set, sorted-set and stream families, and a
  first-class `command` escape hatch that declares its own key
  positions.
- `rdclient` — the socket, the `HELLO` negotiation that can fail
  benignly, the read loop that routes a push before it looks for a
  reply, pipelining, and `blocking_call`'s deadline arithmetic.
- `rdpubsub` — a subscription as a value the caller pumps, all four
  message kinds, and the question of whether this connection needs a
  second one.
- `rdtx` — `MULTI`/`WATCH`/`EXEC` with three outcomes, the queueing
  replies read as they go out, and the check for an error inside a
  successful `EXEC`.
- `rdscript` — the optimistic `EVALSHA`-then-`EVAL` pattern, the
  digest computed locally, a per-connection cache with a fallback
  counter, and `FCALL`.
- `rdcluster` — CRC-16/XMODEM, the hash-tag rule at its edges, the
  slot map as a value, and the two redirections kept apart.
- `rderror` — the code word split from the prose, and the four replies
  that are instructions rather than failures.

### Known

- **The load-bearing interface is `rdresp.RdFrame` and
  `rdresp.is_push`.**  A RESP2 pub/sub message is an ordinary array
  and cannot be told from a reply, which is why Redis forbids other
  commands on a subscribed RESP2 connection; RESP3's push type is what
  lifts that, and a client that paired a push with a pending command
  leaves every later reply off by one.
- **The cluster slot is CRC-16/XMODEM, not CCITT-FALSE** — the same
  polynomial with a different initial value.  Getting it wrong
  produces correct results at twice the latency with nothing in any
  log, so the check value is asserted directly.
- **crc-nv is not a dependency and the reason is a gap in crc-nv**: it
  has no public constructor taking a parameter set, so XMODEM cannot
  be built from its surface.  The row this asks for is
  `crc.custom(poly, init, xor_out, width, reflected)`.
- **`MOVED` and `ASK` are different instructions**, and only one of
  them updates the slot map.
- **`MULTI` has no rollback and a null `EXEC` is the contention
  signal**, which is why the outcome has three variants.
- **The subscription is a value the caller pumps**, so a handler's
  effects are the caller's rather than this package's.
- **novokv is NOT reachable from this client**: it speaks a
  memcached-tradition text protocol, not RESP.  The README names the
  exact six-verb subset and the row that would close it — a RESP front
  door on novokv, which is `rdresp` used in the other direction.
- **One dependency**, crypto-nv, for SHA-1 and `EVALSHA` alone.
- **Out of scope and said so**: Sentinel, a connection pool,
  client-side caching, `KEYS`, and `async` entry points.
