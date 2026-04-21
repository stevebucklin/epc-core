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


## SLg Interface / Location Based Services (LBS)

**Status:** Not yet implemented in open5gs. Planned contribution in a few months
(after IMS project). A Motorola/netEPC core is available that supports SLg —
use it to capture real Wireshark/pcap traces of PLR/PLA/LRR/LRA exchanges as
implementation reference. Real traffic traces are worth more than spec documents.

**Current state of open5gs:**
- No SLg implementation anywhere in the codebase
- Diameter lib directory has: s6a, cx, gx, gy, rx, s6b, swx — but NO slg
- MME tracks UE location internally (TAI, ECGI, timestamps) for handover purposes only
- No exposure of location data to a GMLC via Diameter

**What needs building (3GPP TS 29.172):**

| Component | Work | Estimated Effort |
|---|---|---|
| `lib/diameter/slg/` — new Diameter dictionary | PLR/PLA/LRR/LRA AVPs | 1-2 weeks |
| `src/mme/mme-slg-*.c/h` — Diameter connection to GMLC | PLR/LRR handlers | 2-3 weeks |
| Basic cell-ID location (ECGI/TAI) | MME already has this data | 1-2 weeks |
| S1AP positioning procedures (OTDOA/A-GNSS) | eNB coordination | 4-6 weeks |
| Testing end to end with real GMLC | | 2-4 weeks |

**Basic cell-ID location is the quick win** — MME already knows the serving cell,
just needs SLg plumbing to expose it. Full OTDOA/A-GNSS positioning is much more work.

**GMLC:** Expected to arrive in a few weeks. Hold off starting SLg until then.

**Contributing back to open5gs:**
- Steve has direct contact with Sukchan Lee (open5gs maintainer)
- Before starting: message Sukchan to confirm nobody else is working on SLg,
  get architectural guidance on Diameter library structure, agree approach upfront
- Having a live network with real handsets and real GMLC to test against is a
  strong position for a contribution — most contributors don't have that
- Longer term: P/I/S-CSCF could also be a contribution (open5gs has none at all)


## Notes for Next Session

- Build environment is fully working as of 2026-04-21
- Incremental MME builds confirmed working (3 steps after small change)
- SLg/LBS work deferred until after IMS project and GMLC arrival (few months)
- Next immediate focus: IMS project (see ~/Documents/claude/IMS/project_notes.md)
