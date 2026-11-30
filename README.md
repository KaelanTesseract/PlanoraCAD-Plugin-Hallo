# PlanoraCAD-Plugin-Hallo

Beispiel-Plug-in für [PlanoraCAD](https://github.com/KaelanTesseract/PlanoraCAD). Es sagt Hallo, zählt im Dokument, importiert Text und liest ein Profil aus dem Modell.

Es dient als Vorlage für eigene Plug-ins und als Test für den Plug-in-Katalog.

## Installieren

In PlanoraCAD über den Plug-in-Katalog. Alternativ die `.pcplugin`-Datei aus dem neuesten Release herunterladen und im Programm installieren.

## Selbst bauen

Das Plug-in nutzt das SDK `planora-plugin` aus dem PlanoraCAD-Repo (Schnittstelle 1.0). Gebraucht wird Rust mit dem Ziel `wasm32-wasip2`:

```
rustup target add wasm32-wasip2
cargo build --release --target wasm32-wasip2
cargo test
```

Gepackt wird mit dem Werkzeug `cargo-planora` aus dem PlanoraCAD-Repo (`cargo planora build`, `cargo planora pack`). Mehr dazu steht in `docs/plugins/entwickler.md` im PlanoraCAD-Repo.

## Lizenz

GPL-3.0-only, siehe `LICENSE`.
