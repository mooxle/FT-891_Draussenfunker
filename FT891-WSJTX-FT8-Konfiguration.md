# Yaesu FT-891 mit WSJT-X für FT8 – Konfigurationsguide

> **Quellen & Referenzen:**
> Dieser Artikel basiert auf dem exzellenten englischsprachigen Guide von [TheModernHam.com – FT-891: The Ultimate Digital Settings Menu Guide](https://themodernham.com/ft-891-the-ultimate-digital-settings-menu-guide-for-digital-modes/) sowie dem [Digirig DR-891 Setup Manual](https://digirig.net/digirig-dr-891-setup-manual/).  
> Ergänzt durch eigene Erfahrungen aus der Draussenfunker-Community (getestet mit Digirig DR-891, MacOS, WSJT-X).

---

## Voraussetzungen

- Yaesu FT-891
- [Digirig DR-891](https://digirig.net/digirig-dr-891-setup-manual/) (oder vergleichbares USB-Audio/CAT-Interface)
- WSJT-X
- Das FT-891 wird per **CAT** gesteuert; Audio läuft über das **USB-Audiointerface** (6-Pin-DIN-Buchse an der Rückseite des Geräts)

---

## FT-891 Menü-Einstellungen

Die folgenden Einstellungen werden über das Menü des FT-891 vorgenommen (**`F`-Taste lang drücken**).

| Menü | Name | Empfohlen | Werkseinstellung | Hinweis |
|------|------|-----------|-----------------|---------|
| 05-06 | CAT RATE | `9600` | `4800` | Muss mit WSJT-X übereinstimmen. Höhere Werte (z.B. 38400) funktionieren ebenfalls. |
| 05-07 | CAT TOT | `1000 ms` | `10 ms` | 10 ms ist für reale Systeme zu knapp – 1000 ms gibt der Software ausreichend Spielraum. |
| 05-08 | CAT RTS | `DISABLE` | `ENABLE` | RTS wird nicht benötigt, da PTT über CAT (Rig Control) läuft. |
| 07-12 | PC KEYING | `OFF` | `OFF` | Bleibt aus – PTT-Steuerung erfolgt über CAT, nicht über DTR/RTS. |
| 08-01 | DATA MODE | `OTHERS` | `PSK` | FT8 gehört zu keiner vordefinierten Kategorie; `PSK` könnte den internen Modem aktivieren. |
| 08-03 | OTHERS DISP | `1500 Hz` | `0 Hz` | ⚠️ Entscheidend! Zentriert das FT8-Nutzfenster. Bei `0 Hz` werden Signale >1500 Hz abgeschnitten. |
| 08-04 | OTHERS SHIFT | `1500 Hz` | `0 Hz` | ⚠️ Wie 08-03 – beide Werte müssen auf `1500 Hz` stehen. |
| 08-05 | DATA LCUT FREQ | `OFF` | `300 Hz` | Unterer Frequenzfilter deaktivieren – soll das Signal nicht beschneiden. |
| 08-07 | DATA HCUT FREQ | `OFF` | `3000 Hz` | Oberen Filter ebenfalls deaktivieren (Encoder im Uhrzeigersinn bis `OFF`). |
| 08-09 | DATA IN SELECT | `REAR` | `REAR` | Bleibt auf `REAR` – Audio kommt über den 6-Pin-DIN-Stecker (Digirig DR-891). |
| 08-10 | DATA PTT SELECT | `DAKY` | `DAKY` | Bleibt auf `DAKY` – für CAT-PTT irrelevant, muss aber gesetzt sein. |
| 08-11 | DATA OUT LEVEL | `50` | `50` | Guter Ausgangswert; Feinabstimmung in WSJT-X. |
| 08-12 | DAT BFO | `USB` | `LSB` | FT8 und moderne Digitalmoden laufen im Oberband – Bandplan schreibt USB vor. |
| 16-03 | HF PWR | nach Bedarf | `100 W` | Datenmodus-Sendeleistung. 25–50 W reichen für FT8 vollkommen aus. |
| 16-04 | DATA GAIN | `50` | `50` | Eingangspegel vom Interface; Feinabstimmung in WSJT-X. |

---

## WDH (Bandbreite) – Manuell auf 3000 Hz

Damit das gesamte FT8-Spektrum sichtbar ist, muss die **Empfangsbandbreite (WDH)** auf **3000 Hz** gestellt werden.

**Vorgehen:**
1. Taste **`F`** kurz drücken → Funktionsmenü öffnet sich
2. Mit dem **Drehregler** den Eintrag **`WDH`** auswählen und bestätigen
3. Bandbreite mit dem **Drehregler** auf **`3000 Hz`** einstellen

Diese Einstellung **geht beim Wechsel des Modus verloren** – bekanntes FT-891-Verhalten.

> 💡 **Tipp – Schnellzugriff speichern:** Während die WDH-Einstellung aktiv ist, eine der **Schnellwahltasten `A`, `B` oder `C` lange drücken** → das WDH Menu wird dort hinterlegt. Beim nächsten Mal reicht ein kurzer Druck auf die gespeicherte Taste und schon ist man direkt bei der WDH Einstellung

---

## WSJT-X Einstellungen

Die folgenden Einstellungen gelten für **WSJT-X mit Yaesu FT-891 und Digirig DR-891 unter macOS**. Je nach USB-Interface und Betriebssystem können Gerätename und Portbezeichnung abweichen.

**Einstellungen → Radio:**

| Parameter | Wert |
|---|---|
| Rig | `Yaesu FT-891` |
| Serial Port | `/dev/tty.usbserial-...` *(je nach System)* |
| Baud Rate | `9600` |
| Data Bits | `Default` |
| Stop Bits | `Default` |
| Handshake | `Default` |
| PTT Method | `CAT` |
| Mode | `Data/Pkt` |
| Split Operation | `Fake It` |

![WSJT-X Radio Settings – FT-891 / Digirig DR-891 / macOS](screenshot_wsjtx_settings.png)

---

## Kontrolle: Wasserfall-Anzeige

Die Einstellungen sind korrekt, wenn im WSJT-X-Wasserfall **Signale über den gesamten Bereich von ~500 Hz bis ~2500 Hz sichtbar** sind. Insbesondere sollten auch Signale jenseits von 1500 Hz dekodiert werden.

![WSJT-X Wasserfall – 20m und 10m, Signale bis 3000 Hz sichtbar](screenshot_waterfall.png)


---

## Zusammenfassung der wichtigsten Einstellungen

| Menü | Einstellung | Wert |
|---|---|---|
| 05-06 | CAT RATE | `9600` |
| 05-07 | CAT TOT | `1000` |
| 05-08 | CAT RTS | `DISABLE` |
| 08-01 | DATA MODE | `OTHERS` |
| 08-03 | OTHERS DISP | `1500 Hz` |
| 08-04 | OTHERS SHIFT | `1500 Hz` |
| 08-05 | DATA LCUT FREQ | `OFF` |
| 08-07 | DATA HCUT FREQ | `OFF` |
| 08-09 | DATA IN SELECT | `REAR` |
| 08-10 | DATA PTT SELECT | `DAKY` |
| 08-12 | DAT BFO | `USB` |
| WDH | Bandbreite | `3000 Hz` *(manuell)* |

---
