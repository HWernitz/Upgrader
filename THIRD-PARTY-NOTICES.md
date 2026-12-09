# Software von Dritten

server-upgrader steht unter der Apache License, Version 2.0 (siehe `LICENSE` und `NOTICE`). Es verwendet und liefert mit:

## htmx

`static/htmx.min.js` ist htmx (https://htmx.org, Version 2.0.11) von Big Sky Software. Die Datei wird unverändert mitgeliefert und in das Programm eingebettet. htmx steht unter der Zero-Clause-BSD-Lizenz (0BSD), die keine Hinweispflichten hat. Der Lizenztext aus dem htmx-Projekt (https://github.com/bigskysoftware/htmx/blob/master/LICENSE):

```
Zero-Clause BSD
=============

Permission to use, copy, modify, and/or distribute this software for
any purpose with or without fee is hereby granted.

THE SOFTWARE IS PROVIDED “AS IS” AND THE AUTHOR DISCLAIMS ALL
WARRANTIES WITH REGARD TO THIS SOFTWARE INCLUDING ALL IMPLIED WARRANTIES
OF MERCHANTABILITY AND FITNESS. IN NO EVENT SHALL THE AUTHOR BE LIABLE
FOR ANY SPECIAL, DIRECT, INDIRECT, OR CONSEQUENTIAL DAMAGES OR ANY
DAMAGES WHATSOEVER RESULTING FROM LOSS OF USE, DATA OR PROFITS, WHETHER IN
AN ACTION OF CONTRACT, NEGLIGENCE OR OTHER TORTIOUS ACTION, ARISING OUT
OF OR IN CONNECTION WITH THE USE OR PERFORMANCE OF THIS SOFTWARE.
```

## Rust-Bibliotheken

Die Abhängigkeiten aus `Cargo.toml` und `Cargo.lock` (axum, tokio, sqlx, askama, clap und weitere, alle Pakete der Lock-Datei) stehen unter eigenen freien Lizenzen und sind mit der Apache-2.0 vereinbar. Geprüft mit `cargo license` am 14.11.2026: Apache-2.0, MIT, BSD-3-Clause, Zlib, BSL-1.0, Unlicense und Unicode-3.0, jeweils allein oder als Auswahl („OR“). Copyleft-Lizenzen oder Einschränkungen bei kommerzieller Nutzung kommen darunter nicht vor. Wer das Programm als fertiges Programm (Binary oder Docker-Image) weitergibt, sollte die Lizenztexte und Urhebervermerke dieser Pakete beilegen. Die Release-Archive tun das mit der Datei `THIRD-PARTY-LICENSES.html`, erzeugt mit `cargo about` (siehe `about.toml`). Die aktuelle Liste erzeugt:

```
cargo install cargo-license
cargo license
```

## Docker-Image

Das Image enthält zusätzlich Debian-Pakete (unter anderem OpenSSH, curl) mit deren eigenen Lizenzen, siehe `/usr/share/doc/<Paket>/copyright` im Image. Die Lizenzen des Programms und seiner Rust-Bibliotheken liegen im Image unter `/usr/share/doc/server-upgrader/`: `LICENSE`, diese Datei und `THIRD-PARTY-LICENSES.html` mit den Texten aller Bibliotheken (erzeugt mit `cargo about`, wie bei den Release-Archiven).
