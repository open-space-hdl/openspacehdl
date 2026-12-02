# Changelog

All notable changes of the package. Versions follow [semantic versioning](https://semver.org).

## Unreleased

### Changed

- `openspacehdl info` shows Open1553 as public at TRL 3 with its documentation: the family data come from website
  commit efec25c, which makes the Open1553 card public.

## 0.3.0 - 2026-12-02

The package carries the first releases of the family at TRL 4, OpenFibre, OpenRMAP, OpenSPP and OpenCompact v1.0.0,
and reference-systems v0.4.0 with the hardware test report of spfi_compress. It is the first version that the
workflow `Release` uploads to PyPI through Trusted Publishing.

### Added

- Publishing through Trusted Publishing: the workflow `release.yml` uploads the wheel of a GitHub release to PyPI
  when the maintainer publishes the release (environment `pypi`, tags `v*` only). It does not build; it checks the
  tag, the files of the release, the SHA-256, the metadata version and the file limit before the upload, and the
  upload carries a digital attestation (PEP 740). A test keeps it the only workflow that can request an OIDC token,
  without a checkout in its publishing job and with every action pinned to a commit (release checklist, section 5).

### Changed

- The lock takes the website commit e7fc648 with the catalog b671a0965484 (Composer generator 0.11.3-beta), which
  pins the first releases at TRL 4: OpenFibre v1.0.0 (was v0.1.5), OpenRMAP v1.0.0 (was v0.1.2), OpenSPP v1.0.0 (was
  v0.2.1) and OpenCompact v1.0.0 (was v0.3.2). Their HDL is that of the previous releases; the changes are in their
  documents (TRL 4 statement). OpenWire v0.1.1, OpenCrypto v0.1.1, Open Logic FT 4.8.0-ft.2 and UVVM are unchanged.
- reference-systems v0.4.0 (was v0.3.1): the hardware test report of spfi_compress (the TRL 4 evidence of the cores
  in the system), the link and error test cases of spfi_compress in spfi_encrypt and spfi_compress_encrypt
  (TC-RS-HW-11 to 17, in spfi_encrypt also TC-RS-HW-08 and 09), the split check of TC-RS-HW-12 and the systems on
  the 1.0.0 cores. The HDL that the build reads is that of v0.3.0 apart from comment lines: a device image of
  spfi_compress built from 0.2.x serves 0.3.0.
- `openspacehdl info` lists OpenISP and shows the TRL 4 status of OpenFibre, OpenRMAP, OpenSPP, OpenCompact and
  Open Logic FT: the family data come from website commit e7fc648.

## 0.2.1 - 2026-11-25

A hotfix release: the package carries reference-systems v0.3.1 in place of v0.3.0. Every other pin is that of 0.2.0:
the website commit of the catalog, the cores, Open Logic FT and UVVM.

### Changed

- reference-systems v0.3.1, a hotfix of the hardware test software of spfi_compress after the lab run of 0.2.0:
  TC-RS-HW-12 (far-end link reset) accepts what a restart of the link moves by design: one expiry of the alignment
  watchdog of OpenFibre during the link start (`ML_ALIGN_TIMEOUTS`) and the cause of a retry (`CRC16`, `CRC8`,
  `FRAME` or `SEQUENCE` of `DL_ERRORS` with its counter), the cause only when `DL_ERRORS` held it when the link was
  back, before the images. TC-RS-HW-13 (lane removal) accepts the sequence error of the realignment with its retry.

  Its HDL, Composer files and cores are those of v0.3.0: a device image built from 0.2.0 stays valid.

## 0.2.0 - 2026-11-19

The package carries the cores on Open Logic FT 4.8.0-ft.2 and reference-systems v0.3.0, whose systems have a
pipeline reset: their Composer files have `formatVersion` 3 with a reset group.

### Added

- Composer system files of `formatVersion` 3 (reset groups, Composer 0.10.0-beta): `new` and `update` check them
  against `system-3.json` and refuse a reset group that the resolved netlist does not have with the same source; the
  checked system carries the reset groups (`openspacehdl.composer.ResetGroup`), and the header of the generated
  harness names them. `tools/lock.py` takes every `system-<n>.json` of the website commit. The JSON Schema validator
  of the package supports `uniqueItems`. The wheel carries `system-3.json` of the website commit of its lock.

### Changed

- The lock takes the website commit of the catalog with the releases of the cores on Open Logic FT 4.8.0-ft.2, the
  fault-tolerant fork based on Open Logic 4.8.0 (was 4.7.0-ft.11): OpenWire v0.1.1 (was v0.1.0), OpenRMAP v0.1.2
  (was v0.1.1), OpenSPP v0.2.1 (was v0.1.0), OpenFibre v0.1.5 (was v0.1.4), OpenCrypto v0.1.1 (was v0.1.0) and
  OpenCompact v0.3.2 (was v0.3.0). UVVM is unchanged. The changes of each core are in its own changelog.
- reference-systems v0.3.0 (was v0.2.1): the pipeline reset in all three systems, a reset controller on the
  AXI4-Lite decoder that resets the processing path on command over RMAP with the link up (the reset group `pipe`
  of the Composer file), its hardware tests TC-RS-HW-19 to 23, and every core on Open Logic FT 4.8.0-ft.2. The HDL
  changes: a device image built from 0.1.x does not serve 0.2.0.
- The portal pins follow the releases of the cores on Open Logic FT 4.8.0-ft.2, whose documentation sites build
  with Markdown 3.11.3 (OpenWire, OpenSPP and OpenCrypto also with selectolax 1.0.0, their own pin).
- Composer generator 0.11.3-beta (website 6952413, catalog 75afe851b7e7) is a tested generator, on the evidence
  of the CI job `systems`.

## 0.1.1 - 2026-11-18

A hotfix release: the package carries reference-systems v0.2.1 in place of v0.2.0. Every other pin is that of 0.1.0:
the website commit of the catalog, the cores, Open Logic FT and UVVM.

### Changed

- reference-systems v0.2.1, a hotfix of its hardware test software after the first lab run of spfi_compress:
  - no operator step: TC-RS-HW-12 resets the link of the STAR-Ultra through the library of the STAR-Ultra PCIe
    Interface (`--far-end-port`, default 1);
  - after a failure the run goes on with a recovery (`--stop-at-first-failure` keeps the old behaviour);
  - a quiet `run.log`, one event per wait, failures with register and field names and the state of the system
    after a failure;
  - the rate of TC-RS-HW-09 from the transfer alone;
  - `--image` records the device image, and the report counts the results.

  Its HDL, Composer files and cores are those of v0.2.0: a device image built from 0.1.0 stays valid. On the test
  computer the far-end software now includes the Python package of the STAR-Ultra PCIe Interface;
  `--check-environment` reports it.

## 0.1.0 - 2026-10-31

### Added

- Lock manifest model and consistency rules (`openspacehdl.lock`), `tools/lock.py` to write and check the manifest,
  and `tools/check.py` for the quality gates. No package version carries a manifest yet.
- Source snapshots: the manifest lists every snapshot file with its SHA-256; `tools/snapshot.py` writes the
  snapshots, `tools/wheel_check.py` checks a wheel (rules L6 to L9), `tools/check.py --real-build` builds one.
- The licence expression of the package covers the bundled content: `MIT AND LicenseRef-PSI-HDL-1.0 AND Apache-2.0`,
  with the licence texts in `src/openspacehdl/licenses/`.
- `openspacehdl.add_core(vu, core)` and `openspacehdl.add_uvvm(vu)` for VUnit, with the errors `UnknownCoreError`,
  `OpenLogicConflictError` and `LibraryConflictError`; `openspacehdl lock` shows the lock manifest.

- Git bundles of every repository of the lock manifest (the pinned commit with its history and published tags) and
  `openspacehdl export <dir> [--git] [--core <core>]`: the sources as a plain tree, or as Git repositories with
  their submodules, without network.
- `openspacehdl.composer.load()`: reads a saved system of the Composer with its export and refuses it, with every
  reason, when it breaks the schema, has problems or error checks, an unknown layout, an export of another state,
  pins other than the lock manifest or an external interface the generated testbench does not support;
  `openspacehdl.jsonschema` validates the schema keywords the Composer uses.

- `openspacehdl new` and `openspacehdl update`: the project of a system with its inputs, the generated harness and
  its package, the seeds (`README.md`, `sim/run.py`, the testbench) and the manifest of the generated files;
  `openspacehdl.add_system(vu, project)` and `openspacehdl.guard_ghdl_generics()` for the generated `run.py`.
- The bench components of the generated testbench, library `osh_tb` (`openspacehdl.add_osh_tb`): UVVM VVC wrappers for
  AXI4-Lite ports and streams, the AXI4 memory responder `osh_tb_axi_mem` with a backdoor, the RMAP initiator, and
  the SpaceWire and SpaceFibre far ends built from OpenWire, OpenRMAP, OpenSPP and OpenFibre; unit benches in
  `tests/hdl/`. The generated harness instantiates them for every external interface, and `test_smoke` starts the
  links, waits for them, reads the ID register of every register bank (through its port or with RMAP over a link)
  and checks the memory of every RMAP target behind a link. `new` refuses AXI4 slaves and systems whose testbench
  it cannot make.
- The stream test `test_streams` of the generated testbench (`osh_stream_test`): packets through every send port and
  receive port 0 of OpenSPP, checked byte for byte at the far end of its link and at the port; every processing chain
  of `ocr_framer` and `ocr_core` towards OpenSPP from a byte stream, with a published test key, its chunks checked for
  their framing; the packet and error counters of the cores. A chain from `ocp_core` gets the test case
  `test_image_stream` with one full image, which runs for hours in GHDL. The far ends carry user packets
  (`osh_tb_link_pkg`, `osh_tb_stream_pkg`), and the README of the project lists the streams the tests leave idle.
- The Composer schemas in the package: `tools/lock.py` writes `system-1.json` and `system-2.json` of the website
  commit of the lock to `data/schema/` and records their SHA-256 in the manifest; `tools/wheel_check.py` checks
  them (rule L6).
- The portal and `openspacehdl serve [--port <n>] [--no-browser]`: the website with the Composer and the
  documentation site of every core and of Open Logic FT at the pinned commits, served on 127.0.0.1, port 8765 by
  default (the Composer workspace belongs to the port). `tools/portal.py` builds it with Jekyll and MkDocs at
  pinned gem and package versions, drops what the portal does not need, rewrites the links between the sites and
  checks rule L11 (no request to another origin, the links resolve, the diagrams keep their lightbox) and the licence
  map (rule L7); `data/portal.json` lists every file with its hash and licence, and the wheel check compares the wheel
  with it. The licence expression gains `CC-BY-4.0`, `OFL-1.1` and `LicenseRef-OpenSpaceHDL-Logo`.
- The optional dependency `openspacehdl[vunit]`: VUnit in a version the package is tested with
  (`vunit_hdl>=4.7.1,<5.1`; a development release of 5.0 named explicitly).
- The README section "Hardware tests of the reference systems": the install of one version and `export --git`, from
  which the procedure of each board target continues, and the install from a directory of wheels on a machine
  without network.
- The release level "Lab" (`docs/release.md`): the export and the hardware tests of the reference systems from the
  installed wheel, before the upload and again from PyPI after it.

### Changed

- The summary of the package and the first paragraph of the README describe the content of the package instead of
  an early release that lists the family; the classifier `Development Status` is `3 - Alpha`.
- A release uploads the wheel only (`docs/release.md`, section 4; open point O9 decided).
- `tools/check.py --real-build --site-commit <rev>` builds the lock at that website revision, as a release needs it
  for rule L4 (the commit of `tools/composer_ref.txt` of its reference-systems tag); without it, `origin/main`.
- Composer generator 0.9.9-beta (website 8fa23f0) is a tested generator: `new` reads its files without the warning
  of an untested generator version.
- Composer generator 0.9.10-beta (website 60dee6c) is a tested generator, on the evidence of the CI job `systems`.
- Composer generators 0.9.11-beta (website 8a857de) and 0.9.12-beta (website d736063, catalog 13caffc27875 with
  OpenCompact v0.3.0) are tested generators, on the evidence of the CI job `systems`.
- The SpaceFibre far end `osh_tb_spfi_far_end` joins its core and its adapter with the receiver reset signals of the
  `Phy` interface of OpenFibre v0.1.3, as the Composer export joins a system port, and keeps the settings of the
  standard. New rule L12: the lock refuses an OpenFibre older than v0.1.3.
- The package metadata links the source repository (`Repository`), which is public.
- The portal pins follow catalog 955cea8c7666 (Open Logic FT 4.7.0-ft.11, OpenFibre v0.1.4, OpenRMAP v0.1.1): the
  documentation of OpenRMAP builds with selectolax 1.0.0, its own pin; the portal no longer removes images of Open
  Logic FT, which strips its status badges itself.
- The portal pins follow catalog 64a6eb49ec58 (OpenCompact v0.2.0): the documentation of OpenCompact builds with
  selectolax 1.0.0, its own pin.
- The package depends on pytest (`pytest>=9.0,<10`) and pycryptodome (`pycryptodome>=3.23,<5`; it had no
  dependencies): the hardware tests of the reference systems run with pytest, those of the systems with OpenCrypto
  also need pycryptodome, so `pip install openspacehdl` brings what they need besides the software of the far end. The
  deep install of `tools/check.py` takes the wheel and its dependencies from one directory, as a machine without
  network does.

### Fixed

- `openspacehdl export --git` into a relative directory, found with 0.1.0rc2: the submodules of reference-systems are
  filled from the neighbouring clones by absolute paths (git resolved the relative path from reference-systems and
  found no clone).
- The UVVM snapshot follows the compile order of each component and carries the target-dependent files of the VVC
  framework (it had only the `src/` directories).

## 0.0.1 - 2026-10-22

### Added

- `openspacehdl --version` and `openspacehdl info [project]`: the projects of the family as the website shows them
  (website commit 1b3d619).
