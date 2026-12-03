# HPSP packets: what goes back and forth

This document shows the messages a controller (the ACU) and a device (a reader, a door board, or both in one) exchange in the High Performance Security Protocol, version 0.6, for the most common exchanges. The messages are the specification's own examples. Values such as ids, keys and signatures are examples, not from a live site.

The messages are converted to CBOR with the specification's rule (members whose names end in `_hex` or `_b64` become byte strings) and canonical map order, as in the C reference's tests.

## How a message travels

| Layer | What it is |
|---|---|
| Network | TCP over Ethernet (two-wire single-pair Ethernet or ordinary Ethernet). In daily use the device connects to the controller's session port (7500 in this demo), never the other way round; only for pairing does the controller connect to the device. |
| Security | TLS 1.3 with the hybrid post-quantum key exchange X25519MLKEM768. Both sides present certificates from the site's own root. ALPN `hpsp/1`. |
| Framing | Each message is a 4-byte big-endian length, then the message. |
| Message | A CBOR map: `type` (`cmd`, `rsp`, `err`, `evt`, `ack`, `frag`, or `pake` while pairing), `op` (the command), `id` on a command and `re` on its answer, and `data`. Map keys are in canonical order. |

In this document each message is shown in the specification's JSON notation, then as the bytes inside the TLS session. In the notation, members whose names end in `_b64` or `_hex` are CBOR byte strings on the wire, not text. Long dumps are cut short; the total length is given.

Apart from the four SPAKE2+ pairing messages, which carry nothing secret, everything shown here is encrypted on the network. Someone watching the cable sees only TLS records.

## Pairing (the device's pairing port, before it has a certificate)

Pairing is the one time the controller calls the device: an installer opens the device's pairing window and gives the controller its address and setup code. First SPAKE2+ runs in the clear: both ends prove they know the setup code without sending it, and a wrong code fails without revealing anything (after 5 wrong codes the device locks pairing out). Then TLS 1.3 starts on the same connection, keyed by the secret from SPAKE2+, with the hybrid key exchange; inside it the device proves its factory identity, makes a new key and receives its site certificate. From then on it calls the controller's session port itself.

**Device → controller**: `pake` `pake_params`. In the clear: the device's parameters for the setup code.

```json
{
  "type": "pake",
  "op": "pake_params",
  "data": {
    "v": 1,
    "device_id": "7b1c2d3e-4f50-4a61-8b72-93a4b5c6d7e8",
    "salt_b64": "hk5G81slGZF1A90TWPDDSQ",
    "iterations": 100000
  }
}
```

On the wire, 129 bytes (length, then CBOR):

```
0000  00 00 00 7d a3 62 6f 70 6b 70 61 6b 65 5f 70 61  ...}.bopkpake_pa
0010  72 61 6d 73 64 64 61 74 61 a4 61 76 01 68 73 61  ramsddata.av.hsa
0020  6c 74 5f 62 36 34 50 86 4e 46 f3 5b 25 19 91 75  lt_b64P.NF.[%..u
0030  03 dd 13 58 f0 c3 49 69 64 65 76 69 63 65 5f 69  ...X..Iidevice_i
0040  64 78 24 37 62 31 63 32 64 33 65 2d 34 66 35 30  dx$7b1c2d3e-4f50
0050  2d 34 61 36 31 2d 38 62 37 32 2d 39 33 61 34 62  -4a61-8b72-93a4b
      ... 33 more bytes (129 in all)
```

**Controller → device**: `pake` `pake_share`. In the clear: the controller's share.

```json
{
  "type": "pake",
  "op": "pake_share",
  "data": {
    "share_p_b64": "BDxotbo6B44awt787y6df0su4hNVBt-JQljiI5J_C3EfIkkT-xP71o6phhPnLXMHGb-g9sWIW-xKRe_SEHfBJoA"
  }
}
```

On the wire, 114 bytes (length, then CBOR):

```
0000  00 00 00 6e a3 62 6f 70 6a 70 61 6b 65 5f 73 68  ...n.bopjpake_sh
0010  61 72 65 64 64 61 74 61 a1 6b 73 68 61 72 65 5f  areddata.kshare_
0020  70 5f 62 36 34 58 41 04 3c 68 b5 ba 3a 07 8e 1a  p_b64XA.<h..:...
0030  c2 de fc ef 2e 9d 7f 4b 2e e2 13 55 06 df 89 42  .......K...U...B
0040  58 e2 23 92 7f 0b 71 1f 22 49 13 fb 13 fb d6 8e  X.#...q."I......
0050  a9 86 13 e7 2d 73 07 19 bf a0 f6 c5 88 5b ec 4a  ....-s.......[.J
      ... 18 more bytes (114 in all)
```

**Device → controller**: `pake` `pake_share`. In the clear: the device's share.

```json
{
  "type": "pake",
  "op": "pake_share",
  "data": {
    "share_v_b64": "BPrRj2elttnakk7VV4N1-yXNLZRPKuijaDBISCWd-eX2-E-Hy1MBWAg0VYtmLaomaYaHsfEGn0E_es71u1hUY6o",
    "confirm_v_b64": "wYDql83QelVcKqddFmEJJf7HdFK5WM2yLBTsnOcL2XA"
  }
}
```

On the wire, 162 bytes (length, then CBOR):

```
0000  00 00 00 9e a3 62 6f 70 6a 70 61 6b 65 5f 73 68  .....bopjpake_sh
0010  61 72 65 64 64 61 74 61 a2 6b 73 68 61 72 65 5f  areddata.kshare_
0020  76 5f 62 36 34 58 41 04 fa d1 8f 67 a5 b6 d9 da  v_b64XA....g....
0030  92 4e d5 57 83 75 fb 25 cd 2d 94 4f 2a e8 a3 68  .N.W.u.%.-.O*..h
0040  30 48 48 25 9d f9 e5 f6 f8 4f 87 cb 53 01 58 08  0HH%.....O..S.X.
0050  34 55 8b 66 2d aa 26 69 86 87 b1 f1 06 9f 41 3f  4U.f-.&i......A?
      ... 66 more bytes (162 in all)
```

**Controller → device**: `pake` `pake_confirm`. In the clear: proof that both sides used the same code; the device answers with its own, then TLS starts.

```json
{
  "type": "pake",
  "op": "pake_confirm",
  "data": {
    "confirm_p_b64": "2sigCL5JM2T7otaipaf1HT-5tfQeJn22uh_-kLVC3NM"
  }
}
```

On the wire, 85 bytes (length, then CBOR):

```
0000  00 00 00 51 a3 62 6f 70 6c 70 61 6b 65 5f 63 6f  ...Q.boplpake_co
0010  6e 66 69 72 6d 64 64 61 74 61 a1 6d 63 6f 6e 66  nfirmddata.mconf
0020  69 72 6d 5f 70 5f 62 36 34 58 20 da c8 a0 08 be  irm_p_b64X .....
0030  49 33 64 fb a2 d6 a2 a5 a7 f5 1d 3f b9 b5 f4 1e  I3d........?....
0040  26 7d b6 ba 1f fe 90 b5 42 dc d3 64 74 79 70 65  &}......B..dtype
0050  64 70 61 6b 65                                   dpake
```

**Controller → device**: `cmd` `attest_request`. Inside TLS: prove the factory identity.

```json
{
  "type": "cmd",
  "op": "attest_request",
  "id": 1,
  "data": {
    "nonce_b64": "q3W0Tt1m2m8kXn2yP3s0z1qkq0tq3o3o1b9yQ0q1j2I"
  }
}
```

On the wire, 86 bytes (length, then CBOR):

