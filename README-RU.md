[EN](https://github.com/TolyaGosuslugi/website-tiny/blob/main/README.md)
# Мини версия моего сайта

## Зачем?

Цель проекта - уместить личную сайт-визитку в nfc карточку, которая имеет объём в 716 байт.

## Как протестировать на своей карте? (способ для android)

1. Установите [NFCWebView](https://github.com/tytydraco/NFCWebView)
2. В [NFC Tools](https://play.google.com/store/apps/details?id=com.wakdev.wdnfc) перейдите в "Запись" -> "Добавить запись" -> "Данные"
3. В "Тип содержимого:" заполняете следующее: ``text`` / ``html`` и в "Данные:" вставьте содержимое _index.html_
4. "ОК" и "Писать / **** Байт"
5. (необязательно) Также можно сжать код с помощью ZLIB, записав _index.html_ с помощью [NFCWriter](https://github.com/tytydraco/NFCWriter) и включенной галочкой "ZLIB Compression"

**Текущий размер (без ZLIB сжатия): 495 байт (по информации из NFC Tools)**

**Текущий размер (с ZLIB сжатием): 285 байт (по информации из NFC Tools)**