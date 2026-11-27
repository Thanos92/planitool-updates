# planitool-updates

Ablage für die automatischen Updates von **PlaniTool** (nur Vollversion mit gültiger Lizenz).

- Jede neue Version liegt als Release `v<Version>` mit genau zwei Dateien: `version.json` (signiert) und das Setup.
- PlaniTool fragt nur `releases/latest/download/version.json` ab – ohne Lizenz-, Rechner- oder Projektdaten – und
  installiert nur ein Setup, dessen Prüfsumme in der signierten `version.json` steht. Ein Update wird nie erzwungen.
- Hier liegen keine Kundendaten, keine Lizenzen und keine Schlüssel.