```
0000  00 00 00 52 a4 62 69 64 01 62 6f 70 6e 61 74 74  ...R.bid.bopnatt
0010  65 73 74 5f 72 65 71 75 65 73 74 64 64 61 74 61  est_requestddata
0020  a1 69 6e 6f 6e 63 65 5f 62 36 34 58 20 ab 75 b4  .inonce_b64X .u.
0030  4e dd 66 da 6f 24 5e 7d b2 3f 7b 34 cf 5a a4 ab  N.f.o$^}.?{4.Z..
0040  4b 6a de 8d e8 d5 bf 72 43 4a b5 8f 62 64 74 79  Kj.....rCJ..bdty
0050  70 65 63 63 6d 64                                peccmd
```

**Device → controller**: `rsp` `attest_request`

```json
{
  "type": "rsp",
  "op": "attest_request",
  "re": 1,
  "data": {
    "chain_b64": [
      "MIIBhDCCASmgAwIBAgIU-truncated-for-display",
      "MIIBfzCCASWgAwIBAgIU-truncated-for-display"
    ],
    "sig_b64": "r5uJm2mM8Ab3yF9mG5k2o3ZyV4o1x7nQJ6y8d0H1L2v5kq3xj9Zt4w7b6c8e1f0a2d4g6h8j0k2m4n6p8r0t2v"
  }
}
```

On the wire, 193 bytes (length, then CBOR):

```
0000  00 00 00 bd a4 62 6f 70 6e 61 74 74 65 73 74 5f  .....bopnattest_
0010  72 65 71 75 65 73 74 62 72 65 01 64 64 61 74 61  requestbre.ddata
0020  a2 67 73 69 67 5f 62 36 34 58 40 af 9b 89 9b 69  .gsig_b64X@....i
0030  8c f0 06 f7 c8 5f 66 1b 99 36 a3 76 72 57 8a 35  ....._f..6.vrW.5
0040  c7 b9 d0 27 ac bc 77 41 f5 2f 6b f9 92 ad f1 8f  ...'..wA./k.....
0050  d6 6d e3 0e db e9 cf 1e d5 fd 1a d9 de 20 ea 1f  .m........... ..
      ... 97 more bytes (193 in all)
```

**Controller → device**: `cmd` `enroll`. Make a new key for this site and send a signing request.

```json
{
  "type": "cmd",
  "op": "enroll",
  "id": 2,
  "data": {
    "site_id": "0b6f8d52-91c4-4a3e-9d0a-6f0c5f1d7e21",
    "anchors_b64": [
      "MIIBgTCCASegAwIBAgIU-truncated-for-display"
    ],
    "endpoints": [
      {
        "host": "controller1.example.net",
        "port": 7500
      }
    ],
    "trust_epoch": 12,
    "time": "2026-11-13T20:01:00.000Z"
  }
}
```

On the wire, 219 bytes (length, then CBOR):

```
0000  00 00 00 d7 a4 62 69 64 02 62 6f 70 66 65 6e 72  .....bid.bopfenr
0010  6f 6c 6c 64 64 61 74 61 a5 64 74 69 6d 65 78 18  ollddata.dtimex.
0020  32 30 32 36 2d 31 31 2d 31 33 54 32 30 3a 30 31  2026-11-13T20:01
0030  3a 30 30 2e 30 30 30 5a 67 73 69 74 65 5f 69 64  :00.000Zgsite_id
0040  78 24 30 62 36 66 38 64 35 32 2d 39 31 63 34 2d  x$0b6f8d52-91c4-
0050  34 61 33 65 2d 39 64 30 61 2d 36 66 30 63 35 66  4a3e-9d0a-6f0c5f
      ... 123 more bytes (219 in all)
```

**Device → controller**: `rsp` `enroll`

```json
{
  "type": "rsp",
  "op": "enroll",
  "re": 2,
  "data": {
    "csr_b64": "MIHyMIGZAgEAMBoxGDAWBgNV-truncated-for-display"
  }
}
```

On the wire, 78 bytes (length, then CBOR):

```
0000  00 00 00 4a a4 62 6f 70 66 65 6e 72 6f 6c 6c 62  ...J.bopfenrollb
0010  72 65 02 64 64 61 74 61 a1 67 63 73 72 5f 62 36  re.ddata.gcsr_b6
0020  34 58 22 30 81 f2 30 81 99 02 01 00 30 1a 31 18  4X"0..0.....0.1.
0030  30 16 06 03 55 fa da ee 9d c6 ad 79 df 9f a2 bf  0...U......y....
0040  9d 8a ca 65 6b 64 74 79 70 65 63 72 73 70        ...ekdtypecrsp
```

**Controller → device**: `cmd` `cert_install`. The site certificate, checked and kept by the device.

```json
{
  "type": "cmd",
  "op": "cert_install",
  "id": 3,
  "data": {
    "chain_b64": [
      "MIIBejCCAR-truncated-for-display",
      "MIIBfzCCASWgAwIBAgIU-truncated-for-display"
    ]
  }
}
```

On the wire, 110 bytes (length, then CBOR):

```
0000  00 00 00 6a a4 62 69 64 03 62 6f 70 6c 63 65 72  ...j.bid.boplcer
0010  74 5f 69 6e 73 74 61 6c 6c 64 64 61 74 61 a1 69  t_installddata.i
0020  63 68 61 69 6e 5f 62 36 34 82 58 18 30 82 01 7a  chain_b64.X.0..z
0030  30 82 01 1f ad ae e9 dc 6a d7 9d f9 fa 2b f9 d8  0.......j....+..
0040  ac a6 56 b2 58 1f 30 82 01 7f 30 82 01 25 a0 03  ..V.X.0...0..%..
0050  02 01 02 02 14 fa da ee 9d c6 ad 79 df 9f a2 bf  ...........y....
      ... 14 more bytes (110 in all)
```

**Device → controller**: `rsp` `cert_install`

```json
{
  "type": "rsp",
  "op": "cert_install",
  "re": 3,
  "data": {
    "state": "operational"
  }
}
```

On the wire, 58 bytes (length, then CBOR):

```
0000  00 00 00 36 a4 62 6f 70 6c 63 65 72 74 5f 69 6e  ...6.boplcert_in
0010  73 74 61 6c 6c 62 72 65 03 64 64 61 74 61 a1 65  stallbre.ddata.e
0020  73 74 61 74 65 6b 6f 70 65 72 61 74 69 6f 6e 61  statekoperationa
0030  6c 64 74 79 70 65 63 72 73 70                    ldtypecrsp
```

## Starting a session: hello

The device always calls the controller (TCP to port 7500, TLS 1.3 with the hybrid key exchange X25519MLKEM768, ALPN `hpsp/1`, both sides presenting site certificates). Its first message must be `hello`, within 5 seconds. The answer tells it the heartbeat, the size limits, the time, and from which event to resume sending.

**Device → controller**: `cmd` `hello`

```json
{
  "type": "cmd",
  "op": "hello",
  "id": 1,
  "data": {
    "versions": [
      1
    ],
    "device_id": "7b1c2d3e-4f50-4a61-8b72-93a4b5c6d7e8",
    "manufacturer": "Acme Ultimate Hardware Co",
    "product": "Door Defender 3000",
    "hw_rev": "B",
    "fw_version": "1.4.2",
    "serial": "DD3-000123",
    "dal": 1,
    "phy": "hpsp-l",
    "max_msg": 1024,
    "max_assembled": 4096,
    "mono_now": 8231204,
    "caps_id": "9f2c41aa",
    "time_valid": false,
    "trust_epoch": 12,
    "grant_floor": 1024,
    "session_nonce_b64": "iK4FbWHy_uyIbp0xJuvvq2FH84Gr1SBvNAUmfELUoO4",
    "event_seq": {
      "first": 1141,
      "last": 1187
    }
  }
}
```

On the wire, 398 bytes (length, then CBOR):

