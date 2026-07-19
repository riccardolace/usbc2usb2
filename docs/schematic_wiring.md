# Tabella di collegamento (netlist) — Rev A: USB-A 2.0 paddle → USB-C (USB 2.0)

Versione **USB 2.0** (480 Mbps). Design passivo, 2 layer, semplice. Per la versione
SuperSpeed 5 Gbps vedi `future_rev_b_usb3_superspeed.md`.

Connettori:
- **J1** = spina USB-A 2.0 realizzata come **paddle-card** (bordo del PCB con 4 gold
  fingers). Nessun componente: sono piazzole d'oro sul layer TOP. Specifiche di
  fabbricazione: `manufacturing/paddle_usb-a_fab_notes.md`.
- **J2** = presa USB-C 16 pin (USB 2.0). Es. **GCT USB4085** (footprint KiCad ufficiale
  `USB_C_Receptacle_GCT_USB4085`) o equivalente LCSC 16 pin che esponga CC1 e CC2 separati.

## Semplicità della Rev A

Solo USB 2.0 → **nessuna coppia SuperSpeed, nessun incrocio TX/RX, nessuna impedenza
controllata**. Le uniche linee dati sono D+/D- (480 Mbps, molto tolleranti). 4 net di
segnale + le CC. Tutto qui.

## Tabella pin-to-pin

| Net | J1 (paddle USB-A, pad TOP) | J2 (USB-C receptacle 16 pin) | Note |
|---|---|---|---|
| **VBUS** | Pad 1 (VBUS) | A4, A9, B4, B9 (tutti i VBUS) | Unire tutti i VBUS del connettore C |
| **D-** | Pad 2 (D-) | A7 (Dn1) **e** B7 (Dn2) — uniti | Dritto (no incrocio). Uniti per reversibilità |
| **D+** | Pad 3 (D+) | A6 (Dp1) **e** B6 (Dp2) — uniti | Dritto (no incrocio) |
| **GND** | Pad 4 (GND) | A1, A12, B1, B12 (tutti i GND) | Massa comune; collegare anche lo shell di J2 |
| **CC1** | — | A5 (CC) | Pull-up **R1 = 56 kΩ → VBUS** |
| **CC2** | — | B5 ("VCONN"/CC2) | Pull-up **R2 = 56 kΩ → VBUS** |
| **SBU1** | — | A8 | Non connesso |
| **SBU2** | — | B8 | Non connesso |

Ordine pad del paddle USB-A (guardando i contatti): **1=VBUS, 2=D-, 3=D+, 4=GND**
(ordine standard della spina USB-A). Verifica l'orientamento sul footprint scelto.

## Perché Rp = 56 kΩ verso VBUS (invariato rispetto alla versione SS)

Il nostro adattatore **emula un host** verso la chiavetta USB-C. Un host Type-C annuncia
sé stesso con un **pull-up Rp su entrambi i CC verso VBUS**. **56 kΩ = "Default USB
Power"**, la scelta standard per adattatore passivo. Serve un resistore **indipendente su
ciascun CC** perché la chiavetta è inseribile nei due versi. Il pin B5 (etichettato
"VCONN" su alcuni datasheet) va trattato come **CC2** con il suo pull-up.

## ESD opzionale

Consigliato ma non obbligatorio: **USBLC6-2SC6** (SOT23-6) sulle linee D+/D-, vicino al
connettore USB-C. Protegge da scariche elettrostatiche durante l'inserimento.

## Prossimo passo in KiCad

1. Nuovo progetto KiCad in `hardware/kicad/`, PCB **2 layer**.
2. Simboli: connettore USB-C 16 pin (J2), 2 resistori 56 kΩ, ed eventualmente USBLC6.
   Per J1 (paddle) si usa una **piazzola/footprint edge**, non un simbolo connettore
   classico — vedi note di fabbricazione.
3. Etichette globali per le net: `VBUS`, `GND`, `USB2_DP`, `USB2_DN`, `CC1`, `CC2`.
4. Collega come da tabella. ERC → poi layout.
5. Layout: D+/D- come coppia corta e affiancata (nice-to-have ~90 Ω ma USB 2.0 perdona);
   VBUS/GND larghi; il paddle sul bordo scheda con i keepout richiesti.
