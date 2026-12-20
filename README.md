### Remote access for embedded devices, in 9.4 KB of RAM

Pinscope gives each device its own HTTPS address for the web page it already serves,
plus live logs, metrics, decoded crash reports and OTA updates with rollback.
Everything runs over one outbound connection: no port forwarding, no VPN, no static IP.

| Platform | Library | RAM |
|---|---|---|
| ESP32 (ESP-IDF, Arduino, PlatformIO) | [pinscope-esp](https://github.com/pinscope-dev/pinscope-esp) | 9.4 KB |
| Zephyr (nRF, STM32, W55RP20 and more) | [pinscope-zephyr](https://github.com/pinscope-dev/pinscope-zephyr) | 8.6 KB |
| Raspberry Pi Pico 2 W | [pinscope-pico](https://github.com/pinscope-dev/pinscope-pico) | ~9 KB |
| ESP8266 | [pinscope-esp8266](https://github.com/pinscope-dev/pinscope-esp8266) | ~7 KB |
| Linux | [pinscope.dev/linux](https://pinscope.dev/linux) | one binary |

An optional post-quantum handshake (X25519 + ML-KEM-768) is available on the ESP32 series, Zephyr and the Pico 2 W.

**See it on real boards, without an account:** [pinscope.dev/demo](https://pinscope.dev/demo)
**Start free:** [pinscope.dev](https://pinscope.dev) · Docs: [pinscope.dev/docs](https://pinscope.dev/docs) · Contact: hello@pinscope.dev