```
0000  00 00 01 8a a4 62 69 64 01 62 6f 70 65 68 65 6c  .....bid.bopehel
0010  6c 6f 64 64 61 74 61 b2 63 64 61 6c 01 63 70 68  loddata.cdal.cph
0020  79 66 68 70 73 70 2d 6c 66 68 77 5f 72 65 76 61  yfhpsp-lfhw_reva
0030  42 66 73 65 72 69 61 6c 6a 44 44 33 2d 30 30 30  BfserialjDD3-000
0040  31 32 33 67 63 61 70 73 5f 69 64 68 39 66 32 63  123gcaps_idh9f2c
0050  34 31 61 61 67 6d 61 78 5f 6d 73 67 19 04 00 67  41aagmax_msg...g
      ... 302 more bytes (398 in all)
```

**Controller → device**: `rsp` `hello`

```json
{
  "type": "rsp",
  "op": "hello",
  "re": 1,
  "data": {
    "version": 1,
    "max_msg": 1024,
    "max_assembled": 8192,
    "heartbeat_s": 10,
    "resume_from": 1141,
    "time": "2026-11-13T20:04:09.870Z",
    "trust_epoch": 12
  }
}
```

On the wire, 142 bytes (length, then CBOR):

```
0000  00 00 00 8a a4 62 6f 70 65 68 65 6c 6c 6f 62 72  .....bopehellobr
0010  65 01 64 64 61 74 61 a7 64 74 69 6d 65 78 18 32  e.ddata.dtimex.2
0020  30 32 36 2d 31 31 2d 31 33 54 32 30 3a 30 34 3a  026-11-13T20:04:
0030  30 39 2e 38 37 30 5a 67 6d 61 78 5f 6d 73 67 19  09.870Zgmax_msg.
0040  04 00 67 76 65 72 73 69 6f 6e 01 6b 68 65 61 72  ..gversion.khear
0050  74 62 65 61 74 5f 73 0a 6b 72 65 73 75 6d 65 5f  tbeat_s.kresume_
      ... 46 more bytes (142 in all)
```

## What the device has: get_caps

The controller asks what the device is made of: its readers, lock outputs, inputs, keypad and indicators, each with a component number (`cid`) that later messages use. A reader unit lists no lock output; a door unit lists no reader.

**Controller → device**: `cmd` `get_caps`

```json
{
  "type": "cmd",
  "op": "get_caps",
  "id": 3,
  "data": {
    "offset": 0
  }
}
```

On the wire, 44 bytes (length, then CBOR):

```
0000  00 00 00 28 a4 62 69 64 03 62 6f 70 68 67 65 74  ...(.bid.bophget
0010  5f 63 61 70 73 64 64 61 74 61 a1 66 6f 66 66 73  _capsddata.foffs
0020  65 74 00 64 74 79 70 65 63 63 6d 64              et.dtypeccmd
```

**Device → controller**: `rsp` `get_caps`

```json
{
  "type": "rsp",
  "op": "get_caps",
  "re": 3,
  "data": {
    "caps_id": "9f2c41aa",
    "profiles": [
      "reader",
      "electric_strike",
      "io_board",
      "power_supply",
      "door_operator",
      "sensor",
      "serial_gateway"
    ],
    "phy": [
      "hpsp-l"
    ],
    "more": true,
    "components": [
      {
        "cid": 0,
        "kind": "reader",
        "tech": [
          "prox",
          "mifare",
          "magstripe"
        ],
        "formats": [
          "raw_bits",
          "track2"
        ],
        "card_relay": true,
        "piv": true,
        "pkoc": false
      },
      {
        "cid": 1,
        "kind": "keypad",
        "entry_modes": [
          "buffered",
          "per_key"
        ]
      },
      {
        "cid": 2,
        "kind": "output",
        "role": "lock",
        "door_release": true,
        "lock_type": "strike",
        "fail": "secure",
        "max_duration_ms": 3600000
      },
      {
        "cid": 3,
        "kind": "input",
        "role": "dps",
        "supervised": true
      },
      {
        "cid": 4,
        "kind": "input",
        "role": "rte",
        "supervised": true
      },
      {
        "cid": 5,
        "kind": "input",
        "role": "tamper",
        "supervised": false
      },
      {
        "cid": 6,
        "kind": "indicator",
        "type": "led_rgb"
      },
      {
        "cid": 7,
        "kind": "indicator",
        "type": "buzzer"
      }
    ]
  }
}
```

On the wire, 592 bytes (length, then CBOR):

```
0000  00 00 02 4c a4 62 6f 70 68 67 65 74 5f 63 61 70  ...L.bophget_cap
0010  73 62 72 65 03 64 64 61 74 61 a5 63 70 68 79 81  sbre.ddata.cphy.
0020  66 68 70 73 70 2d 6c 64 6d 6f 72 65 f5 67 63 61  fhpsp-ldmore.gca
0030  70 73 5f 69 64 68 39 66 32 63 34 31 61 61 68 70  ps_idh9f2c41aahp
0040  72 6f 66 69 6c 65 73 87 66 72 65 61 64 65 72 6f  rofiles.freadero
0050  65 6c 65 63 74 72 69 63 5f 73 74 72 69 6b 65 68  electric_strikeh
      ... 496 more bytes (592 in all)
```

## Keeping the session: heartbeat and time

Either side notices a dead link from missed heartbeats. The controller also sets the device's clock, which grants and offline lists are checked against.

**Controller → device**: `cmd` `heartbeat`

```json
{
  "type": "cmd",
  "op": "heartbeat",
  "id": 2,
  "data": {
    "status": "ok",
    "uptime_s": 86412,
    "mono_now": 86412377
  }
}
```

On the wire, 75 bytes (length, then CBOR):

```
0000  00 00 00 47 a4 62 69 64 02 62 6f 70 69 68 65 61  ...G.bid.bopihea
0010  72 74 62 65 61 74 64 64 61 74 61 a3 66 73 74 61  rtbeatddata.fsta
0020  74 75 73 62 6f 6b 68 6d 6f 6e 6f 5f 6e 6f 77 1a  tusbokhmono_now.
0030  05 26 8c 59 68 75 70 74 69 6d 65 5f 73 1a 00 01  .&.Yhuptime_s...
0040  51 8c 64 74 79 70 65 63 63 6d 64                 Q.dtypeccmd
```

**Device → controller**: `rsp` `heartbeat`

```json
{
  "type": "rsp",
  "op": "heartbeat",
  "re": 2
}
```

On the wire, 31 bytes (length, then CBOR):

```
0000  00 00 00 1b a3 62 6f 70 69 68 65 61 72 74 62 65  .....bopiheartbe
0010  61 74 62 72 65 02 64 74 79 70 65 63 72 73 70     atbre.dtypecrsp
```

**Controller → device**: `cmd` `time_sync`

```json
{
  "type": "cmd",
  "op": "time_sync",
  "id": 7,
  "data": {
    "time": "2026-11-13T20:04:10.020Z",
    "accuracy_ms": 20
  }
}
```

On the wire, 81 bytes (length, then CBOR):

```
0000  00 00 00 4d a4 62 69 64 07 62 6f 70 69 74 69 6d  ...M.bid.bopitim
0010  65 5f 73 79 6e 63 64 64 61 74 61 a2 64 74 69 6d  e_syncddata.dtim
0020  65 78 18 32 30 32 36 2d 31 31 2d 31 33 54 32 30  ex.2026-11-13T20
0030  3a 30 34 3a 31 30 2e 30 32 30 5a 6b 61 63 63 75  :04:10.020Zkaccu
0040  72 61 63 79 5f 6d 73 14 64 74 79 70 65 63 63 6d  racy_ms.dtypeccm
0050  64                                               d
```

**Device → controller**: `rsp` `time_sync`

