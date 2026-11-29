# Local wheels for the 32-bit builds

mitmproxy 11.0.0 (used by the armeabi-v7a and x86 builds) requires exact versions of these packages,
which are only on PyPI as sdists. Chaquopy 17 installs wheels only, so pure python wheels of them
are kept here (unmodified upstream code, see NOTICE.md).

- `pyperclip-1.9.0-py3-none-any.whl`: `pip wheel pyperclip==1.9.0 --no-deps` (BSD)
- `tornado-6.4.1-py3-none-any.whl`: `TORNADO_EXTENSION=0 pip wheel tornado==6.4.1 --no-deps --no-binary :all:`, without the optional C speedups (Apache 2.0)
