# Open5GS Development Notes
# Created: 2026-04-21

## Environment

- Source location: `/home/steve/Documents/open5gs-main/`
- Build directory: `/home/steve/Documents/open5gs-main/build/`
- OS: Ubuntu 22.04
- Compiler: gcc 11.4.0
- Build system: Meson + Ninja

## Build System Explained

Open5GS uses **Meson** (configure step) and **Ninja** (build step) on top of gcc:

```
Source .c/.h files
       │
       ▼
   meson setup build    ← run ONCE to configure (generates build plan)
       │
       ▼
   ninja -C build       ← compiles everything (took 4019 steps first time)
       │
       ▼
   Binaries in build/src/
```

## Dependencies Installed

The following packages were needed beyond the standard apt command:

```bash
sudo apt install libmicrohttpd-dev libnghttp2-dev libcurl4-gnutls-dev libidn-dev
```

Full dependency install command:
```bash
sudo apt install python3-pip python3-setuptools python3-wheel ninja-build build-essential flex bison git cmake libsctp-dev libgnutls28-dev libgcrypt-dev libssl-dev libmongoc-dev libbson-dev libyaml-dev libnghttp2-dev libmicrohttpd-dev libcurl4-gnutls-dev libnghttp2-dev libtins-dev libtalloc-dev meson libmicrohttpd-dev libidn-dev
```

## First Build

```bash
cd /home/steve/Documents/open5gs-main
meson setup build
ninja -C build
# Completed: [4019/4019] Linking target tests/transfer/transfer-error
```

## Incremental Build (MME only)

After any change to `src/mme/` files:

```bash
ninja -C build src/mme/open5gs-mmed
# Only 3 steps: compile changed file, link libmme.a, link binary
```

This is the fast development cycle — seconds rather than minutes.

## MME Binary Location

```
build/src/mme/open5gs-mmed    (3.8MB, dynamically linked, with debug info)
```

## Deploying a Modified MME Binary

```bash
sudo systemctl stop open5gs-mmed
sudo cp build/src/mme/open5gs-mmed /usr/bin/open5gs-mmed
sudo systemctl start open5gs-mmed
```

## MME Source Structure (src/mme/ — 69 files)

| File group | Purpose |
|---|---|
| `emm-*.c/h` | EMM (EPS Mobility Management) — attach, authentication, tracking area |
| `esm-*.c/h` | ESM (EPS Session Management) — bearer setup |
| `s1ap-*.c/h` | S1AP protocol towards eNodeB |
| `mme-s6a-*.c/h` | Diameter S6a towards HSS (Summa) |
| `mme-s11-*.c/h` | GTP-C S11 interface towards SGW |
| `mme-gn-*.c/h` | Gn interface (2G/3G interworking) |
| `nas-*.c/h` | NAS security and path |
| `sgsap-*.c/h` | SGsAP interface (SMS via MSC/VLR) |
| `mme-context.c/h` | Central MME state — UE contexts, eNB info |
| `mme-sm.c/h` | MME state machine |
| `mme-timer.c/h` | Timer management |

## Shared Library Dependencies

Open5GS binaries are dynamically linked — unlike Go binaries they need
shared libraries (.so files) present on the runtime server.

To see what a binary needs at runtime:
```bash
ldd build/src/mme/open5gs-mmed
```

Runtime servers need the non-dev versions of libraries:
- `libsctp` (not libsctp-dev)
- `libgnutls30` (not libgnutls28-dev)
- `libmongoc-1.0-0` (not libmongoc-dev)
- etc.

## Key C Concepts (for reference)

- `.h` files — header files: function declarations, struct definitions, constants.
  Think of them as the table of contents / interface contract. Compile time only.
- `.c` files — source files: actual function implementations. Compile time only.
- `.so` files — shared objects: compiled libraries loaded at runtime.
  Same concept as Kamailio modules (tm.so, registrar.so etc.)