```json
{
  "type": "rsp",
  "op": "time_sync",
  "re": 7,
  "data": {
    "adjusted_ms": -112
  }
}
```

On the wire, 51 bytes (length, then CBOR):

```
0000  00 00 00 2f a4 62 6f 70 69 74 69 6d 65 5f 73 79  .../.bopitime_sy
0010  6e 63 62 72 65 07 64 64 61 74 61 a1 6b 61 64 6a  ncbre.ddata.kadj
0020  75 73 74 65 64 5f 6d 73 38 6f 64 74 79 70 65 63  usted_ms8odtypec
0030  72 73 70                                         rsp
```

## A card is read, and the door opens

The device reports the card as an event. Events carry a sequence number and are acknowledged, so none is lost across a dropped link. The controller decides, and if the card is let in, sends `unlock` with a grant signed by the grant signer. The device checks the signature, the counter and the expiry before it releases the lock, then reports the lock state.

**Device → controller**: `evt` `credential`. The card read.

```json
{
  "type": "evt",
  "op": "credential",
  "seq": 1188,
  "mono": 8234110,
  "ts": "2026-11-13T20:04:11.250Z",
  "data": {
    "cid": 0,
    "tech": "prox",
    "bits": 26,
    "raw_hex": "c76a18c0",
    "fc": 142,
    "id": 54321,
    "secure_read": false
  }
}
```

On the wire, 139 bytes (length, then CBOR):

```
0000  00 00 00 87 a6 62 6f 70 6a 63 72 65 64 65 6e 74  .....bopjcredent
0010  69 61 6c 62 74 73 78 18 32 30 32 36 2d 31 31 2d  ialbtsx.2026-11-
0020  31 33 54 32 30 3a 30 34 3a 31 31 2e 32 35 30 5a  13T20:04:11.250Z
0030  63 73 65 71 19 04 a4 64 64 61 74 61 a7 62 66 63  cseq...ddata.bfc
0040  18 8e 62 69 64 19 d4 31 63 63 69 64 00 64 62 69  ..bid..1ccid.dbi
0050  74 73 18 1a 64 74 65 63 68 64 70 72 6f 78 67 72  ts..dtechdproxgr
      ... 43 more bytes (139 in all)
```

**Controller → device**: `ack`. The event is acknowledged by its sequence number.

```json
{
  "type": "ack",
  "data": {
    "seq": 1188
  }
}
```

On the wire, 27 bytes (length, then CBOR):

```
0000  00 00 00 17 a2 64 64 61 74 61 a1 63 73 65 71 19  .....ddata.cseq.
0010  04 a4 64 74 79 70 65 63 61 63 6b                 ..dtypecack
```

**Controller → device**: `cmd` `unlock`. The grant authorizes this one unlock (here a classical ECDSA grant; see below for its size with the hybrid signature).

```json
{
  "type": "cmd",
  "op": "unlock",
  "id": 17,
  "data": {
    "cid": 2,
    "mode": "timed",
    "duration_ms": 5000,
    "grant": {
      "signer_hex": "53dcd78cb47517621b61640052471ed5fc924f3c8a81ba67f6b28be1225b29bf",
      "counter": 1043,
      "expires": 1794600281,
      "sig_b64": "fyjwJakBaQgwUa22c1soA99qeQyER4vd8F7pO3JZo3Ryb8PDQanYtZkhNA17swUtLLcog27pBZ6g36TWbASh7A"
    }
  }
}
```

On the wire, 215 bytes (length, then CBOR):

```
0000  00 00 00 d3 a4 62 69 64 11 62 6f 70 66 75 6e 6c  .....bid.bopfunl
0010  6f 63 6b 64 64 61 74 61 a4 63 63 69 64 02 64 6d  ockddata.ccid.dm
0020  6f 64 65 65 74 69 6d 65 64 65 67 72 61 6e 74 a4  odeetimedegrant.
0030  67 63 6f 75 6e 74 65 72 19 04 13 67 65 78 70 69  gcounter...gexpi
0040  72 65 73 1a 6a f7 6d 59 67 73 69 67 5f 62 36 34  res.j.mYgsig_b64
0050  58 40 7f 28 f0 25 a9 01 69 08 30 51 ad b6 73 5b  X@.(.%..i.0Q..s[
      ... 119 more bytes (215 in all)
```

**Device → controller**: `rsp` `unlock`

```json
{
  "type": "rsp",
  "op": "unlock",
  "re": 17,
  "data": {
    "cid": 2,
    "state": "unlocked",
    "duration_ms": 5000
  }
}
```

On the wire, 69 bytes (length, then CBOR):

```
0000  00 00 00 41 a4 62 6f 70 66 75 6e 6c 6f 63 6b 62  ...A.bopfunlockb
0010  72 65 11 64 64 61 74 61 a3 63 63 69 64 02 65 73  re.ddata.ccid.es
0020  74 61 74 65 68 75 6e 6c 6f 63 6b 65 64 6b 64 75  tatehunlockedkdu
0030  72 61 74 69 6f 6e 5f 6d 73 19 13 88 64 74 79 70  ration_ms...dtyp
0040  65 63 72 73 70                                   ecrsp
```

**Device → controller**: `evt` `lock_state`. The lock state, as an event.

```json
{
  "type": "evt",
  "op": "lock_state",
  "seq": 1192,
  "mono": 8240990,
  "ts": "2026-11-13T20:04:16.130Z",
  "data": {
    "cid": 2,
    "state": "locked",
    "cause": "timeout"
  }
}
```

On the wire, 112 bytes (length, then CBOR):

```
0000  00 00 00 6c a6 62 6f 70 6a 6c 6f 63 6b 5f 73 74  ...l.bopjlock_st
0010  61 74 65 62 74 73 78 18 32 30 32 36 2d 31 31 2d  atebtsx.2026-11-
0020  31 33 54 32 30 3a 30 34 3a 31 36 2e 31 33 30 5a  13T20:04:16.130Z
0030  63 73 65 71 19 04 a8 64 64 61 74 61 a3 63 63 69  cseq...ddata.cci
0040  64 02 65 63 61 75 73 65 67 74 69 6d 65 6f 75 74  d.ecausegtimeout
0050  65 73 74 61 74 65 66 6c 6f 63 6b 65 64 64 6d 6f  estateflockeddmo
      ... 16 more bytes (112 in all)
```

## A refusal

Errors answer a command by its id and carry a code. A grant that fails its checks is refused and the lock does not move.

**Device → controller**: `err` `unlock`

```json
{
  "type": "err",
  "op": "unlock",
  "re": 18,
  "data": {
    "code": "replay",
    "message": "grant counter not above last accepted"
  }
}
```

On the wire, 93 bytes (length, then CBOR):

```
0000  00 00 00 59 a4 62 6f 70 66 75 6e 6c 6f 63 6b 62  ...Y.bopfunlockb
0010  72 65 12 64 64 61 74 61 a2 64 63 6f 64 65 66 72  re.ddata.dcodefr
0020  65 70 6c 61 79 67 6d 65 73 73 61 67 65 78 25 67  eplaygmessagex%g
0030  72 61 6e 74 20 63 6f 75 6e 74 65 72 20 6e 6f 74  rant counter not
0040  20 61 62 6f 76 65 20 6c 61 73 74 20 61 63 63 65   above last acce
0050  70 74 65 64 64 74 79 70 65 63 65 72 72           pteddtypecerr
```

## Large messages: fragments

A message longer than the peer's `max_msg` is sent in `frag` pieces and reassembled. A hybrid grant (ECDSA and ML-DSA-44 signatures together) makes an `unlock` of about 2.6 KB, so it always travels this way.

**Controller → device**: `frag`

```json
{
  "type": "frag",
  "data": {
    "fid": 7,
    "total": 2310,
    "offset": 0,
    "data_b64": "pWR0eXBlY2NtZGJvcGx0cnVzdF91cGRhdGU"
  }
}
```

