# Amateur Radio Transmissions — HackerCamp 2026 CTF

**Operator:** Mike Weaver, operating with the **callsign** `KG7ISG`

**Event window:** 29–31 May 2026, Payson Lakes, UT

**Station:** Byonics MicroFox PicCon, 1–5 W, 2 m simplex

**Purpose:** Educational amateur radio activity in conjunction with a
capture-the-flag puzzle event.


All transmissions ID with the operator's FCC callsign per **§97.119** via the
PicCon's built-in CW identifier. This page publicly documents every encoded
transmission and its decoding method so that no transmission qualifies as
"messages encoded for the purpose of obscuring their meaning" under
**§97.113(a)(4)**. Anyone — licensed or not — can decode every signal below
using only the information on this page.

## Transmission 1 — CW beacon

- **Frequency:** 146.610 MHz, FM simplex
- **Mode:** A1A / CW (Morse)
- **Speed:** ~13 WPM
- **Loop interval:** 60–90 s
- **Message (sent in plain Morse):**

  Decode with any Morse reader (`multimon-ng -a MORSE_CW`, `fldigi`, by ear,
  etc.). No cipher; the text is the message.

## Transmission 2 — Two-tone audio beacon

- **Frequency:** 146.560 MHz, FM
- **Mode:** F2D (audio tones inside narrowband FM)
- **Tones:** 440 Hz and 880 Hz (A4 and A5), 100 ms per tone
- **Loop interval:** 30 s

**Encoding (publicly documented):**

The beacon transmits an 8-character ASCII string as a 2-tone audio sequence,
framed by a sync preamble and postamble:

```
[10101010] [1 s silence] [<payload>] [1 s silence] [10101010]
```

- Low tone (440 Hz) = bit `0`
- High tone (880 Hz) = bit `1`
- Each ASCII character is its standard 7-bit value, MSB first
- The opening and closing `10101010` runs are sync markers, not data

Any audio editor (Audacity, Sonic Visualiser) or a one-line decoder
(`minimodem --rx -8 880` for the high tone) will recover the payload as
plain ASCII text. The transmitted string is part of an educational puzzle;
it is not intended to be secret and is fully recoverable from this page.

## Out of fiction

Both transmissions are part of an amateur-radio-themed capture-the-flag
event. Nothing is being obscured: every encoding scheme is published above
in full, every transmission is identified.