- `-dev` packages — contain both .h headers AND .so files (needed on build machine)
- Non-dev packages — contain only .so files (needed on runtime/production server)

## Areas of Interest

- MME modifications and bug fixes — primary interest
- S6a Diameter interface towards Summa HSS
- SGsAP interface (relevant to SMS path)


## SLg / SLs Interfaces / Location Based Services (LBS)

**Status:** Neither SLg nor SLs implemented in open5gs. Planned contribution
in a few months (after IMS project). A Motorola/netEPC core is available that
supports SLg — use it to capture real Wireshark/pcap traces of PLR/PLA/LRR/LRA
exchanges AND S1AP/LPPa exchanges as implementation reference.

**Current state of open5gs:**
- No SLg or SLs implementation anywhere in the codebase
- Diameter lib directory has: s6a, cx, gx, gy, rx, s6b, swx — but NO slg
- MME tracks UE location internally (TAI, ECGI, timestamps) for handover only
- No exposure of location data to a GMLC

---

**Interface Protocols — CORRECTED:**

| Interface | Between | Protocol | Transport | Spec |
|---|---|---|---|---|
| SLg | MME ↔ GMLC | Diameter | TCP/SCTP | 3GPP TS 29.172 |
| SLs | MME ↔ E-SMLC | **LCS-AP** (NOT Diameter) | **SCTP port 9082** | 3GPP TS 29.171 |
| S1AP | MME ↔ eNB | S1AP | SCTP | 3GPP TS 36.413 |
| LPPa | E-SMLC ↔ eNB | LPPa | Tunnelled via SLs/S1AP | 3GPP TS 36.455 |

**SLs uses LCS-AP** — binary ASN.1 encoded over SCTP, similar in structure to
S1AP. open5gs already has SCTP and ASN.1 infrastructure for S1AP so SLs follows
the same pattern. NOT Diameter.

---

**Architecture with E-SMLC (partner is building this):**

```
GMLC ──SLg (Diameter)──► MME ──SLs (LCS-AP/SCTP)──► E-SMLC (partner)
                          │                               │
                          │ S1AP (LPPa tunnelled)         │ LPPa
                          ▼                               ▼
                        Nokia Flexi Zone eNB ◄────────────┘
                          │
                          │ LPP over RRC
                          ▼
                          UE
```

---

**Positioning methods available (Nokia Flexi Zone Band 38 TDD):**

Nokia Flexi Zone 472939A fully supports PRS/OTDOA. Full BTS tool access
confirmed — PRS parameters can be configured without Nokia support.

| Method | Accuracy | eNB requirement | Notes |
|---|---|---|---|
| E-CID (cell-ID + TA) | 100m-few km | Nothing extra | Start here — MME already has data |
| OTDOA | 50-200m | PRS must be enabled | Configure prsConfigInfo in BTS tool |
| A-GNSS | 5-15m | Passthrough only | UE needs GPS visibility |

**PRS configuration for OTDOA** — in Nokia BTS tool look for:
- `posMeasConfig` / `otdoaEnabled`
- `prsConfigInfo` — bandwidth, subframe offset (must differ per cell)
- 4 cells available — sufficient for OTDOA triangulation if coverage overlaps

---

**What the MME needs to implement:**

With E-SMLC handling all positioning intelligence, the MME becomes a smart relay:

| Task | Complexity | Notes |
|---|---|---|
| SLg Diameter dictionary (PLR/PLA/LRR/LRA) | Medium | New lib/diameter/slg/ |
| SLs LCS-AP (ELP messages) | Medium | ASN.1/SCTP — follows S1AP pattern |
| SCTP connection to GMLC | Low | Follows existing S1AP pattern |
| SCTP connection to E-SMLC | Low | Follows existing S1AP pattern |
| Session correlation (PLR→ELP→PLA) | Low-Medium | Match requests/responses by session ID |
| LPPa transparent relay (eNB↔E-SMLC) | Low | Opaque blobs, MME doesn't parse them |
| Location computation | **None** | E-SMLC does this |
| OTDOA calculations | **None** | E-SMLC does this |
| LPP protocol handling | **None** | E-SMLC does this |

