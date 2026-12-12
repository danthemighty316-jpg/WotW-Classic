# Third-party notices

The distribution combines a 64-bit compiled importer/launcher and a 32-bit Unity game. These notices accompany the compiled distribution. Original retail files and proprietary original playback SDKs are excluded.

| Included component | Included notice | Coverage |
| --- | --- | --- |
| CPython 3.10.6 and bundled component notices | [Python licence](licenses/Python/LICENSE.txt) | Includes PSF/historical Python terms, OpenSSL/SSLeay, libffi, Tcl/Tk and bzip2 notices. Exact full installed licence is preserved. |
| Tcl/Tk 8.6.12 | Python licence above and [Tk notice](licenses/TclTk/tk8.6/license.terms) | Original notices are preserved verbatim. |
| PyInstaller 6.16.0 | [COPYING](licenses/pyinstaller/COPYING.txt) | Includes the bootloader exception; no build environment is distributed. |
| backports.tarfile 1.2.0 | [MIT licence](licenses/backports.tarfile/LICENSE) | The compiled archive includes this dependency. |
| Capstone 5.0.9 library | [BSD notice](licenses/capstone/LICENSE.TXT) | Native library is present in the current package. |
| libmpdec 2.5.1 | [BSD notice](licenses/libmpdec/NOTICE.txt) | Exact licence comment from the CPython 3.10.6 bundled source header. |
| zlib 1.2.12 | [Upstream notice](licenses/zlib/README) | Built into the bundled CPython interpreter. |
| liblzma from XZ 5.2.5 | [Upstream copying notice](licenses/liblzma/COPYING) | CPython `_lzma` build dependency; the XZ command-line tools are not distributed. |
| Mono 6.13.0, Unity 2022.3.10f1 release tag | [Mono licence](licenses/Mono/LICENSE), [Microsoft patent promise](<licenses/Mono/Microsoft Patent Promise.TXT>) | Exact upstream release-tag notices; includes descriptions of unshipped build/doc components. |
| Boehm-Demers-Weiser GC, pinned Mono submodule | [Copyright and warranty](licenses/bdwgc/NOTICE.txt) | Notices from Mono release-tag submodule commit `79e6290e822e567e980fd2025f685ed81fcb1084`. |
| Unity 2022.3.10f1 installed combined notice | [Exact installed notice](licenses/Unity/2022.3.10f1-installed-editor-legal.txt) | Full vendor notice from the exact installed version. Older Unity notices combine Runtime and Editor components; this is not an exclusive Player inventory. |
| Microsoft runtime DLLs | [Attribution and deployment references](licenses/Microsoft/NOTICE.txt) | Unmodified CPython-supplied VCRUNTIME140 and exact CPython Windows CRT redistribution conditions. UCRT/API-set copies are omitted; Windows 10/11 supplies them. |
| libx86emu | [Permission notice](licenses/libx86emu/LICENSE) | Upstream commit `ce81129c57fdfbf690bebc210a8db97d926cc5e7`; Windows adaptation confines packed-resource recovery to scratch memory and disables host port I/O. |

This software is based in part on the work of the Independent JPEG Group.

The original OpenSSL notice and its acknowledgement are included in the Python licence linked above. This product includes software developed by the OpenSSL Project for use in the OpenSSL Toolkit.

Unicorn is excluded from the current candidate. The compiled archive audit also found no setuptools, packaging, altgraph or pywin32-ctypes module; build-time dependencies are not automatically runtime dependencies.

The exact installed combined Unity notice is retained in full, together with the separate Mono and collector notices pinned above. Unity's [published statement about the older combined format](https://discussions.unity.com/t/feature-request-foss-licenses-used-by-runtime-packages-and-assets/830998) explains that it did not separate Runtime from Editor components. The absence of a Player-only download on the [exact release page](https://unity.com/releases/editor/whats-new/2022.3.10f1) is not a reason to substitute notices from a later release. Modern [TPN documentation](https://support.unity.com/hc/en-us/articles/17460811610772-What-is-a-Third-Party-Notice-TPN-file) describes the separate format.

The unmodified Microsoft VCRUNTIME140 comes from the official CPython Windows installation. [CPython 3.10.6 Windows Additional Conditions](licenses/Microsoft/CPython-3.10.6-crtlicense.txt) are included verbatim and apply to that Microsoft component. Preserve these notices and restrictions when redistributing the package. Windows 10/11 provides the Universal CRT; no incidental JDK-sourced UCRT or API-set DLL copies are distributed.

Original game content remains subject to its respective rights holders and must be supplied by the owner. The implementation and private research are not licensed for distribution by these third-party notices.