On the wire, 80 bytes (length, then CBOR):

```
0000  00 00 00 4c a2 64 64 61 74 61 a4 63 66 69 64 07  ...L.ddata.cfid.
0010  65 74 6f 74 61 6c 19 09 06 66 6f 66 66 73 65 74  etotal...foffset
0020  00 68 64 61 74 61 5f 62 36 34 58 1a a5 64 74 79  .hdata_b64X..dty
0030  70 65 63 63 6d 64 62 6f 70 6c 74 72 75 73 74 5f  peccmdbopltrust_
0040  75 70 64 61 74 65 64 74 79 70 65 64 66 72 61 67  updatedtypedfrag
```

## Locking, outputs and inputs

**Controller → device**: `cmd` `lock`. Lock again before the unlock time runs out.

```json
{
  "type": "cmd",
  "op": "lock",
  "id": 19,
  "data": {
    "cid": 2
  }
}
```

On the wire, 37 bytes (length, then CBOR):

```
0000  00 00 00 21 a4 62 69 64 13 62 6f 70 64 6c 6f 63  ...!.bid.bopdloc
0010  6b 64 64 61 74 61 a1 63 63 69 64 02 64 74 79 70  kddata.ccid.dtyp
0020  65 63 63 6d 64                                   eccmd
```

**Device → controller**: `rsp` `lock`

```json
{
  "type": "rsp",
  "op": "lock",
  "re": 19,
  "data": {
    "cid": 2,
    "state": "locked"
  }
}
```

On the wire, 50 bytes (length, then CBOR):

```
0000  00 00 00 2e a4 62 6f 70 64 6c 6f 63 6b 62 72 65  .....bopdlockbre
0010  13 64 64 61 74 61 a2 63 63 69 64 02 65 73 74 61  .ddata.ccid.esta
0020  74 65 66 6c 6f 63 6b 65 64 64 74 79 70 65 63 72  teflockeddtypecr
0030  73 70                                            sp
```

**Controller → device**: `cmd` `set_output`. Drive an auxiliary output.

```json
{
  "type": "cmd",
  "op": "set_output",
  "id": 22,
  "data": {
    "cid": 9,
    "state": "timed",
    "duration_ms": 2000
  }
}
```

On the wire, 70 bytes (length, then CBOR):

```
0000  00 00 00 42 a4 62 69 64 16 62 6f 70 6a 73 65 74  ...B.bid.bopjset
0010  5f 6f 75 74 70 75 74 64 64 61 74 61 a3 63 63 69  _outputddata.cci
0020  64 09 65 73 74 61 74 65 65 74 69 6d 65 64 6b 64  d.estateetimedkd
0030  75 72 61 74 69 6f 6e 5f 6d 73 19 07 d0 64 74 79  uration_ms...dty
0040  70 65 63 63 6d 64                                peccmd
```

**Device → controller**: `rsp` `set_output`

```json
{
  "type": "rsp",
  "op": "set_output",
  "re": 22,
  "data": {
    "cid": 9,
    "state": "on",
    "duration_ms": 2000
  }
}
```

On the wire, 67 bytes (length, then CBOR):

```
0000  00 00 00 3f a4 62 6f 70 6a 73 65 74 5f 6f 75 74  ...?.bopjset_out
0010  70 75 74 62 72 65 16 64 64 61 74 61 a3 63 63 69  putbre.ddata.cci
0020  64 09 65 73 74 61 74 65 62 6f 6e 6b 64 75 72 61  d.estatebonkdura
0030  74 69 6f 6e 5f 6d 73 19 07 d0 64 74 79 70 65 63  tion_ms...dtypec
0040  72 73 70                                         rsp
```

**Device → controller**: `evt` `input_changed`. An input changed, for example the door contact or the exit button.

```json
{
  "type": "evt",
  "op": "input_changed",
  "seq": 1190,
  "mono": 8236420,
  "ts": "2026-11-13T20:04:13.560Z",
  "data": {
    "cid": 3,
    "role": "dps",
    "state": "open",
    "supervision": "normal"
  }
}
```

On the wire, 127 bytes (length, then CBOR):

```
0000  00 00 00 7b a6 62 6f 70 6d 69 6e 70 75 74 5f 63  ...{.bopminput_c
0010  68 61 6e 67 65 64 62 74 73 78 18 32 30 32 36 2d  hangedbtsx.2026-
0020  31 31 2d 31 33 54 32 30 3a 30 34 3a 31 33 2e 35  11-13T20:04:13.5
0030  36 30 5a 63 73 65 71 19 04 a6 64 64 61 74 61 a4  60Zcseq...ddata.
0040  63 63 69 64 03 64 72 6f 6c 65 63 64 70 73 65 73  ccid.drolecdpses
0050  74 61 74 65 64 6f 70 65 6e 6b 73 75 70 65 72 76  tatedopenksuperv
      ... 31 more bytes (127 in all)
```

**Controller → device**: `cmd` `get_input`

```json
{
  "type": "cmd",
  "op": "get_input",
  "id": 23,
  "data": {
    "cid": 3
  }
}
```

On the wire, 42 bytes (length, then CBOR):

```
0000  00 00 00 26 a4 62 69 64 17 62 6f 70 69 67 65 74  ...&.bid.bopiget
0010  5f 69 6e 70 75 74 64 64 61 74 61 a1 63 63 69 64  _inputddata.ccid
0020  03 64 74 79 70 65 63 63 6d 64                    .dtypeccmd
```

**Device → controller**: `rsp` `get_input`

```json
{
  "type": "rsp",
  "op": "get_input",
  "re": 23,
  "data": {
    "cid": 3,
    "role": "dps",
    "state": "closed",
    "supervision": "normal"
  }
}
```

On the wire, 83 bytes (length, then CBOR):

```
0000  00 00 00 4f a4 62 6f 70 69 67 65 74 5f 69 6e 70  ...O.bopiget_inp
0010  75 74 62 72 65 17 64 64 61 74 61 a4 63 63 69 64  utbre.ddata.ccid
0020  03 64 72 6f 6c 65 63 64 70 73 65 73 74 61 74 65  .drolecdpsestate
0030  66 63 6c 6f 73 65 64 6b 73 75 70 65 72 76 69 73  fclosedksupervis
0040  69 6f 6e 66 6e 6f 72 6d 61 6c 64 74 79 70 65 63  ionfnormaldtypec
0050  72 73 70                                         rsp
```

## Reader light, sounder and keypad

**Controller → device**: `cmd` `set_indicator`

```json
{
  "type": "cmd",
  "op": "set_indicator",
  "id": 24,
  "data": {
    "cid": 6,
    "pattern": "on",
    "color": "green",
    "count": 1,
    "on_ms": 1000
  }
}
```

On the wire, 86 bytes (length, then CBOR):

```
0000  00 00 00 52 a4 62 69 64 18 18 62 6f 70 6d 73 65  ...R.bid..bopmse
0010  74 5f 69 6e 64 69 63 61 74 6f 72 64 64 61 74 61  t_indicatorddata
0020  a5 63 63 69 64 06 65 63 6f 6c 6f 72 65 67 72 65  .ccid.ecoloregre
0030  65 6e 65 63 6f 75 6e 74 01 65 6f 6e 5f 6d 73 19  enecount.eon_ms.
0040  03 e8 67 70 61 74 74 65 72 6e 62 6f 6e 64 74 79  ..gpatternbondty
0050  70 65 63 63 6d 64                                peccmd
```

**Device → controller**: `rsp` `set_indicator`

```json
{
  "type": "rsp",
  "op": "set_indicator",
  "re": 24
}
```

On the wire, 36 bytes (length, then CBOR):

