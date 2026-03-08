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

Die folgenden Einstellungen werden über das Menü des FT-891 vorgenommen (Lange 'F'-Taste).

---

### 05-06 CAT RATE – Schnittstellengeschwindigkeit

| | Wert |
|---|---|
| **Empfohlen** | `9600` |
| **Werkseinstellung** | `4800` |

Die CAT-Rate legt fest, mit welcher Geschwindigkeit der Computer mit dem Funkgerät kommuniziert. `9600` Baud ist der de-facto Standard der meisten Logging- und Digitalmodus-Programme und sorgt für maximale Kompatibilität. Die Software (z.B. WSJT-X) muss auf den selben Wert eingestellt werden. Bei mir funktioniert z.B. auch 38400. 

---

### 05-07 CAT TOT – Timeout für CAT-Befehle

| | Wert |
|---|---|
| **Empfohlen** | `1000` ms |
| **Werkseinstellung** | `10` ms |

Der Timeout verhindert, dass das Gerät bei einer hängenden CAT-Verbindung dauerhaft blockiert. Die Werkseinstellung von 10 ms ist für reale Computersysteme zu knapp – 1000 ms (1 Sekunde) gibt der Software ausreichend Spielraum.

---

### 05-08 CAT RTS – RTS-Signal

| | Wert |
|---|---|
| **Empfohlen** | `DISABLE` |
| **Werkseinstellung** | `ENABLE` |

RTS (Request to Send) ist eine veraltete Methode zur PTT-Steuerung über die Serielle Schnittstelle. Da die PTT-Kontrolle über **Rig Control** (CAT) erfolgt, wird RTS nicht benötigt und deaktiviert.

---

### 07-12 PC KEYING – PC-Tastensteuerung

| | Wert |
|---|---|
| **Empfohlen** | `OFF` |
| **Werkseinstellung** | `OFF` |

Bleibt auf `OFF`. Die PTT-Steuerung läuft über Rig Control (CAT), nicht über DTR/RTS-Pins oder den DAKY-Pin des 6-Pin-DIN-Steckers.

---

### 08-01 DATA MODE – Datenmodus-Auswahl

| | Wert |
|---|---|
| **Empfohlen** | `OTHERS` |
| **Werkseinstellung** | `PSK` |

Das FT-891 unterscheidet intern zwischen RTTY, PSK und „Others". Da FT8 und die meisten modernen Digitalmoden keiner der vordefinierten Kategorien entsprechen, wird `OTHERS` gewählt. PSK könnte den internen PSK-Modem des Geräts aktivieren und die Übertragung verfälschen.

---

### 08-03 OTHERS DISP & 08-04 OTHERS SHIFT – Frequenzoffset

| | Wert |
|---|---|
| **Empfohlen** | `1500 Hz` |
| **Werkseinstellung** | `0 Hz` |

**Diese Einstellung ist entscheidend für ein vollständiges FT8-Spektrum!**

FT8 nutzt einen Frequenzbereich von 0–3000 Hz innerhalb der SSB-Bandbreite. Das Funkgerät und die Software müssen sich einigen, auf welchen Offsetbereich sie sich beziehen. Beide Werte auf `1500 Hz` zu setzen zentriert das Nutzfenster und stellt sicher, dass das gesamte FT8-Spektrum sichtbar und nutzbar ist.

> ⚠️ **Hinweis:** Bei `0 Hz` werden Signale oberhalb ~1500 Hz vom internen Filter des FT-891 abgeschnitten – selbst wenn WDH auf 3000 Hz steht (siehe unten). **Erst durch die 1500-Hz-Einstellung ist das komplette FT8-Band sichtbar.**

---

### 08-05 DATA LCUT FREQ – Unterer Frequenz-Cutoff

| | Wert |
|---|---|
| **Empfohlen** | `OFF` |
| **Werkseinstellung** | `300 Hz` |

Der untere Frequenzfilter schneidet standardmäßig alles unter 300 Hz ab – für Digitalmoden unerwünscht. Auf `OFF` stellen, damit das Signal unverändert bleibt.

---

### 08-07 DATA HCUT FREQ – Oberer Frequenz-Cutoff

| | Wert |
|---|---|
| **Empfohlen** | `OFF` |
| **Werkseinstellung** | `3000 Hz` |

Analog zum unteren Cutoff: Auch hier soll der FT-891 nicht in das Signal eingreifen. Auf `OFF` stellen (Encoder im Menü im Uhrzeigersinn drehen, bis `OFF` erscheint).

---

### 08-09 DATA IN SELECT – Audioquelle für Dateneingang

| | Wert |
|---|---|
| **Empfohlen** | `REAR` |
| **Werkseinstellung** | `REAR` |

Belässt man auf `REAR` – das Audio kommt über den 6-Pin-DIN-Stecker an der Rückseite (wie beim Digirig DR-891).

---

### 08-10 DATA PTT SELECT – PTT-Methode

| | Wert |
|---|---|
| **Empfohlen** | `DAKY` |
| **Werkseinstellung** | `DAKY` |

Bleibt auf `DAKY`. Die eigentliche PTT-Steuerung erfolgt über Rig Control (CAT) – diese Einstellung ist daher für unsere Konfiguration irrelevant, muss aber auf einen Wert gesetzt sein.

---

### 08-11 DATA OUT LEVEL – Audiopegel Datenausgang

| | Wert |
|---|---|
| **Empfohlen** | `50` |
| **Werkseinstellung** | `50` |

Ein guter Ausgangswert. Die Feinabstimmung des Pegels erfolgt in der Software (WSJT-X).

---

### 08-12 DAT BFO – Seitenband für Datenmoden

| | Wert |
|---|---|
| **Empfohlen** | `USB` |
| **Werkseinstellung** | `LSB` |

FT8 und nahezu alle modernen Digitalmoden werden im **Oberband (USB)** betrieben – so schreibt es der Bandplan vor. Auf `USB` umstellen.

---

### 16-03 HF PWR – Sendeleistung für HF-Bänder

| | Wert |
|---|---|
| **Empfohlen** | Nach Bedarf |
| **Werkseinstellung** | `100` W |

Der FT-891 hat separate Leistungseinstellungen je Modus. **Menü 16-03 steuert die Sendeleistung im Datenmodus.** FT8 funktioniert hervorragend mit 25–50 W – mehr ist meist nicht nötig und schont PA und Antenne.

---

### 16-04 DATA GAIN – Eingangspegel Daten

| | Wert |
|---|---|
| **Empfohlen** | `50` |
| **Werkseinstellung** | `50` |

Steuert den Eingangspegel des Audiosignals vom Interface (wenn 08-09 auf `REAR` steht). Der Standardwert 50 ist ein guter Ausgangspunkt; Feinabstimmung in WSJT-X.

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
