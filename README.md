# ni-daqmx-arch

> **Unofficial and AI-assisted.** Not affiliated with National Instruments.
> Most of this repository was written with an AI coding assistant; see
> [AI disclosure](#ai-disclosure). It installs proprietary kernel modules as
> root, so read the scripts before running them.

Run National Instruments NI-DAQmx on Arch Linux and Arch-based distributions
(Omarchy, EndeavourOS, Manjaro, ...), on whatever kernel you run. NI ships
NI-DAQmx only for RHEL, openSUSE and Ubuntu LTS. This repository offers two
ways around that, both driven by one command, `ni-daq`:

- **Native** (the default, most of this README): NI's driver installed
  directly on Arch. Your Python uses the standard `nidaqmx` package.
- **VM** (the fallback, [`vm/`](vm/README.md)): NI's driver in a headless
  Ubuntu VM that owns the USB chassis. Your Python reaches it over NI's gRPC
  device server, with no NI software on the host.

`ni-daq mode native` / `ni-daq mode vm` hands the chassis to one or the other.

## How the native install works

NI tests its kernel modules only against its supported distributions' kernels.
This repackages NI's official, signed Ubuntu 24.04 packages as pacman packages,
and has DKMS (the system that recompiles out-of-tree kernel modules) build NI's
modules for every kernel you have installed, again after every kernel update.

```
NI's apt repository (Ubuntu 24.04)           your Arch machine
----------------------------------           -----------------
142 signed .deb packages  ── download, ───►  ni-daqmx        (NI's files, pacman-owned)
pinned by SHA-256            repackage       ni-daqmx-arch   (ni-daq command + hook)
                                                  │
                                             DKMS: 48 kernel modules, built per kernel
                                                  │
                                             nidaqmx (Python), C API, NI hardware
```

Verified on Omarchy with NI-DAQmx 26.5.0 (2026 Q3) on kernels 7.2.8 and 7.2.11:
all 48 modules build, and a USB cDAQ-9174 with an NI 9234 acquires through the
Python `nidaqmx` package, both finite and continuous at 25.6 kHz.

## Why this works

Almost all of NI's kernel code is closed: each module is a precompiled object
plus a little glue. Those objects never call the kernel directly. They go
through `nikal`, NI's kernel abstraction layer, which NI ships as plain C
source. So when a new kernel changes something, most breakage lands in
`nikal.c`. The rest lands in the small open glue files that sit next to a
module's object, such as `nicntdrk-interface.c`. The fix is a small patch to
the open file. Kernel 7.x has needed two. One: it no longer exports `strncpy`.
Two: kernel 7.3 removed `struct acpi_driver` and `acpi_bus_register_driver()`,
which broke both `nikal.c` and `nicntdrk-interface.c`.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/ladisk/ni-daqmx-arch/main/install.sh | bash
```

It asks for your sudo password once, then runs unattended for about ten
minutes:

1. installs `base-devel`, `git`, `dkms` and the headers for every installed kernel;
2. clones this repository to `~/.local/share/ni-daqmx-arch`;
3. takes a snapper snapshot if snapper is installed, as a rollback point;
4. downloads NI's packages (~280 MB, cached in `~/.cache/ni-daqmx-arch`),
   checks them against the pinned SHA-256 sums, builds both packages and
   installs them;
5. starts NI's services and runs `ni-daq doctor`.

Requires an x86_64 Arch-based system. By installing you accept NI's license
terms for NI-DAQmx (<https://www.ni.com/linux/>).

## Use

```bash
ni-daq doctor     # is everything working? (also what a bare `ni-daq` runs)
ni-daq test       # list NI devices through Python's nidaqmx
```

| Command | What it does |
|---|---|
| `doctor` | Checks each layer: kernel headers, module builds, loaded modules, `/dev/nipalk`, NI services, USB devices. Writes a full report to `~/ni-daqmx-report.txt`. |
| `test` | Lists the driver version and every NI device with its channels, using `nidaqmx` through `uv`. |
| `update` | Pulls this repository, rebuilds only the packages whose version changed, installs them in one transaction, restarts NI's services and runs `doctor`. Asks for sudo once. |
| `start` | Loads the kernel modules and starts NI's services without a reboot. Same as `on`. |
| `on` / `off` | Switches NI-DAQmx fully on or off without a reboot. `off` stops NI's services, unloads the kernel modules and masks `nipal`, so it stays off after a reboot; `on` undoes that. Useful on laptops: with the modules loaded, sleep can't reach low-power S0ix and drains the battery. Needs a terminal, for sudo. |
| `ni-daq-sleep.service` | Optional. Enable it with `sudo systemctl enable ni-daq-sleep.service` to run `ni-daq off` before every sleep. NI stays off after waking; run `ni-daq on` to use it again. |
| `build-modules` | Builds any NI modules still missing, for every installed kernel. |
| `rebuild` | Force-rebuilds all NI modules for the running kernel. |
| `mode native` / `mode vm` | Switches NI USB hardware between this machine and the [ni-daq VM](#alternative-ni-daqmx-in-a-vm), if you also use that. Needs a terminal, for sudo. |
| `vm <command>` | Drives the VM: `up`, `down`, `status`, `attach`, `release`, `reset`, `ssh`, `log`. `up`, `down` and `attach` also work without the `vm`. See [`vm/README.md`](vm/README.md). |
| `uninstall` | Removes both packages and the state they created. |

Python code uses the standard `nidaqmx` package; nothing here changes its API.

## Kernel updates

Nothing to do. When pacman installs a new kernel, DKMS rebuilds the NI modules
for it, and a hook then checks the result. If a module fails to build, the
update prints a warning naming the kernel, and your other kernels keep working.
Run `ni-daq doctor` after rebooting; the report contains the compiler
error.

## When something breaks

Run `ni-daq doctor` and look at `~/ni-daqmx-report.txt`. It collects
the versions, DKMS state, failed build logs, service status and NI-related
kernel messages, which is everything needed to diagnose a problem. Attach it
to an issue.

A build failure after a kernel update almost always means `nikal.c`, or a
small open glue file such as `nicntdrk-interface.c`, needs a patch for a
changed kernel interface. Patches live in `ni-daqmx/`. DKMS builds
them for every installed kernel, so a patch must not break older kernels: guard
interface changes with `#if LINUX_VERSION_CODE >= KERNEL_VERSION(...)`, as
`nikal.c` itself does.

## Alternative: NI-DAQmx in a VM

[`vm/`](vm/README.md) runs NI-DAQmx in a headless Ubuntu 24.04 VM that owns the
USB chassis, and your Python on the host talks to it over NI's gRPC device
server. No NI software is installed on the host. Use it as a fallback when a
new kernel breaks `nikal` before a patch exists, or to reach the hardware from
another machine.

```bash
curl -fsSL https://raw.githubusercontent.com/ladisk/ni-daqmx-arch/main/install.sh | bash -s vm
```

This asks for your sudo password once and runs for 20-30 minutes, mostly
downloads. It installs libvirt and QEMU, downloads the Ubuntu image, creates
the VM, installs NI-DAQmx and NI's gRPC server inside it, and sets up the USB
passthrough. Then log out and back in once, and run `ni-daq vm up`. Details
are in [`vm/README.md`](vm/README.md).

Both can be installed side by side; `ni-daq mode native` / `mode vm` decides
which one gets the chassis. If the native install is present, the VM install
switches to `mode vm` first.

## Repository layout

| Path | What it is |
|---|---|
| `install.sh` | The one-line installer. |
| `ni-daqmx/` | The driver package: PKGBUILD, the `nikal` and `nicntdrk` patches, and the steps NI's Debian install scripts perform, redone for pacman (`ni-daqmx.install`, sysusers, tmpfiles). |
| `ni-daqmx-arch/` | The `ni-daq` helper command and the pacman hook. A separate package, so changing it never rebuilds the kernel modules. |
| `tools/update-sources` | Pins an NI release into `ni-daqmx/PKGBUILD`. |
| `keys/` | NI's public package-signing key. |
| `vm/` | The VM alternative: its own `setup.sh`, host and guest scripts, and the `ni-daq` command. |

### Moving to a newer NI release

```bash
tools/update-sources 2027/Q1
```

This downloads NI's signed package index for that release, verifies it with
NI's key, works out every package `ni-daqmx` needs, and rewrites the pinned
list and checksums in `ni-daqmx/PKGBUILD`. Bump `pkgrel`, commit, and run
`ni-daq update`.

## How it differs from NI's Ubuntu install

- **Same files.** The packages are NI's, unpacked unchanged, except for these
  differences:
- **`nikal` and `nicntdrk` are patched** so they build on current kernels.
- **Module build order is fixed.** Arch's DKMS hook checks only the first
  entry of a module's `BUILD_DEPENDS` list, so NI's modules would be built
  before their dependencies. The PKGBUILD reorders those lists into a single
  build sequence.
- **NI's Debian install scripts are replaced** by `ni-daqmx.install`, which
  performs the steps that matter: object-broker registrations, the CA bundle
  link, and enabling NI's services. NI's originals are kept in
  `/usr/share/ni-daqmx-arch/debian/` for reference.
- **NI's `sudoers.d` entry is left out.** It gives NI Linux RT's `webserv`
  user passwordless root for a firmware updater.

Not affiliated with or endorsed by National Instruments. NI-DAQmx is NI's
software under NI's license; this repository contains none of it.

## AI disclosure

Most of the code and documentation in this repository was written with an AI
coding assistant, under the author's direction. The author ran and
checked each step on their own machine, but has not reviewed every line. The
installer loads proprietary kernel modules as root, so read the scripts before
you run them, and use it at your own risk.

## License

MIT for the files in this repository; see [LICENSE](LICENSE) for the parts it
does not cover.