```
0000  00 00 00 20 a3 62 6f 70 6d 73 65 74 5f 69 6e 64  ... .bopmset_ind
0010  69 63 61 74 6f 72 62 72 65 18 18 64 74 79 70 65  icatorbre..dtype
0020  63 72 73 70                                      crsp
```

**Device → controller**: `evt` `keypad`. A PIN entered on the keypad.

```json
{
  "type": "evt",
  "op": "keypad",
  "seq": 1196,
  "mono": 8305504,
  "ts": "2026-11-13T20:05:24.644Z",
  "data": {
    "cid": 1,
    "entry": "complete",
    "digits": "4821"
  }
}
```

On the wire, 108 bytes (length, then CBOR):

```
0000  00 00 00 68 a6 62 6f 70 66 6b 65 79 70 61 64 62  ...h.bopfkeypadb
0010  74 73 78 18 32 30 32 36 2d 31 31 2d 31 33 54 32  tsx.2026-11-13T2
0020  30 3a 30 35 3a 32 34 2e 36 34 34 5a 63 73 65 71  0:05:24.644Zcseq
0030  19 04 ac 64 64 61 74 61 a3 63 63 69 64 01 65 65  ...ddata.ccid.ee
0040  6e 74 72 79 68 63 6f 6d 70 6c 65 74 65 66 64 69  ntryhcompletefdi
0050  67 69 74 73 64 34 38 32 31 64 6d 6f 6e 6f 1a 00  gitsd4821dmono..
      ... 12 more bytes (108 in all)
```

## Trust: who may sign grants

The controller installs the list of grant signers the device trusts, with an epoch that only goes up; a removed device's certificate is revoked by raising it.

**Controller → device**: `cmd` `trust_update`

```json
{
  "type": "cmd",
  "op": "trust_update",
  "id": 8,
  "data": {
    "epoch": 13,
    "revoked_hex": [
      "4a1f09c2"
    ],
    "signers_b64": [
      "MIIBdzCCAR2gAwIBAgIU-truncated-for-display"
    ]
  }
}
```

On the wire, 111 bytes (length, then CBOR):

```
0000  00 00 00 6b a4 62 69 64 08 62 6f 70 6c 74 72 75  ...k.bid.bopltru
0010  73 74 5f 75 70 64 61 74 65 64 64 61 74 61 a3 65  st_updateddata.e
0020  65 70 6f 63 68 0d 6b 72 65 76 6f 6b 65 64 5f 68  epoch.krevoked_h
0030  65 78 81 44 4a 1f 09 c2 6b 73 69 67 6e 65 72 73  ex.DJ...ksigners
0040  5f 62 36 34 81 58 1f 30 82 01 77 30 82 01 1d a0  _b64.X.0..w0....
0050  03 02 01 02 02 14 fa da ee 9d c6 ad 79 df 9f a2  ............y...
      ... 15 more bytes (111 in all)
```

**Device → controller**: `rsp` `trust_update`

```json
{
  "type": "rsp",
  "op": "trust_update",
  "re": 8,
  "data": {
    "epoch": 13
  }
}
```

On the wire, 47 bytes (length, then CBOR):

```
0000  00 00 00 2b a4 62 6f 70 6c 74 72 75 73 74 5f 75  ...+.bopltrust_u
0010  70 64 61 74 65 62 72 65 08 64 64 61 74 61 a1 65  pdatebre.ddata.e
0020  65 70 6f 63 68 0d 64 74 79 70 65 63 72 73 70     epoch.dtypecrsp
```

## Status and settings

**Controller → device**: `cmd` `get_status`

```json
{
  "type": "cmd",
  "op": "get_status",
  "id": 11,
  "data": {
    "cid": 2
  }
}
```

On the wire, 43 bytes (length, then CBOR):

```
0000  00 00 00 27 a4 62 69 64 0b 62 6f 70 6a 67 65 74  ...'.bid.bopjget
0010  5f 73 74 61 74 75 73 64 64 61 74 61 a1 63 63 69  _statusddata.cci
0020  64 02 64 74 79 70 65 63 63 6d 64                 d.dtypeccmd
```

**Device → controller**: `rsp` `get_status`

```json
{
  "type": "rsp",
  "op": "get_status",
  "re": 11,
  "data": {
    "components": [
      {
        "cid": 2,
        "kind": "output",
        "state": "locked"
      }
    ]
  }
}
```

On the wire, 81 bytes (length, then CBOR):

```
0000  00 00 00 4d a4 62 6f 70 6a 67 65 74 5f 73 74 61  ...M.bopjget_sta
0010  74 75 73 62 72 65 0b 64 64 61 74 61 a1 6a 63 6f  tusbre.ddata.jco
0020  6d 70 6f 6e 65 6e 74 73 81 a3 63 63 69 64 02 64  mponents..ccid.d
0030  6b 69 6e 64 66 6f 75 74 70 75 74 65 73 74 61 74  kindfoutputestat
0040  65 66 6c 6f 63 6b 65 64 64 74 79 70 65 63 72 73  eflockeddtypecrs
0050  70                                               p
```

**Controller → device**: `cmd` `get_config`

```json
{
  "type": "cmd",
  "op": "get_config",
  "id": 12,
  "data": {
    "keys": [
      "heartbeat_s",
      "link_loss"
    ]
  }
}
```

On the wire, 66 bytes (length, then CBOR):

```
0000  00 00 00 3e a4 62 69 64 0c 62 6f 70 6a 67 65 74  ...>.bid.bopjget
0010  5f 63 6f 6e 66 69 67 64 64 61 74 61 a1 64 6b 65  _configddata.dke
0020  79 73 82 6b 68 65 61 72 74 62 65 61 74 5f 73 69  ys.kheartbeat_si
0030  6c 69 6e 6b 5f 6c 6f 73 73 64 74 79 70 65 63 63  link_lossdtypecc
0040  6d 64                                            md
```

**Device → controller**: `rsp` `get_config`

```json
{
  "type": "rsp",
  "op": "get_config",
  "re": 12,
  "data": {
    "values": {
      "heartbeat_s": 10,
      "link_loss": "secure"
    }
  }
}
```

On the wire, 76 bytes (length, then CBOR):

```
0000  00 00 00 48 a4 62 6f 70 6a 67 65 74 5f 63 6f 6e  ...H.bopjget_con
0010  66 69 67 62 72 65 0c 64 64 61 74 61 a1 66 76 61  figbre.ddata.fva
0020  6c 75 65 73 a2 69 6c 69 6e 6b 5f 6c 6f 73 73 66  lues.ilink_lossf
0030  73 65 63 75 72 65 6b 68 65 61 72 74 62 65 61 74  securekheartbeat
0040  5f 73 0a 64 74 79 70 65 63 72 73 70              _s.dtypecrsp
```

**Controller → device**: `cmd` `set_config`

```json
{
  "type": "cmd",
  "op": "set_config",
  "id": 13,
  "data": {
    "cid": 3,
    "set": {
      "debounce_ms": 50
    }
  }
}
```

On the wire, 62 bytes (length, then CBOR):

```
0000  00 00 00 3a a4 62 69 64 0d 62 6f 70 6a 73 65 74  ...:.bid.bopjset
0010  5f 63 6f 6e 66 69 67 64 64 61 74 61 a2 63 63 69  _configddata.cci
0020  64 03 63 73 65 74 a1 6b 64 65 62 6f 75 6e 63 65  d.cset.kdebounce
0030  5f 6d 73 18 32 64 74 79 70 65 63 63 6d 64        _ms.2dtypeccmd
```

**Device → controller**: `rsp` `set_config`

```json
{
  "type": "rsp",
  "op": "set_config",
  "re": 13,
  "data": {
    "applied": {
      "debounce_ms": 50
    }
  }
}
```

On the wire, 61 bytes (length, then CBOR):

