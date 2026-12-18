# Project rules for Claude

## What this is

TelegramBotEsp8266 is an Arduino library that lets an ESP8266 talk to the Telegram Bot API. It is
based on the CasaJasmina TelegramBot library but fixed to work, and it targets the ESP8266, not plain
Arduinos. There is no desktop build, it is compiled by the Arduino toolchain. `Readme.md` is the user
documentation.

- `TelegramBotEsp8266/TelegramBot.h` and `TelegramBot.cpp`: the library, a `TelegramBot` class with
  `begin`, `sendMessage` and `sendSticker` over `WiFiClientSecure`.
- `TelegramBotEsp8266/TelegramBotEsp8266.ino`: the example sketch. Wifi credentials, bot token, chat
  id and sticker ids sit at the top as placeholders.

## Building and running

Open the `.ino` in the Arduino IDE with the ESP8266 board package and `ArduinoJson` installed, then
flash it to an ESP8266. It cannot be built on a desktop.

**Never commit real Wifi credentials or a bot token.** The placeholders stay in the sketch.

## Known quirks

- **This is ESP8266 only.** The `JSON_BUFFER_SIZE` and the `ESP8266WiFi` includes assume that board,
  it will not compile for a plain Arduino. That is intentional, see the readme.
- **The files use CRLF line endings.** Keep them, do not reformat the whole file to LF in an
  unrelated change.

## Releasing

1. Make the change.
2. Add an entry at the top of `Changelog.md` in the existing format:
   `* **Version 1.0.1.0 (2026-12-18)** : Short description.`
3. Commit that.
4. Tag the commit with the plain version number, no `v` prefix (`1.0.1`, `1.0.0`, ...). The existing
   tags are lightweight tags, create new ones the same way.
5. Push the commits and the tag.

## Git

- **Never amend a commit.** No `git commit --amend`, not for a typo in the message, not to add a
  forgotten file, not even when the commit is still local. Write a follow-up commit instead. The
  release tags sit on exact commits, so rewriting history moves the ground under a tag. Keep the
  history append-only.

## Writing style

- Commit messages are written **in English only**: short, precise subject line, explanatory body
  when needed.
- Code comments and comments in project or configuration files are **English**, regardless of the
  language used in the conversation.
- **No em dashes or en dashes**, neither in prose, commit messages, code comments nor documentation.
  Use a regular hyphen, comma, colon, parentheses or a separate sentence.
- German texts (documentation, chat replies) always use real umlauts and ß, never ASCII
  transliterations such as `ae`, `oe`, `ue` or `ss`. Identifiers, file names and configuration keys
  stay unchanged where umlauts are technically undesirable.
