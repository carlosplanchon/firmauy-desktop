# FirmaUY Desktop

<p align="center">
  <img src="https://raw.githubusercontent.com/carlosplanchon/firmauy-desktop/v0.1.4/src/firmauy_desktop/assets/logo.png" width="360"
       alt="FirmaUY Desktop. An independent open-source project, not affiliated with AGESIC.">
</p>

**Your cédula is a signing key. This is the window for it.**

A desktop app to sign documents with the Uruguayan eID (cédula) and to verify signed ones, with
every check explained in plain Spanish. The signing and the verifying are
[firmauy](https://pypi.org/project/firmauy/)'s, which brings the same card to the terminal.

[![CI](https://github.com/carlosplanchon/firmauy-desktop/actions/workflows/ci.yml/badge.svg)](https://github.com/carlosplanchon/firmauy-desktop/actions/workflows/ci.yml)
[![Python versions](https://img.shields.io/badge/python-3.11%20%7C%203.12%20%7C%203.13%20%7C%203.14-blue.svg)](https://github.com/carlosplanchon/firmauy-desktop)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](https://opensource.org/licenses/Apache-2.0)
[![DeepWiki](https://img.shields.io/badge/Ask-DeepWiki-0394de.svg?labelColor=1e1b1b)](https://deepwiki.com/carlosplanchon/firmauy-desktop)

> **Status: alpha.** The screens work on Linux and Windows. Signing defaults to the direct
> PC/SC backend, and a PKCS#11 module can be configured instead.

> **Not an official application of the Uruguayan State, and not affiliated with AGESIC.** It is
> an independent tool built on the published interfaces of the cédula.

> **Always cross-check what you sign.** Before sending or relying on a signed document, upload
> it to [firma.gub.uy](https://firma.gub.uy/), the State validator, and keep its answer.

## What it looks like

|  |  |
| --- | --- |
| ![Verificar](https://raw.githubusercontent.com/carlosplanchon/firmauy-desktop/v0.1.4/docs/screenshots/verificar.png) | ![Diagnóstico](https://raw.githubusercontent.com/carlosplanchon/firmauy-desktop/v0.1.4/docs/screenshots/diagnostico.png) |
| ![Mi cédula](https://raw.githubusercontent.com/carlosplanchon/firmauy-desktop/v0.1.4/docs/screenshots/mi-cedula.png) | ![Firmar](https://raw.githubusercontent.com/carlosplanchon/firmauy-desktop/v0.1.4/docs/screenshots/firmar.png) |

Every value in those images is synthetic, and the cardholder photo is a flat rectangle: no real
name, number or face.

## Get it from the Releases page

The way to get the app is the
[Releases page](https://github.com/carlosplanchon/firmauy-desktop/releases), not this package. It
has builds for Linux x86_64 and for Windows 10 or 11 (64-bit) that carry their own Python and
exactly the dependencies they were tested with, each with an attestation of the commit and
workflow that built it.

## Installing it from here

For people who already use Python. It is the same program, with different dependencies around
it: a wheel carries the version ranges in `pyproject.toml` and not the lockfile, so an install
gets the newest versions those ranges allow on the day, rather than the set the builds on the
Releases page were tested with.

```bash
uv tool install firmauy-desktop
firmauy-desktop
```

- **Python 3.11 or newer.**
- **On Linux, a compiler.** pyscard, which firmauy uses to reach the card, publishes wheels for
  macOS and Windows only, so on Linux it is compiled during the install. That takes a C
  compiler, swig and the PC/SC headers (`build-essential swig libpcsclite-dev` on Debian and
  Ubuntu). To use the card, `pcscd` has to be running.
- **No menu entry.** From here the app is a command. The archive on the Releases page comes with
  the `install.sh` that adds one.
- **macOS and Linux on ARM are not tested.** Nothing builds or runs it there.

Each file here carries an attestation too: PyPI shows the repository and the workflow that
uploaded it.

Everything else (what each screen does, privacy, how it works, how to check a download) is in the
[README on GitHub](https://github.com/carlosplanchon/firmauy-desktop#readme).
