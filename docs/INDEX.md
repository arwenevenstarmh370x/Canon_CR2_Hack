# Canon_CR2_Hack — Documentation & Dataset Index

> Defensive security and digital media forensics repository by MediaTruth documenting proven on-camera execution primitives on Canon EOS 5D Mark II (DIGIC 4 / DryOS) and related DIGIC cameras, plus pixel-physics verification tools, archived Magic Lantern reference source, and known forged `.CR2` forensic samples.

## Web Documentation & Consolidated Reference
- [Web Portal](https://mediatruth.github.io/Canon_CR2_Hack/)
- [Consolidated Reference (`docs/reference.md`)](https://mediatruth.github.io/Canon_CR2_Hack/reference.md) ([repo copy](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/docs/reference.md))
- [Sitemap (`sitemap.xml`)](https://mediatruth.github.io/Canon_CR2_Hack/sitemap.xml)

## Core Documentation
- [Readme.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/Readme.md): Complete technical briefing covering all Canon EOS 5D Mark II firmware versions (1.0.6–2.1.2, including primary hacked firmware 1.1.0 through 2.1.2), `AUTOEXEC.BIN` execution (`0x00800000`), ARMv5TE CP15 I-Cache locking over `ROM0` (`0xFF810000`), `RAW_PHOTO_EDMAC` (`0xC0F04008`), `ObInteg` (`0xC0F0A000`), `JPCORE` (`0xC0E00000`), pixel-physics forensics, and Section 9 on VFX/photobashing composites, narrative laundering, circular authority, and self-referential PRNU loops.
- [Evidence.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/Evidence.md): Empirical verification anchors, ARM946E-S disassembly verification, container vs. pixel-physics parity, and cryptographic hashes of known forged `.CR2` samples.
- [capability_proof_matrix.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/capability_proof_matrix.md): Pipeline stage proof matrix mapping proven hardware capabilities to open-source Magic Lantern files.
- [COUNTER_FORENSICS_AND_DISINFORMATION.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/COUNTER_FORENSICS_AND_DISINFORMATION.md) ([Web Page](https://mediatruth.github.io/Canon_CR2_Hack/counter-forensics-disinformation.html)): Threat taxonomy of anti-forensic interference, data pollution, AI framing manipulation, circular refutations, and platform suppression, plus a 4-point hash-pinned audit checklist.
- [OBJECTIVE_FEEDBACK.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/OBJECTIVE_FEEDBACK.md) ([web](https://mediatruth.github.io/Canon_CR2_Hack/objective-feedback.html)): Objective Feedback & Technical Review Standard (`MT-STD-OF-001`) — findings scope (`F-01`–`F-05`), custody anchors, primary citations, and formal submission template.
- [WHAT_FABRICATORS_GOT_RIGHT.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/WHAT_FABRICATORS_GOT_RIGHT.md) ([web](https://mediatruth.github.io/Canon_CR2_Hack/what-fabricators-got-right.html)): Technical advisory (`MT-ADV-CA-001`) documenting nine surface layers sophisticated `.CR2` fabrications replicate, why self-referenced PRNU and automated forensic dashboards fail against adversarial iteration, and why surface conformity does not prove optical authenticity.
- [HOW_CR2_INJECTION_WORKS.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/HOW_CR2_INJECTION_WORKS.md) ([web](https://mediatruth.github.io/Canon_CR2_Hack/how-cr2-injection-works.html)): Plain-English visual walkthrough showing step-by-step how a fake `.CR2` photo is built from a video cloud outline and Flickr background plates and saved through a Canon EOS 5D Mark II running Magic Lantern.
- [SECURITY.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/SECURITY.md): Security policy, MITRE CWE (`CWE-347`, `CWE-1326`, `CWE-353`), CVSS v3.1 (`5.3 Medium`), and coordinated disclosure standard.
- [CITATION.cff](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/CITATION.cff): Standard Citation File Format metadata (`v1.1.0`) for scholarly citation and Zenodo DOI archiving.
- [scope_non_weaponization_policy.md](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/scope_non_weaponization_policy.md): Scope boundary separating defensive forensic documentation from non-publication of turnkey forgery payloads.

## Reference Code & Forensic Tools
- [edmac_hook_reference.c](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/edmac_hook_reference.c): Non-weaponized architectural reference for `RAW_PHOTO_EDMAC` MMIO inspection and ARM946E-S CP15 D-Cache clean/drain before `JPCORE` read.
- [read_only_cr2_geometry_optical_black_inspector.py](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/read_only_cr2_geometry_optical_black_inspector.py): Read-only Python script inspecting `.CR2` active vs. Optical Black (`OB_left` / `OB_top`) sensor geometry and black-floor calibration.
- [Magic-Lantern-5DMII/](https://github.com/MediaTruth/Canon_CR2_Hack/tree/main/Magic-Lantern-5DMII) ([README](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/Magic-Lantern-5DMII/README.md)): Archived Magic Lantern `unified` branch source tree (`src/boot-hack.c`, `src/cache_hacks.h`, `src/edmac.c`, `src/raw.c`, `platform/5D2.212/consts.h`) and legacy `.FIR` utilities (`FIR_Tools_Legacy/`).

## Forensic Reference Samples & Hashes
- [Fake_CR2/](https://github.com/MediaTruth/Canon_CR2_Hack/tree/main/Fake_CR2) ([README](https://github.com/MediaTruth/Canon_CR2_Hack/blob/main/Fake_CR2/README.md)): 19 known forged Canon EOS 5D Mark II `.CR2` reference samples (`IMG_1827.CR2`–`IMG_1855.CR2`) and cryptographic hash ledgers (`Hashes_of_Known_CR2_Fakes.csv`, `Hashes_of_Known_CR2_Fakes.txt`).

## Related MediaTruth Research & Repositories
- [MediaTruth Research Portal](https://mediatruth.github.io/) ([Index](https://mediatruth.github.io/INDEX.md))
- [CR2-Editor](https://github.com/MediaTruth/CR2-Editor)
- [CR2_Editor-_Scripts](https://github.com/MediaTruth/CR2_Editor-_Scripts)
- [Noise-Generator](https://github.com/MediaTruth/Noise-Generator)
- [CR2-Files](https://github.com/MediaTruth/CR2-Files)
- [All MediaTruth Repositories](https://github.com/MediaTruth)