```
0000  00 00 00 39 a4 62 6f 70 6a 73 65 74 5f 63 6f 6e  ...9.bopjset_con
0010  66 69 67 62 72 65 0d 64 64 61 74 61 a1 67 61 70  figbre.ddata.gap
0020  70 6c 69 65 64 a1 6b 64 65 62 6f 75 6e 63 65 5f  plied.kdebounce_
0030  6d 73 18 32 64 74 79 70 65 63 72 73 70           ms.2dtypecrsp
```

**Controller → device**: `cmd` `link_diag`

```json
{
  "type": "cmd",
  "op": "link_diag",
  "id": 15,
  "data": {
    "baseline": false
  }
}
```

On the wire, 47 bytes (length, then CBOR):

```
0000  00 00 00 2b a4 62 69 64 0f 62 6f 70 69 6c 69 6e  ...+.bid.bopilin
0010  6b 5f 64 69 61 67 64 64 61 74 61 a1 68 62 61 73  k_diagddata.hbas
0020  65 6c 69 6e 65 f4 64 74 79 70 65 63 63 6d 64     eline.dtypeccmd
```

**Device → controller**: `rsp` `link_diag`

```json
{
  "type": "rsp",
  "op": "link_diag",
  "re": 15,
  "data": {
    "phy": "hpsp-l",
    "link": "up",
    "speed_mbps": 10,
    "cable": "ok",
    "snr_margin_db": 14,
    "rx_errors": 0,
    "baseline_delta": "none"
  }
}
```

On the wire, 123 bytes (length, then CBOR):

```
0000  00 00 00 77 a4 62 6f 70 69 6c 69 6e 6b 5f 64 69  ...w.bopilink_di
0010  61 67 62 72 65 0f 64 64 61 74 61 a7 63 70 68 79  agbre.ddata.cphy
0020  66 68 70 73 70 2d 6c 64 6c 69 6e 6b 62 75 70 65  fhpsp-ldlinkbupe
0030  63 61 62 6c 65 62 6f 6b 69 72 78 5f 65 72 72 6f  cablebokirx_erro
0040  72 73 00 6a 73 70 65 65 64 5f 6d 62 70 73 0a 6d  rs.jspeed_mbps.m
0050  73 6e 72 5f 6d 61 72 67 69 6e 5f 64 62 0e 6e 62  snr_margin_db.nb
      ... 27 more bytes (123 in all)
```

## Device events

Events the device sends without being asked.

**Device → controller**: `evt` `boot`. The device started, and why.

```json
{
  "type": "evt",
  "op": "boot",
  "seq": 1280,
  "mono": 12,
  "data": {
    "reason": "power_on",
    "fw_version": "1.4.2",
    "seq_base": 1280
  }
}
```

On the wire, 86 bytes (length, then CBOR):

```
0000  00 00 00 52 a5 62 6f 70 64 62 6f 6f 74 63 73 65  ...R.bopdbootcse
0010  71 19 05 00 64 64 61 74 61 a3 66 72 65 61 73 6f  q...ddata.freaso
0020  6e 68 70 6f 77 65 72 5f 6f 6e 68 73 65 71 5f 62  nhpower_onhseq_b
0030  61 73 65 19 05 00 6a 66 77 5f 76 65 72 73 69 6f  ase...jfw_versio
0040  6e 65 31 2e 34 2e 32 64 6d 6f 6e 6f 0c 64 74 79  ne1.4.2dmono.dty
0050  70 65 63 65 76 74                                pecevt
```

**Device → controller**: `evt` `power_status`. Power and battery.

```json
{
  "type": "evt",
  "op": "power_status",
  "seq": 1201,
  "mono": 8420011,
  "ts": "2026-11-13T20:07:00.001Z",
  "data": {
    "cid": 10,
    "ac": "fail",
    "battery": "ok",
    "output_mv": 12400,
    "load_ma": 840,
    "zones": [
      {
        "zone": 0,
        "state": "on",
        "fault": false
      }
    ]
  }
}
```

On the wire, 160 bytes (length, then CBOR):

```
0000  00 00 00 9c a6 62 6f 70 6c 70 6f 77 65 72 5f 73  .....boplpower_s
0010  74 61 74 75 73 62 74 73 78 18 32 30 32 36 2d 31  tatusbtsx.2026-1
0020  31 2d 31 33 54 32 30 3a 30 37 3a 30 30 2e 30 30  1-13T20:07:00.00
0030  31 5a 63 73 65 71 19 04 b1 64 64 61 74 61 a6 62  1Zcseq...ddata.b
0040  61 63 64 66 61 69 6c 63 63 69 64 0a 65 7a 6f 6e  acdfailccid.ezon
0050  65 73 81 a3 64 7a 6f 6e 65 00 65 66 61 75 6c 74  es..dzone.efault
      ... 64 more bytes (160 in all)
```

**Device → controller**: `evt` `security_event`. A security event, for example tamper.

```json
{
  "type": "evt",
  "op": "security_event",
  "seq": 1240,
  "mono": 8900005,
  "ts": "2026-11-13T20:10:00.005Z",
  "data": {
    "kind": "tamper",
    "source": "enclosure"
  }
}
```

On the wire, 113 bytes (length, then CBOR):

```
0000  00 00 00 6d a6 62 6f 70 6e 73 65 63 75 72 69 74  ...m.bopnsecurit
0010  79 5f 65 76 65 6e 74 62 74 73 78 18 32 30 32 36  y_eventbtsx.2026
0020  2d 31 31 2d 31 33 54 32 30 3a 31 30 3a 30 30 2e  -11-13T20:10:00.
0030  30 30 35 5a 63 73 65 71 19 04 d8 64 64 61 74 61  005Zcseq...ddata
0040  a2 64 6b 69 6e 64 66 74 61 6d 70 65 72 66 73 6f  .dkindftamperfso
0050  75 72 63 65 69 65 6e 63 6c 6f 73 75 72 65 64 6d  urceienclosuredm
      ... 17 more bytes (113 in all)
```

**Device → controller**: `evt` `events_dropped`. Events were lost because the buffer was full.

```json
{
  "type": "evt",
  "op": "events_dropped",
  "seq": 1231,
  "mono": 9112004,
  "data": {
    "from_seq": 1204,
    "to_seq": 1229,
    "count": 26,
    "lowest_priority": "low"
  }
}
```

On the wire, 105 bytes (length, then CBOR):

```
0000  00 00 00 65 a5 62 6f 70 6e 65 76 65 6e 74 73 5f  ...e.bopnevents_
0010  64 72 6f 70 70 65 64 63 73 65 71 19 04 cf 64 64  droppedcseq...dd
0020  61 74 61 a4 65 63 6f 75 6e 74 18 1a 66 74 6f 5f  ata.ecount..fto_
0030  73 65 71 19 04 cd 68 66 72 6f 6d 5f 73 65 71 19  seq...hfrom_seq.
0040  04 b4 6f 6c 6f 77 65 73 74 5f 70 72 69 6f 72 69  ..olowest_priori
0050  74 79 63 6c 6f 77 64 6d 6f 6e 6f 1a 00 8b 09 c4  tyclowdmono.....
      ... 9 more bytes (105 in all)
```

## Ending a session

**Controller → device**: `cmd` `goodbye`

```json
{
  "type": "cmd",
  "op": "goodbye",
  "id": 40,
  "data": {
    "reason": "firmware_update"
  }
}
```

On the wire, 59 bytes (length, then CBOR):

```
0000  00 00 00 37 a4 62 69 64 18 28 62 6f 70 67 67 6f  ...7.bid.(bopggo
0010  6f 64 62 79 65 64 64 61 74 61 a1 66 72 65 61 73  odbyeddata.freas
0020  6f 6e 6f 66 69 72 6d 77 61 72 65 5f 75 70 64 61  onofirmware_upda
0030  74 65 64 74 79 70 65 63 63 6d 64                 tedtypeccmd
```

