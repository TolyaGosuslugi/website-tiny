[RU](https://github.com/TolyaGosuslugi/website-tiny/blob/main/README-RU.md)
# Tiny version of my website

## Why?

I always wanted to put my website on a nfc card that have 716 bytes of storage. So I decided to take my main website and "a little bit" compress it.

## How to test (android)

1. Install [NFCWebView](https://github.com/tytydraco/NFCWebView)
2. In [NFC Tools](https://play.google.com/store/apps/details?id=com.wakdev.wdnfc) go to "Write" -> "Add a record" -> "Data"
3. "Content-type:" fill with: ``text`` / ``html`` and in "Data:" paste source code of _index.html_
4. "OK" and "Write / **** Bytes"
5. (optional) You can also compress the code with ZLIB by flashing file using [NFCWriter](https://github.com/tytydraco/NFCWriter) with "ZLIB Compression" on

**Current size (w/o ZLIB): 495 bytes (information from NFC Tools)**

**Current size (w/ ZLIB): 285 bytes (information from NFC Tools)**