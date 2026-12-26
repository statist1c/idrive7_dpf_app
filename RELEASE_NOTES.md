# DPF/OPF Monitor v0.2.11 — MGU Store, KOMBI and DPF monitoring

- Fixes the installation error reported on iDrive 7 units that cannot read `statusGearboxDrive`.
- The GitHub package uses the same SOME/IP manifest as v0.2.9. You can update directly from v0.2.9.
- Central display alerts remain optional and default to OFF. The GitHub package cannot detect reverse, so enabled alerts can appear while reversing.
- Builds made with a compatible vehicle catalog can still suppress alerts in reverse.
- KOMBI status checks recover after a lost renderer response. Settings show the waiting reason when available. The diagnostic QR includes the last overlay target and state.
- Background DPF monitoring checks soot mass at the end of a cycle and allows up to 30 seconds for a delayed distance reset. Unconfirmed final mass is left blank.

Tested with simulated vehicle catalogs, renderer and diesel data. Vehicle confirmation is pending on the 2019 X5 G05 and 320d G20.