**Device → controller**: `rsp` `goodbye`

```json
{
  "type": "rsp",
  "op": "goodbye",
  "re": 40
}
```

On the wire, 30 bytes (length, then CBOR):

```
0000  00 00 00 1a a3 62 6f 70 67 67 6f 6f 64 62 79 65  .....bopggoodbye
0010  62 72 65 18 28 64 74 79 70 65 63 72 73 70        bre.(dtypecrsp
```

## Firmware update

The image is sent in chunks and only takes effect after `fw_commit` and the device's own checks.

**Controller → device**: `cmd` `fw_begin`

```json
{
  "type": "cmd",
  "op": "fw_begin",
  "id": 90,
  "data": {
    "size": 183296,
    "sha256_hex": "5d41402abc4b2a76b9719d911017c592a1b2c3d4e5f60718293a4b5c6d7e8f90",
    "version": "1.4.3",
    "chunk": 768
  }
}
```

On the wire, 115 bytes (length, then CBOR):

```
0000  00 00 00 6f a4 62 69 64 18 5a 62 6f 70 68 66 77  ...o.bid.Zbophfw
0010  5f 62 65 67 69 6e 64 64 61 74 61 a4 64 73 69 7a  _beginddata.dsiz
0020  65 1a 00 02 cc 00 65 63 68 75 6e 6b 19 03 00 67  e.....echunk...g
0030  76 65 72 73 69 6f 6e 65 31 2e 34 2e 33 6a 73 68  versione1.4.3jsh
0040  61 32 35 36 5f 68 65 78 58 20 5d 41 40 2a bc 4b  a256_hexX ]A@*.K
0050  2a 76 b9 71 9d 91 10 17 c5 92 a1 b2 c3 d4 e5 f6  *v.q............
      ... 19 more bytes (115 in all)
```

**Device → controller**: `rsp` `fw_begin`

```json
{
  "type": "rsp",
  "op": "fw_begin",
  "re": 90,
  "data": {
    "resume_at": 0
  }
}
```

On the wire, 48 bytes (length, then CBOR):

```
0000  00 00 00 2c a4 62 6f 70 68 66 77 5f 62 65 67 69  ...,.bophfw_begi
0010  6e 62 72 65 18 5a 64 64 61 74 61 a1 69 72 65 73  nbre.Zddata.ires
0020  75 6d 65 5f 61 74 00 64 74 79 70 65 63 72 73 70  ume_at.dtypecrsp
```

**Controller → device**: `cmd` `fw_chunk`

```json
{
  "type": "cmd",
  "op": "fw_chunk",
  "id": 91,
  "data": {
    "offset": 0,
    "data_b64": "SFBTUC1GVwEEAwAAAAcAAMwCAEhQU1AgZXhhbXBsZSBpbWFnZSBoZWFkZXI"
  }
}
```

On the wire, 100 bytes (length, then CBOR):

```
0000  00 00 00 60 a4 62 69 64 18 5b 62 6f 70 68 66 77  ...`.bid.[bophfw
0010  5f 63 68 75 6e 6b 64 64 61 74 61 a2 66 6f 66 66  _chunkddata.foff
0020  73 65 74 00 68 64 61 74 61 5f 62 36 34 58 2c 48  set.hdata_b64X,H
0030  50 53 50 2d 46 57 01 04 03 00 00 00 07 00 00 cc  PSP-FW..........
0040  02 00 48 50 53 50 20 65 78 61 6d 70 6c 65 20 69  ..HPSP example i
0050  6d 61 67 65 20 68 65 61 64 65 72 64 74 79 70 65  mage headerdtype
      ... 4 more bytes (100 in all)
```

**Device → controller**: `rsp` `fw_chunk`

```json
{
  "type": "rsp",
  "op": "fw_chunk",
  "re": 91,
  "data": {
    "next": 768
  }
}
```

On the wire, 45 bytes (length, then CBOR):

```
0000  00 00 00 29 a4 62 6f 70 68 66 77 5f 63 68 75 6e  ...).bophfw_chun
0010  6b 62 72 65 18 5b 64 64 61 74 61 a1 64 6e 65 78  kbre.[ddata.dnex
0020  74 19 03 00 64 74 79 70 65 63 72 73 70           t...dtypecrsp
```

**Controller → device**: `cmd` `fw_commit`

```json
{
  "type": "cmd",
  "op": "fw_commit",
  "id": 330
}
```

On the wire, 33 bytes (length, then CBOR):

```
0000  00 00 00 1d a3 62 69 64 19 01 4a 62 6f 70 69 66  .....bid..Jbopif
0010  77 5f 63 6f 6d 6d 69 74 64 74 79 70 65 63 63 6d  w_commitdtypeccm
0020  64                                               d
```

**Device → controller**: `rsp` `fw_commit`

```json
{
  "type": "rsp",
  "op": "fw_commit",
  "re": 330,
  "data": {
    "state": "pending_confirm",
    "version": "1.4.3"
  }
}
```

On the wire, 75 bytes (length, then CBOR):

```
0000  00 00 00 47 a4 62 6f 70 69 66 77 5f 63 6f 6d 6d  ...G.bopifw_comm
0010  69 74 62 72 65 19 01 4a 64 64 61 74 61 a2 65 73  itbre..Jddata.es
0020  74 61 74 65 6f 70 65 6e 64 69 6e 67 5f 63 6f 6e  tateopending_con
0030  66 69 72 6d 67 76 65 72 73 69 6f 6e 65 31 2e 34  firmgversione1.4
0040  2e 33 64 74 79 70 65 63 72 73 70                 .3dtypecrsp
```

**Controller → device**: `cmd` `fw_status`

```json
{
  "type": "cmd",
  "op": "fw_status",
  "id": 331
}
```

On the wire, 33 bytes (length, then CBOR):

```
0000  00 00 00 1d a3 62 69 64 19 01 4b 62 6f 70 69 66  .....bid..Kbopif
0010  77 5f 73 74 61 74 75 73 64 74 79 70 65 63 63 6d  w_statusdtypeccm
0020  64                                               d
```

**Device → controller**: `rsp` `fw_status`

```json
{
  "type": "rsp",
  "op": "fw_status",
  "re": 331,
  "data": {
    "state": "receiving",
    "version": "1.4.2",
    "security_version": 7,
    "received": 92160
  }
}
```

On the wire, 101 bytes (length, then CBOR):

```
0000  00 00 00 61 a4 62 6f 70 69 66 77 5f 73 74 61 74  ...a.bopifw_stat
0010  75 73 62 72 65 19 01 4b 64 64 61 74 61 a4 65 73  usbre..Kddata.es
0020  74 61 74 65 69 72 65 63 65 69 76 69 6e 67 67 76  tateireceivinggv
0030  65 72 73 69 6f 6e 65 31 2e 34 2e 32 68 72 65 63  ersione1.4.2hrec
0040  65 69 76 65 64 1a 00 01 68 00 70 73 65 63 75 72  eived...h.psecur
0050  69 74 79 5f 76 65 72 73 69 6f 6e 07 64 74 79 70  ity_version.dtyp
      ... 5 more bytes (101 in all)
```

## Other commands in the specification

The specification also defines commands for transparent smart-card access (`card_open`, `card_apdu`, `card_close`, `card_pin_verify`), a serial pass-through (`serial_tx`, `set_serial`, `get_serial`), door operators and counters (`operator_open`, `get_counters`, `reset_counters`), the guarded factory-reset sequence (`reset_authorize`, `factory_reset`, `reset_cancel`, `anchor_install`), and certificate renewal (`cert_renew_request`). Their examples are in the specification.
