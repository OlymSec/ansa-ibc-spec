# ANSA identity-based cryptography specifications

This repository publishes the ANSA identity-based cryptography specification series. The Chinese text of each part is the original, and the English edition is a translation of it.

| Part | Subject | Edition date | Chinese | English |
|---|---|---|---|---|
| 1 | Master-key generation and identity-key extraction (Crown AH) | 2026-10-20 | [PDF](ansa-standard-part1-common-kgc-zh-ah.pdf) | [PDF](ansa-standard-part1-common-kgc-en-ah.pdf) |
| 2 | Identity-based key encapsulation mechanism (Crown edition) | 2026-10-25 | [PDF](ansa-standard-part2-ibkem-crown-zh.pdf) | [PDF](ansa-standard-part2-ibkem-crown-en.pdf) |
| 3 | Identity-based signatures (randomized signature mode only) | 2026-11-13 | [PDF](ansa-ibs-sc-spec-zh-randomized.pdf) | [PDF](ansa-ibs-sc-spec-en-randomized.pdf) |

## Status

All parts are version 1.0 and were last revised on 2026-12-09. Document numbers have not yet been assigned. The documents were drafted by Shenzhen Olym Infosec following the drafting conventions of GB/T 1.1—2020. Contact details are given on the title page of each document.

## Related repositories

- [ansa-ibkem](https://github.com/OlymSec/ansa-ibkem): C implementation of ANSA-IBKEM1 and ANSA-IBKEM2 accompanying the ANSA-IBKEM paper.
- [ansa-bch](https://github.com/OlymSec/ansa-bch): table-free constant-work BCH decoder for the length-511 subcodes used by ANSA-IBKEM.
- [fxp-fndsa](https://github.com/OlymSec/fxp-fndsa): fixed-point Falcon/FN-DSA library and the paper on fixed-point Antrag signatures and compact identity-based signatures.

These repositories contain research implementations and papers. Their conformance to this specification is not claimed here.