**The MME session correlation is the key logic:**
```c
typedef struct {
    uint32_t  slg_sequence;    /* from GMLC PLR */
    uint32_t  sls_sequence;    /* to E-SMLC */
    char      imsi[16];        /* which UE */
    mme_ue_t  *mme_ue;         /* UE context */
} location_session_t;
```

---

**What needs building — revised estimate with E-SMLC:**

| Component | Effort |
|---|---|
| `lib/diameter/slg/` — PLR/PLA/LRR/LRA AVP dictionary | 1-2 weeks |
| `src/mme/mme-slg-*.c/h` — SLg Diameter to GMLC | 2-3 weeks |
| `src/mme/mme-sls-*.c/h` — SLs LCS-AP to E-SMLC | 2-3 weeks |
| Session correlation (SLg ↔ SLs) | 1-2 weeks |
| LPPa relay (S1AP ↔ SLs) | 1 week |
| E-CID basic testing end to end | 2-3 weeks |
| OTDOA testing (after E-SMLC ready) | 2-3 weeks |

Total estimate: **3-4 months** part time alongside other projects.

---

**Pre-implementation checklist:**

1. **Capture pcaps once GMLC and E-SMLC are supplied by partner:**

   The Motorola/netEPC MME supports both SLg and SLs. Once the partner supplies
   the GMLC and E-SMLC, a complete commercial reference system will be available:

   ```
   GMLC (partner) ──SLg──► Motorola MME ──SLs──► E-SMLC (partner)
                                 │
                                 │ S1AP/LPPa
                                 ▼
                            Nokia Flexi Zone
   ```

   Capture simultaneously on all interfaces:

   | Capture | Interface | Content |
   |---|---|---|
   | `slg_plr_pla_ecid.pcap` | SLg | E-CID success |
   | `slg_plr_pla_otdoa.pcap` | SLg | OTDOA success |
   | `slg_plr_pla_agnss.pcap` | SLg | A-GNSS if supported |
   | `slg_plr_pla_timeout.pcap` | SLg | Positioning timeout failure |
   | `slg_lrr_lra.pcap` | SLg | Location reporting |
   | `sls_lcsap_ecid.pcap` | SLs | E-CID SLs side |
   | `sls_lcsap_otdoa.pcap` | SLs | OTDOA SLs side |
   | `sls_esmlc_unreachable.pcap` | SLs | E-SMLC failure case |
   | `s1ap_lppa_otdoa.pcap` | S1 | LPPa eNB side |
   | `s1ap_lppa_ecid.pcap` | S1 | E-CID eNB side |

   **Failure case traces are especially valuable** — specs describe happy paths
   well but failure handling is where implementations differ. Commercial traces
   mean you implement it correctly first time.

   Label and document each pcap clearly — you will need them 6 months later.

2. **Message Sukchan Lee** before starting — confirm no parallel work on SLg/SLs,
   get architectural guidance, agree Diameter library structure
3. **Coordinate with E-SMLC partner** — agree SLs message set, LPPa tunnelling
   approach, error handling, phased positioning method support
4. **Flag to E-SMLC partner:** SLs is LCS-AP over SCTP — NOT Diameter

---

**Contributing back to open5gs:**
- Steve has direct contact with Sukchan Lee (open5gs maintainer)
- Live network with real Nokia eNBs, real handsets, real GMLC = strong test position
- Longer term: P/I/S-CSCF could also be a contribution (open5gs has none)


## Notes for Next Session

- Build environment fully working as of 2026-04-21
- Incremental MME builds confirmed working (3 steps after small change)
- SLg/SLs/LBS work deferred until after IMS project and GMLC arrival (few months)
- Next immediate focus: IMS project (see ~/Documents/claude/IMS/project_notes.md)
- Key correction: SLs is LCS-AP/SCTP not Diameter
