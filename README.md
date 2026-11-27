# Cambridge Audio Azur Control Bus controller (ESP32 + ESPHome)

ESP32 controller for wifi control over my Cambridge Audio **Azur 540A** amplifier
and **Azur 640C** CD player, using Control Bus sockets.
Additionally has a home assistant dashboard card.

## Protocol notes

The Control Bus carries remote-control codes **unmodulated** (no 38 kHz
carrier), TTL level, **positive logic** (idle low). Each unit loops codes
arriving on Control Bus IN out of Control Bus OUT. The units do not repeat
codes from their front-panel IR sensor, so you can't learn codes by listening
to OUT while pressing the remote.

**540A amp: RC-5, address 16**

| Function | Code | Function | Code |
|---|---|---|---|
| Tape Monitor (toggle) | 0 | Volume + | 16 |
| DVD | 1 | Volume − | 17 |
| AV/MD | 2 | Mute (toggle) | 13 |
| Tuner | 3 | Mute on / off | 50 / 51 |
| Aux/Phono | 4 | Power on / off | 14 / 15 |
| CD | 5 | | |

**640C CD player: NECx, address bytes A0 A0**

| Function | Code | Function | Code |
|---|---|---|---|
| Play | 0x15 | Eject | 0x07 |
| Pause | 0x1D | Power on / off | 0x46 / 0x45 |
| Stop | 0x1C | Power toggle | 0x44 |
| Previous / Next | 0x04 / 0x0C | Brightness | 0x47 |
| Rewind / Fast fwd | 0x05 / 0x0D | Number keys | see Cambridge sheet |

Cambridge Audio's code sheets say "NEC", but the 640C's transport keys
only respond to **NECx**: the same bits with a **4.5 ms** header instead of
NEC's 9 ms. With plain NEC only power and brightness work. ESPHome's
`transmit_samsung` produces this framing; the config bit-reverses each byte
because NEC is LSB-first and ESPHome's Samsung encoder is MSB-first
(Play = `0x0505A857`). The format was confirmed from the LIRC recording of the
RC-340AC/540AC/640AC remote in
[probonopd/lirc-remotes](https://github.com/probonopd/lirc-remotes/blob/xml/cambridge_audio/RC-340AC_540AC_640AC.xml).

Codes come from Cambridge Audio's Azur IR code sheets (640C v1/v2, 651A/C,
350A/C, 640T, 650T).

### References

 * https://www.cambridgeaudio.com/sites/default/files/compliance/doc/Azur%20640C_540C_340C%20v1%20-%20IR%20codes%20%281%29.pdf
 * https://github.com/probonopd/lirc-remotes/blob/xml/cambridge_audio/RC-340AC_540AC_640AC.xml

## Setup

1. Install ESPHome (Python 3.13 works; 3.15 doesn't yet):
   ```
   python3.13 -m venv .venv-esphome
   .venv-esphome/bin/pip install esphome
   ```
2. `cp secrets.example.yaml secrets.yaml` and fill it in.
   Generate the API key with `openssl rand -base64 32`.
3. First flash over USB:
   ```
   .venv-esphome/bin/esphome run azur-540a.yaml
   ```
   Later updates go over Wi-Fi.
4. Web page: `http://azur-540a.local/` (log in with `web_username` /
   `web_password`).

