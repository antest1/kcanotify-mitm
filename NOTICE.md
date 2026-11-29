# Notice

## License

kcanotify mitm addon is licensed under the GNU General Public License v3, see [COPYING](COPYING).

It is a modified version of [PCAPdroid-mitm](https://github.com/emanuele-f/PCAPdroid-mitm), Copyright 2020-25 Emanuele Faranda, also licensed under the GNU GPL v3.

## Modifications

Modified for [kcanotify](https://github.com/antest1/kcanotify) by antest1 from January 2025. See the git history for the details.

- January 2025 (1.0, 1.1)
  - app id, name, icon and CA certificate name
  - message type names used by kcanotify
  - only the reply bodies kcanotify reads (text) are sent
- November 2026 (1.2)
  - based on PCAPdroid-mitm 2.6 (mitmproxy 12, Python 3.13, Chaquopy 17) for the 64-bit builds
  - the 32-bit builds (armeabi-v7a, x86) stay on mitmproxy 11.0.0 and Python 3.10, since Chaquopy supports 32-bit only up to Python 3.11
  - messages are sent in the format of 1.1 unless kcanotify asks for the format of PCAPdroid-mitm 2.6
  - each request is sent together with its reply

## Third-party components

The APK bundles the following, each under its own license:

- [mitmproxy](https://github.com/mitmproxy/mitmproxy) and [mitmproxy_rs](https://github.com/mitmproxy/mitmproxy_rs): MIT (mitmproxy 12.3.1 in the 64-bit builds, 11.0.0 in the 32-bit builds)
- [Chaquopy](https://github.com/chaquo/chaquopy): MIT
- Python 3.13 (64-bit) and 3.10 (32-bit): PSF License, with OpenSSL 3 (Apache 2.0), SQLite (public domain) and other libraries of the Chaquopy Python runtime
- The python packages installed with mitmproxy, mostly under MIT, BSD, Apache 2.0 or PSF licenses. The license of each package is included in the APK with the package (`.dist-info`). Packages under other licenses:
  - [urwid](https://github.com/urwid/urwid): LGPL 2.1
  - [ldap3](https://github.com/cannatag/ldap3): LGPL 3
  - [certifi](https://github.com/certifi/python-certifi): MPL 2.0
  - [publicsuffix2](https://github.com/nexB/python-publicsuffix2): MIT and MPL 2.0

These packages are used unmodified. The native python packages are pre-built by the chaquopy [pip repository](https://chaquo.com/pypi-13.1/) and the [chaquopy-wheels](https://github.com/emanuele-f/chaquopy-wheels) submodule. For the 32-bit builds, pure python wheels of [pyperclip](https://github.com/asweigart/pyperclip) 1.9.0 (BSD) and [tornado](https://github.com/tornadoweb/tornado) 6.4.1 (Apache 2.0) are built from their PyPI sources and kept in `app/wheels`.
