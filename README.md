# FORMICA LANGTONIANA

![Versione](https://img.shields.io/badge/versione-1.1.1-e8b85c?style=flat-square&labelColor=171511)
![Licenza](https://img.shields.io/badge/licenza-AGPL--3.0-8a6d3b?style=flat-square&labelColor=171511)
![Automa](https://img.shields.io/badge/automa-Langton_1986-d4a346?style=flat-square&labelColor=171511)
![Topologia](https://img.shields.io/badge/topologia-Toro_2D_%2F_3D-998c75?style=flat-square&labelColor=171511)
![Stack](https://img.shields.io/badge/stack-HTML5_%7C_CSS3_%7C_Vanilla_JS-5c4928?style=flat-square&labelColor=171511)
![Dipendenze](https://img.shields.io/badge/dipendenze-zero_(offline_ready)-4f9c7a?style=flat-square&labelColor=171511)

**FORMICA LANGTONIANA** è un simulatore interattivo dell'automa cellulare bidimensionale ideato da **Christopher Langton (1986)** e delle sue generalizzazioni a stati multipli (Turmiti con alfabeto `R`, `L`, `U`, `N`), ambientato su una superficie a **topologia toroidale** con doppia rappresentazione (**Toro 2D** planare e **Toro 3D** prospettico ruotabile) e un'interfaccia ispirata alle macchine meccaniche di calcolo in carbone, bronzo e ottone.

[Puoi usarla qui](https://tagtthespellcaster.github.io/Formica-Langtoniana/)

## Caratteristiche principali

* **Motore multi-stato toroidale (`R` / `L` / `U` / `N`):** supporta sia la regola classica a 2 stati (`RL`, caratterizzata dalla transizione dal caos all'autostrada periodica di 104 passi intorno ai 10.000 passi) sia sequenze generalizzate fino a 16 stati ciclici con istruzioni di sterzata:
  * `R`: rotazione di $+90^\circ$ (destra)
  * `L`: rotazione di $-90^\circ$ (sinistra)
  * `U`: inversione di $180^\circ$
  * `N`: nessuna rotazione ($0^\circ$, passo diritto)
* **Doppia rappresentazione topologica (Toro 2D / Toro 3D):**
  * **Toro 2D:** griglia ortogonale ad alta nitidezza per il posizionamento e la rimozione di formiche, l'impostazione della rotta iniziale e la pittura diretta di ostacoli sulle celle.
  * **Toro 3D:** proiezione prospettica tridimensionale ruotabile con mouse o touch (dotata di inerzia, auto-rotazione attivabile, zoom tramite rotella e illuminazione direzionale sui tasselli colorati) per osservare la continuità senza bordi della superficie toroidale.
* **Esecuzione ad alta velocità e controllo fine:** avanzamento continuo regolabile da 2 a oltre 4.000 passi al secondo, avanzamento discreto di `+1 PASSO` o `+1.000 PASSI`, scelta di tre risoluzioni della matrice ($84 \times 52$ Compatta, $120 \times 74$ Standard, $168 \times 104$ Estesa) e disposizione simmetrica a 4 formiche.
* **Archivio preset e programmazione libera:** include 10 configurazioni celebri (*Formica Classica RL*, *Caos Illimitato RLR*, *Simmetria Perpetua LLRR*, *Cardioide Riempitivo*, *Triangolo di Sierpiński*, *Spirale Aurea*, *Labirinto Quadrato*, *Costruttore Rapido*, *Turmite con Inversione*, *Turmite Direzionale*) oltre a un campo per testare qualsiasi stringa personalizzata.

## Struttura e utilizzo

L'applicazione è distribuita come singolo file HTML autonomo (`formica_langtoniana.html`) con stili e tipografia interamente integrati, senza dipendenze esterne né necessità di connessione di rete:

1. Clona o scarica il repository.
2. Apri il file `formica_langtoniana.html` in un browser moderno (Chrome, Firefox, Edge, Safari).

```bash
git clone https://github.com/<utente>/formica-langtoniana.git
cd formica-langtoniana
```

## Controlli dell'interfaccia

| Comando | Funzione |
| :--- | :--- |
| `AVVIA` / `PAUSA` | Avvia o sospende l'esecuzione continua dei passi dell'automa |
| `+1 PASSO` / `+1.000 PASSI` | Esegue istantaneamente un singolo passo o un blocco di 1.000 passi |
| `RIPRISTINA` | Azzera la griglia, riporta il contatore a 0 e riposiziona la formica al centro |
| `TORO 2D` / `TORO 3D` | Commuta tra vista planare interattiva e modello tridimensionale ruotabile |
| `POSIZIONA FORMICA` | Aggiunge o rimuove una formica nella cella cliccata (vista 2D) |
| `DIPINGI CELLA` | Modifica ciclicamente lo stato delle singole celle tramite clic o trascinamento (vista 2D) |
| `ROTTA` | Seleziona l'orientamento iniziale (`NORD`, `EST`, `SUD`, `OVEST`) per le nuove formiche |
| `STRINGA REGOLA` + `APPLICA` | Imposta una regola personalizzata composta dai caratteri `R`, `L`, `U`, `N` |

## Licenza

Questo progetto è distribuito sotto i termini della licenza **GNU Affero General Public License v3.0 (AGPL-3.0)**. Consulta il file `LICENSE` per il testo completo della licenza.
