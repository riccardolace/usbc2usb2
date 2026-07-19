# BOM — Rev A: Adattatore USB-A 2.0 (paddle) → USB-C — Progetto 2

Versione **USB 2.0** (480 Mbps), 2 layer, con lato USB-A realizzato come **paddle-card**
(bordo PCB, nessun connettore da comprare). Per la versione SuperSpeed vedi
`../docs/future_rev_b_usb3_superspeed.md`. Prezzi indicativi basso volume (5-10 pz).

| Rif. | Componente | Codice ordinabile | Footprint KiCad | Q.tà | Prezzo/unità (~) | Note |
|---|---|---|---|---|---|---|
| J1 | Spina USB-A 2.0 = **paddle-card** (4 gold fingers sul PCB) | — nessuna parte — | footprint edge/paddle (vedi note) | 0 | **0 €** | Bordo PCB. Richiede finitura oro + smusso: vedi `../manufacturing/paddle_usb-a_fab_notes.md` |
| J2 | Presa USB-C 16 pin (USB 2.0) | **GCT USB4085** (o LCSC 16 pin equiv. con CC1/CC2 separati) | `USB_C_Receptacle_GCT_USB4085` (ufficiale KiCad) | 1 | ~0,40-0,80 € | Riceve la chiavetta USB-C. Deve esporre CC1 e CC2 separatamente |
| R1 | Resistore 56 kΩ ±1%, 0603 | es. RC0603FR-0756KL (Yageo) | R_0603 | 1 | ~0,01 € | Pull-up CC1 (A5) → VBUS |
| R2 | Resistore 56 kΩ ±1%, 0603 | es. RC0603FR-0756KL (Yageo) | R_0603 | 1 | ~0,01 € | Pull-up CC2 (B5) → VBUS |
| U1 (opz.) | TVS array ESD, D+/D- | USBLC6-2SC6 | SOT23-6 | 1 | ~0,10-0,20 € | Protezione ESD su D+/D-, vicino a J2 |
| C1 (opz.) | Condensatore bypass VBUS | 10 µF 0805 X7R 16V | C_0805 | 1 | ~0,05 € | Vicino a J2 |

**Totale componenti (senza ESD, senza PCB):** ~0,5-0,9 € per pezzo (**un solo connettore
da comprare**, il lato USB-A è gratis).

## Note sui footprint

- **J1 (paddle USB-A 2.0):** non è un componente ma una geometria di piazzole sul bordo
  del PCB. Non c'è un footprint nativo KiCad "ufficiale"; opzioni:
  1. cercare un footprint **community** "USB Type A Plug / paddle / edge" (ne esistono
     diversi usati nei dongle tipo Arduino/ESP), oppure
  2. disegnarlo in KiCad seguendo il disegno meccanico della spina USB-A 2.0 (4 pad sul
     layer TOP, ordine VBUS/D-/D+/GND).
  **Da verificare le dimensioni contro lo standard USB-A prima di ordinare.** Dettagli e
  requisiti di fabbricazione in `../manufacturing/paddle_usb-a_fab_notes.md`.
- **J2 (USB-C 16 pin):** GCT USB4085 ha footprint **ufficiale già in KiCad**
  (`USB_C_Receptacle_GCT_USB4085`). Se scegli un equivalente LCSC per PCBA, verifica che
  porti fuori **CC1 e CC2 su pin separati** (alcuni cinesi economici li omettono/uniscono).

## Confronto con la versione SuperSpeed (per memoria)

| | Rev A (USB 2.0, questa) | Rev B (USB 3.0 futura) |
|---|---|---|
| Velocità reale | ~35-40 MB/s | 100-450 MB/s |
| Lato USB-A | paddle gratis | connettore Würth ~0,50 € (paddle impossibile) |
| Lato USB-C | 16 pin | 24 pin full-featured |
| PCB | 2 layer semplice | 4 layer, impedenza 90 Ω |
| Difficoltà | bassa | media (signal integrity) |
