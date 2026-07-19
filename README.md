# Adattatore USB-A → USB-C (Rev A: USB 2.0)

Progetto hobby: adattatore **passivo** con spina **USB-A maschio** (va nel PC) e presa
**USB-C femmina** (per chiavette USB-C). Zero firmware — solo PCB + case 3D.

**Rev A = USB 2.0** (480 Mbps, ~35-40 MB/s reali): scelta di partenza semplice, 2 layer,
economica, con lato USB-A realizzato come **paddle-card** (bordo PCB, nessun connettore).
Sufficiente per leggere chiavette comuni. Il SuperSpeed 5 Gbps è previsto come **Rev B
futura** (vedi `docs/future_rev_b_usb3_superspeed.md`): richiede connettore USB-A discreto,
USB-C 24 pin e PCB 4 layer a impedenza controllata.

Roadmap completa e decisioni di progetto: vedi il piano approvato
`~/.claude/plans/vorrei-realizzare-un-progetto-breezy-pizza.md` (o chiedi il riepilogo).

## Struttura cartelle

```
docs/                    Documentazione tecnica del progetto
  datasheets/             Datasheet PDF dei connettori scelti
  schematic_wiring.md      Tabella di collegamento pin-to-pin per lo schema KiCad
hardware/
  kicad/                  Progetto KiCad (schema + PCB)
    libraries/
      symbols/             Simboli custom (se servono)
      footprints/           Footprint custom (se servono, es. J2 se non trovato pronto)
bom/
  bom.md                  Distinta materiali con codici parte ordinabili
manufacturing/
  gerbers/                Output di fabbricazione (gerber + drill) per l'ordine PCB
  stackup/                Note sullo stackup 4 layer e calcolo impedenza
case/
  cad/                    Sorgente CAD del case (FreeCAD/Fusion)
  stl/                    STL esportati pronti per la stampa 3D
testing/                  Note e checklist di test del prototipo
```

## Stato attuale (Rev A — USB 2.0)

- [x] Fase 0: connettori selezionati (vedi `bom/bom.md`)
- [x] Fase 1: tabella di collegamento pronta (vedi `docs/schematic_wiring.md`)
- [ ] Schema KiCad da creare (`hardware/kicad/`), PCB 2 layer
- [ ] Footprint J2 (USB-C 16 pin) e footprint paddle J1 da impostare/verificare
- [ ] Layout PCB (semplice, no impedenza controllata)
- [ ] Ordine PCB (con opzione gold fingers per il paddle)
- [ ] Assemblaggio e test
- [ ] Case 3D

## Connettori scelti (Rev A)

| | Ruolo | Parte | Note |
|---|---|---|---|
| J1 | Va nel PC | **Paddle-card USB-A 2.0** (bordo PCB, 4 gold fingers) | Nessun connettore da comprare; vedi `manufacturing/paddle_usb-a_fab_notes.md` |
| J2 | Riceve la chiavetta | **GCT USB4085** — USB-C receptacle 16 pin (USB 2.0) | Footprint KiCad ufficiale; deve esporre CC1/CC2 separati |

Datasheet della versione SuperSpeed in `docs/datasheets/` (utili per la Rev B).

## Come iniziare in KiCad

1. Apri KiCad → **New Project** dentro `hardware/kicad/`, PCB **2 layer**.
2. Nello Schematic Editor, posiziona il simbolo di J2 (USB-C 16 pin), i 2 resistori
   56 kΩ (ed eventuale USBLC6) secondo `docs/schematic_wiring.md`.
3. Assegna i footprint: J2 → `USB_C_Receptacle_GCT_USB4085` (già in KiCad); J1 (paddle)
   → footprint edge community o disegnato a mano, vedi note di fabbricazione.
4. Esegui ERC, poi passa al PCB Editor. Layout semplice: D+/D- coppia corta, VBUS/GND
   larghi, paddle sul bordo con i keepout richiesti.

Quando lo schema è pronto (o se ti blocchi sul footprint del paddle), riprendiamo insieme.

## Licenza

Questo progetto è rilasciato sotto **CERN-OHL-S v2** (Strongly Reciprocal) — vedi
[LICENSE](LICENSE). In breve: puoi liberamente usare, studiare, modificare e produrre
questo design, anche commercialmente; se distribuisci una versione modificata devi
rilasciarla con la stessa licenza e rendere disponibili i file sorgente.
