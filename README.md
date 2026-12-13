# NATALIZIOOS

[![Release](https://img.shields.io/badge/release-v0.2.5.99.14__DEV-1f6feb.svg)](CHANGELOG.md)
[![Architettura](https://img.shields.io/badge/architettura-x86%20%7C%2032--bit-6f42c1.svg)](Makefile)
[![ARM](https://img.shields.io/badge/linea%20ARM-v0.0.8__DEV-0e7490.svg)](#linea-arm)
[![Toolchain](https://img.shields.io/badge/toolchain-Clang%20%7C%20GCC%20%7C%20NASM%20%7C%20LLD-555555.svg)](Makefile)
[![Esecuzione](https://img.shields.io/badge/emulatore-QEMU-4c9f70.svg)](Makefile)
[![Build](https://img.shields.io/badge/build-verified-success.svg)](BUILD_STATUS.md)
[![Stato](https://img.shields.io/badge/stato-development-f0ad4e.svg)](BUILD_STATUS.md)
[![Licenza](https://img.shields.io/badge/licenza-proprietaria-b91c1c.svg)](LICENSE)
[![Driver](https://img.shields.io/badge/driver-BSD--2--Clause%20OR%20GPL--2.0-2563eb.svg)](licenze/)

![Logo NATALIZIOOS](logo.png)

## Identità visiva
> **NATALIZIOOS** è un sistema operativo sperimentale freestanding per architetture x86 a 32 bit. Il progetto implementa una catena di avvio BIOS, un Boot Manager grafico, più kernel caricati in modo indipendente, driver hardware, gestione della memoria, filesystem virtuali, shell, tre ambienti desktop e otto edizioni (Personal, TV, AI, Programming Languages, Serie i, Hypervisor, Gaming ed Emulator), sviluppati a basso livello. La release descritta da questo repository è la **`v0.2.5.99.14_DEV`**, affiancata dalla linea **ARM `v0.0.8_DEV`**. L’immagine principale viene generata come disco raw avviabile e può essere eseguita in ambiente **QEMU** per attività di sviluppo, verifica e studio dei sistemi operativi.

> **Stato del progetto** — NATALIZIOOS è in sviluppo. Le funzionalità, le API interne e il layout dell’immagine possono cambiare tra le release. Il progetto non è destinato a sistemi di produzione né all’installazione su hardware contenente dati importanti.

> **Proprietà** — NATALIZIOOS è un progetto proprietario. Il codice sorgente, la documentazione, gli asset grafici, gli script, le immagini e gli altri materiali del repository sono soggetti alla [Licenza Proprietaria NATALIZIOOS](LICENSE). Nessun diritto di copia, modifica, redistribuzione, sublicenza o uso commerciale è concesso al di fuori dei termini della licenza o di un’autorizzazione scritta del titolare. I driver in `drivers/natkpi_*` sono un’eccezione: hanno la doppia licenza BSD-2-Clause OR GPL-2.0 (testi in [`licenze/`](licenze/)).

## Sommario
- [Identità visiva](#identità-visiva)
- [Novità della v0.2.5.99.14](#novità-della-v0259914)
- [Obiettivi](#obiettivi)
- [Metriche complete del repository](#metriche-complete-del-repository)
- [Panoramica tecnica](#panoramica-tecnica)
- [Boot Manager ed edizioni](#boot-manager-ed-edizioni)
- [Mappa dei kernel](#mappa-dei-kernel)
- [Funzionalità](#funzionalità)
- [Ambienti desktop](#ambienti-desktop)
- [Build vecchie e Legacy Code](#build-vecchie-e-legacy-code)
- [Linea ARM](#linea-arm)
- [Struttura del repository](#struttura-del-repository)
- [Requisiti](#requisiti)
- [Download della release](#download-della-release)
- [Compilazione](#compilazione)
- [Esecuzione con QEMU](#esecuzione-con-qemu)
- [Percorso firmware](#percorso-firmware)
- [Verifica della build](#verifica-della-build)
- [Limitazioni note](#limitazioni-note)
- [Roadmap](#roadmap)
- [Licenza e proprietà intellettuale](#licenza-e-proprietà-intellettuale)
- [Contributi](#contributi)
- [Immagini](#immagini)
- [README della release v0.2.5.33](#readme-della-release-v02533)

## Novità della v0.2.5.99.14

- **Personal 0.0.65 con l’interfaccia rifatta**: login e scelta dell’ambiente chiari, barra delle applicazioni con le finestre aperte e la data, menu Start con la ricerca, Impostazioni divise in sezioni (Aspetto, Account, Sistema, Dispositivi, Informazioni), finestre con ombra morbida e angoli arrotondati con antialias, doppio clic sulla barra del titolo per ingrandire, puntatore nuovo, watermark discreto.
- **vGPU realistica 4** (kernel 23): arcobaleno, Via Lattea, nebbia nelle valli; usata anche dietro il menu del **Boot Manager 2.0.9**, che mostra il conto alla rovescia per Natale.
- **Edizioni**: TV 0.1.55 (Camino), Serie i 0.1.25 (`SNDBRKMSG`), Hypervisor 0.1.25 (Mappa della memoria E820), AI 0.2.44 (giorno della settimana di una data), Programming Languages 0.56 (f-string del Python), Emulator 0.2.8 (prossimi byte e pila), Gaming 0.3.8 (Coppie con le carte di Natale).
- **Driver nuovo** `natkpi_ac97` (Intel AC’97, PCI 8086:2415).
- **RhapsodiOS, blocco 26** nel Desktop III: `hostinfo`, `sysctl`, `nvram`.
- **Build vecchie**: i firmware della v0.2.2.2 e della 0.2.4.2_prototype X e XI avviano di nuovo il loro `OS.BIN`; il disco delle correzioni arriva a 76 voci.
- **Linea ARM 0.0.8**: desktop utilizzabile con il mouse su ARM64 e ARM32.

Il dettaglio completo è in [`CHANGELOG.md`](CHANGELOG.md).

## Obiettivi

NATALIZIOOS nasce come piattaforma di ricerca e sperimentazione su tre aree principali:

1. **Sistemi operativi freestanding** — avvio senza dipendenze da un sistema ospitante, gestione diretta delle risorse e sviluppo di una toolchain minima.
2. **Grafica a basso livello** — controllo del framebuffer, rendering di primitive, gestione dell’input e costruzione di ambienti desktop senza framework del sistema ospitante.
3. **Strati software orientati agli oggetti** — runtime Objective-C locale, classi, selettori, dispatch dei messaggi e un modello ridotto di applicazione, finestra e vista eseguito nel contesto del sistema operativo.

Dalla serie 0.2.5 il progetto si è esteso a:

4. **Edizioni specializzate** — ogni edizione è un kernel separato con interfaccia, avvio e versione propri, scelto dal Boot Manager.
5. **Compatibilità e storia del progetto** — un emulatore x86 interno, il Legacy Code e l’archivio delle build vecchie, analizzate e corrette una per una.
6. **Intelligenza artificiale locale** — un’AI addestrata dal progetto, che gira interamente dentro il sistema.

Il progetto privilegia la leggibilità dell’architettura, la verificabilità del percorso di boot e la separazione tra componenti sperimentali.

## Metriche complete del repository

Il conteggio è stato eseguito sulle righe dei file sorgente presenti nell’albero della release `v0.2.5.99.14_DEV` (`.c`, `.h`, `.asm`, `.S` e, per gli strumenti, `.py`). Sono esclusi immagini disco, file binari generati e directory di build. Alcuni header generati (ad esempio la wiki incorporata nel Boot Manager) sono compresi nel kernel che li include.

| Area | Righe | Perimetro |
|---|---:|---|
| Boot e kernel 1 | 55.038 | `boot/` e `kernel/`: stage 1 e 2, kernel principale, shell testuale e grafica, Desktop 1, login. |
| Driver | 32.398 | `drivers/`: 79 moduli, compreso lo strato di compatibilità `natkpi`. |
| Filesystem e userspace | 1.765 | `fs/` e `userspace/`: VFS, RAMFS, N.A.T.FS. |
| Comandi portati | 28.390 | `ported/`: comandi di sistema, funzioni libc-style e blocchi RhapsodiOS. |
| Desktop 2 | 22.079 | Core completo in `desktop2_core/`. |
| Runtime e componenti grafici | 3.012 | `objc/`, `appkit/`, `gfx/`, `mach/`, `driverkit/`, `soundkit/`. |
| Kernel delle edizioni e dei servizi | 56.543 | `kernel2/`–`kernel23/` (Personal esclusa): DOS, Lab, Desktop 2 e 3, TV, AI, Programming Languages, Serie i, Hypervisor, Gaming, Boot Manager, Emulator, vGPU. |
| Personal Edition 0.0.65 | 97.972 | Sorgente della versione corrente in `kernel11/v0.0.65_SOURCE_CODE_PERSONAL`. |
| Firmware | 31.099 | Sorgenti di `6.10_OLD/` e `6.10_NEW/`. |
| Script e strumenti | 7.307 | Script Python di build, verifica, addestramento dell’AI e collaudo. |
| **Totale sorgente attivo** | **335.603** | Categorie additive. |
| Legacy Code I e II | 257.460 | Codice storico in `LEGACY_CODE/` e `LEGACY_CODE_II/`, conteggiato a parte. |
| Linea ARM 0.0.8 | 12.459 | Albero separato `arm/v0.0.8_ARM`. |

Le cartelle `v0.0.x_SOURCE_CODE_PERSONAL` precedenti restano nel repository come storico della Personal e non sono sommate al totale. Per aggiornare le metriche automatiche della build è disponibile `make stato`.

## Panoramica tecnica

Il processo di avvio segue questa sequenza:

```text
Immagine BIOS raw
      │
      ├── Stage 1: bootstrap iniziale
      ├── Stage 2: caricamento dei kernel dai descrittori
      ├── Kernel 21: Boot Manager 2.0.9
      │      ├── Shell testuale / Modalità grafica (kernel 1)
      │      ├── Edizioni (kernel 9, 11, 12, 13, 14, 15, 20)
      │      ├── Legacy Code, Emulator e build vecchie (kernel 22)
      │      └── Licenza, Wiki, Boot Manager classico (kernel 7)
      └── Kernel scelto
             ├── GDT, IDT, PIC, timer e SMP
             ├── memoria fisica, paging e heap
             ├── driver video, input, storage, audio e rete
             ├── VFS e filesystem
             ├── shell e login
             └── ambiente grafico o testuale
```

Ogni kernel aggiuntivo ha un descrittore con posizione, misura e CRC. Quando un kernel raggiunge il limite di caricamento non viene allargato: si crea un kernel nuovo, caricato da un settore più alto. A fine build `tools/controlla_descrittori.py` verifica tutti i descrittori dell’immagine.

## Boot Manager ed edizioni

Il Boot Manager (kernel 21) mostra processore, memoria, scheda video e disco rilevati, la scheda di ogni voce (kernel, settori, CRC, versione) e permette di verificare un kernel con il tasto **C** prima di avviarlo. Con **R** si attiva la resa realistica della vGPU.

| Tasto | Voce | Versione |
|---|---|---|
| 1 | Shell testuale (shell, DOS, Lab Mode, Lab Recovery) | 0.2.5.99.14_DEV |
| 2 | Modalità grafica (login, Desktop I, II e III, shell grafica) | 0.2.5.99.14_DEV |
| 3 | TV Edition | 0.1.55 |
| 4 | Personal Edition | 0.0.65 |
| 5 | AI Edition (AI locale; Qwen3-0.6B se presente il suo disco) | 0.2.44 |
| 6 | Programming Languages Edition (IDE e compilatori `_nat`, NAT-AMPP, NatWeb) | 0.56 |
| 7 | Serie i Edition (come IBM i / AS/400) | 0.1.25 |
| 8 | Hypervisor Edition (come VMware ESXi: DCUI e Host Client) | 0.1.25 |
| 9 | Gaming Edition (16 giochi, obiettivi, Sfida del giorno) | 0.3.8 |
| O | Legacy Code Old Version (Legacy Code I e II, Emulator, build vecchie) | Emulator 0.2.8 (prototype) |
| W | Wiki (la wiki completa della build in un browser) | v75 |
| K | Boot Manager classico | — |

## Mappa dei kernel

| Kernel | Contenuto |
|---|---|
| 1 | Kernel principale: shell testuale, shell grafica legacy, Desktop 1, login |
| 2 e 16 | Desktop 3 e i comandi portati da RhapsodiOS (blocchi 1–26) |
| 3 | DOS reale (programmi a 16 bit) |
| 4 / 5 | Lab Mode / Lab Recovery |
| 6 | Desktop 2 |
| 7 | Boot Manager classico |
| 9 | TV Edition |
| 10 | Avvio animato, modalità verbose e login |
| 11 | Personal Edition |
| 12 | AI Edition |
| 13 | Programming Languages Edition |
| 14 | Serie i Edition |
| 15 | Hypervisor Edition |
| 17 | Menu degli ambienti nuovo |
| 18 | Shell grafica nuova |
| 19 | Desktop III con VESA (grafica sui PC reali) |
| 20 | Gaming Edition |
| 21 | Boot Manager 2.0 |
| 22 | NATALIZIOOS Emulator (prototype) |
| 23 | vGPU realistica 4 |

## Funzionalità

### Kernel e servizi fondamentali

- ingresso in modalità protetta x86;
- gestione GDT, IDT, PIC e interrupt hardware;
- gestore della memoria fisica, paging e heap del kernel;
- timer, primitive di scheduling e CPU multiple (SMP);
- gestione di utenti, sessioni e shell;
- framebuffer e modalità grafiche a risoluzione variabile (BGA, VBE/VESA);
- filesystem virtuale, RAMFS e N.A.T.FS;
- logging diagnostico tramite seriale e console di debug 0xE9;
- supporto a immagini persistenti e snapshot QEMU.

### Driver e accesso all’hardware

La directory `drivers/` contiene 79 moduli. Oltre a VGA e framebuffer, tastiera e mouse PS/2, timer, ATA, PCI, CPU, RTC, speaker e UART, comprende:

- audio Intel HD Audio e AC’97;
- schede di rete e dispositivi di QEMU, VMware e VirtualBox;
- `pvpanic`, `debugcon`, il dispositivo didattico `edu` di QEMU;
- l’accesso in sola lettura all’archivio delle build vecchie (`ide_archivio`);
- lo strato di compatibilità `natkpi`, che registra i driver con doppia licenza BSD-2-Clause OR GPL-2.0.

### Runtime e servizi grafici

Il sottosistema `objc/` implementa un runtime compatto con:

- registrazione e ricerca dei selettori;
- registro delle classi;
- ereditarietà e ricerca dei metodi;
- cache per il dispatch dei messaggi;
- creazione e gestione delle istanze;
- `objc_msgSend` in Assembly x86.

Il sottosistema `appkit/` espone un modello ridotto di `NSView`, `NSWindow` e `NSApplication`. Il sottosistema `gfx/` supporta un motore vettoriale con stato grafico, traslazioni, tracciati, riempimenti e bordi, oltre a un percorso di disegno diretto sul framebuffer.

La **vGPU realistica** (kernel 23) genera paesaggi a sei temi (alba, tramonto, notte, deserto, lago, aurora) con bagliore, aberrazione cromatica, tubo CRT curvo, nuvole, neve, pini, uccelli, arcobaleno, Via Lattea e nebbia; la usano il Boot Manager, la TV, la Personal e la Gaming.

### Intelligenza artificiale

L’AI Edition contiene un’AI locale addestrata dal progetto (classificazione delle intenzioni, assistente e scrittore), riaddestrata a ogni build con `tools/ai/addestra_intenti.py`: nella `v0.2.5.99.14` raggiunge il 98,80% sull’insieme di prova e 171 risposte giuste su 182 frasi mai viste. Se è presente il disco `qwen3-0.6b-q8.img` (o le sue due parti), il Makefile lo collega da solo e l’edizione può usare anche **Qwen3-0.6B**.

### Utility e applicazioni

La directory `ported/` contiene comandi di sistema e funzioni libc-style utilizzati dalla shell e dagli ambienti grafici. Il Desktop 1 e il Desktop 2 includono strumenti per filesystem, diagnostica hardware, memoria, processi, storage, configurazione video e produttività di base. Nella shell grafica il comando `verifica-comandi` prova da solo tutte le righe di comando di prova (84 su 84 nella release corrente).

## Ambienti desktop

NATALIZIOOS include tre ambienti desktop indipendenti. La separazione consente di verificare tre modelli differenti di gestione dell’interfaccia senza sovrapporre i rispettivi percorsi di rendering e input.

| Ambiente | Avvio | Caratteristiche |
|---|---|---|
| **Desktop 1** | `desktop` oppure `gui` | Desktop nativo su framebuffer con finestre, barra delle applicazioni, terminale, editor, file manager, calcolatrice e strumenti diagnostici. |
| **Desktop 2** | `desktop2` oppure `gui2` | Desktop con core applicativo separato (kernel 6), bridge di input/framebuffer, file manager, terminale, applicazioni e giochi integrati. |
| **Desktop 3** | Selezione dal menu post-login | Ambiente in stile NeXTSTEP/OPENSTEP con terminale e i comandi portati da RhapsodiOS (kernel 2 e 16; variante VESA nel kernel 19). |

### Desktop 1

Desktop 1 è l’ambiente grafico nativo più esteso del kernel principale. Le applicazioni sono raggruppate in aree funzionali come dischi, diagnostica, sistema e file: navigazione del VFS, terminale ed editor, informazioni su CPU, memoria, PCI, ATA e framebuffer, monitoraggio dei task e dell’heap, boot log, interrupt e porte I/O, integrità dell’immagine e mappa dei settori, risoluzione, orologio, calendario, prestazioni, calcolo e conversione di valori.

### Desktop 2

Desktop 2 utilizza il codice contenuto in `desktop2_core/` e comunica con il kernel attraverso `kernel/desktop2.c`. Il bridge riceve gli eventi di tastiera e mouse già decodificati dai driver, li converte nel formato eventi del core, esegue il frame loop del core applicativo e converte il framebuffer software nel formato di NATALIZIOOS. La documentazione del bridge è in [`desktop2_core/README-PORT.md`](desktop2_core/README-PORT.md).

### Desktop 3

Desktop 3 nasce come ambiente tecnico per la verifica dello stack grafico e orientato agli oggetti (applicazione, finestre e viste del modello AppKit locale). Dalla serie 0.2.5 ospita il porting dei comandi di RhapsodiOS, a blocchi: nella release corrente sono 26, tra cui `apropos`, `makewhatis`, `mkfile`, `zdump`, `relpath`, `mesg`, `hostinfo`, `sysctl` e `nvram`. L’interfaccia viene rimodernata a passi verso lo stile NeXTSTEP/OPENSTEP.

## Build vecchie e Legacy Code

Dal Boot Manager, con il tasto **O**, si apre il menu LEGACY_CODE_OLD_VERSION:

- **Legacy Code I e II**: il codice storico del progetto;
- **NATALIZIOOS Emulator (prototype)**: un emulatore x86 interno (kernel 22) con SSE/SSE2, scheda Bochs VBE e 128 MB di memoria;
- **le build vecchie**: le 1617 voci (488 immagini) dell’archivio `BUILD_VECCHIE/_BOOTMANAGER/archivio.img`, con la scheda di ogni build (data, novità, collaudo, esito).

L’archivio originale non viene mai modificato. Le build corrette (ricompilate con gcc, patch ai sorgenti, firmware riparati) stanno nel disco separato `BUILD_VECCHIE_CORREZIONI/correzioni.img` (formato NATBCOR1, 76 voci), collegato in automatico dal Makefile. I dettagli sono in [`tools/build_vecchie/LEGGIMI.md`](tools/build_vecchie/LEGGIMI.md).

## Linea ARM

In parallelo alla linea x86 esiste NATALIZIOOS per **ARM64** e **ARM32** (`arm/v0.0.8_ARM`, distribuito in uno zip a parte), eseguito con `qemu-system-aarch64` e `qemu-system-arm` sulla macchina `virt`. La versione 0.0.8 ha la shell, gli utenti condivisi con la linea x86 e un desktop con tre finestre utilizzabile con il mouse (tavoletta virtio). L’obiettivo della linea è un’APK per Android 10 e successivi.

```bash
cd v0.0.8_ARM
make run        # ARM64
make run32      # ARM32
```

Richiede `clang`, `lld`, `qemu-system-arm` e `qemu-system-aarch64`.

## Struttura del repository

```text
boot/                      Bootstrap BIOS e caricamento dei kernel
kernel/                    Kernel 1: shell, login, Desktop 1 e header comuni
kernel2/ ... kernel23/     Kernel delle edizioni e dei servizi (vedi Mappa dei kernel)
drivers/                   Driver hardware e strato natkpi
fs/                        VFS, RAMFS e N.A.T.FS
userspace/                 Applicazioni e componenti user-facing
desktop2_core/             Core indipendente del Desktop 2
objc/                      Runtime Objective-C locale
appkit/                    NSView, NSWindow e NSApplication
gfx/                       Motore grafico vettoriale e diretto
mach/                      Bridge per le API Mach utilizzate dal progetto
driverkit/                 Modello orientato agli oggetti dei dispositivi
soundkit/                  Meter audio e logica di visualizzazione
ported/                    Utility, funzioni libc-style e comandi RhapsodiOS
LEGACY_CODE/, LEGACY_CODE_II/   Codice storico
BUILD_VECCHIE_CORREZIONI/  Disco delle correzioni delle build vecchie
docs/                      Wiki e documentazione HTML
licenze/                   Testi BSD-2-Clause e GPL-2.0 dei driver
scripts/                   Script di build e verifica
tools/                     Utility di sviluppo, AI, collaudo, build vecchie
6.10_OLD/                  Percorso firmware completo
6.10_NEW/                  Percorso firmware leggero
```

## Requisiti

### Toolchain

- GNU Make;
- NASM;
- Clang e LLD (preferiti dal Makefile), oppure GCC e binutils con supporto a 32 bit;
- Python 3;
- QEMU System x86;
- zip e unzip per le release divise in parti.

Su Debian o Ubuntu:

```bash
sudo apt update
sudo apt install make nasm clang lld gcc gcc-multilib binutils python3 qemu-system-x86 zip unzip
```

Su Windows il progetto viene compilato e provato anche con **MSYS2 (UCRT64)**.

La build non utilizza la libc del sistema ospitante, gli header standard del sistema o un runtime hosted.

## Download della release

Le release vengono distribuite in parti da 100 MB con il file `MD5SUMS.txt`. Per la `v0.2.5.99.14_DEV`:

```bash
cat v0.2.5.99.14_DEV.zip.part000 v0.2.5.99.14_DEV.zip.part001 v0.2.5.99.14_DEV.zip.part002 v0.2.5.99.14_DEV.zip.part003 v0.2.5.99.14_DEV.zip.part004 v0.2.5.99.14_DEV.zip.part005 > v0.2.5.99.14_DEV_.zip
md5sum v0.2.5.99.14_DEV_.zip        # confrontare con la riga v0.2.5.99.14_DEV.zip di MD5SUMS.txt
unzip v0.2.5.99.14_DEV_.zip
```

L’archivio delle build vecchie è distribuito a parte; estratto accanto alla cartella della build (`../BUILD_VECCHIE/_BOOTMANAGER/`) viene trovato in automatico:

```bash
cat BUILD_VECCHIE_archivio.zip.part000 BUILD_VECCHIE_archivio.zip.part001 > BUILD_VECCHIE_archivio_.zip
unzip BUILD_VECCHIE_archivio_.zip
```

## Compilazione

Eseguire i comandi dalla directory principale del repository.

### Immagine grafica

```bash
make clean && make -j2
```

Il comando genera tutti i kernel e l’immagine:

```text
natalizioos-0.2.5.99.14_DEV.img
```

A fine build vengono controllati tutti i descrittori dei kernel. Dopo una modifica ai sorgenti dei kernel 11–23 con un `make` incrementale, ricompilare il kernel interessato (oppure eseguire una build pulita):

```bash
make --no-print-directory -f Makefile.k14 K14_IMG=natalizioos-0.2.5.99.14_DEV.img
```

### Immagine testuale

```bash
make text
```

La build testuale è mantenuta per compatibilità con i flussi precedenti. Il percorso di sviluppo principale è la build grafica.

### Target di utilità

```bash
make help         # Elenca i target disponibili
make info         # Mostra le dimensioni dei componenti dell’immagine
make dump         # Mostra il settore iniziale dell’immagine
make stato        # Rigenera BUILD_STATUS.md
make clean        # Rimuove build e immagini generate
make reset-disk   # Ricrea l’immagine grafica
```

## Esecuzione con QEMU

### Avvio grafico

```bash
make run-gui
```

`make run` chiede se avviare il bootloader NATALIZIOOS o il percorso firmware NATALIZIOFIR. QEMU parte con 2 CPU, 512 MB di RAM (2048 se è presente il disco di Qwen3) e la scheda Intel HD Audio; il Makefile collega da solo il disco di Qwen3, l’archivio delle build vecchie e il disco delle correzioni, se presenti.

Altri dispositivi si aggiungono ridefinendo `QEMU_AUDIO`:

```bash
make run-gui QEMU_AUDIO="-device intel-hda -device hda-duplex -device AC97 -device edu"
```

### Build vecchie con il loro Boot Manager

```bash
make run-build-vecchie
```

### Avvio della build testuale e sessioni persistenti

```bash
make run-text
make run-persist
```

Utilizzare sempre una copia dell’immagine durante le prove che modificano il filesystem.

### UART

Per esporre la seriale su TCP `127.0.0.1:4444`:

```bash
make run-gui-uart
```

I target `run-text-uart`, `run-gui-proxy` e `run-text-proxy` sono disponibili per i flussi diagnostici documentati nel Makefile.

## Percorso firmware

Le directory `6.10_OLD/` e `6.10_NEW/` contengono due percorsi separati per l’integrazione del kernel in un’immagine firmware (NATALIZIOFIR). Non sono necessari per il normale sviluppo con QEMU.

```bash
make firmware-img
make run-firmware
make run-firmware-lite
./verifica_immagine.sh
```

Le misure del firmware riportate nella release `v0.2.5.33` sono conservate nella sezione [README della release v0.2.5.33](#readme-della-release-v02533).

## Verifica della build

Risultati verificati per la release `v0.2.5.99.14_DEV` (dettagli in [`BUILD_STATUS.md`](BUILD_STATUS.md)):

| Controllo | Risultato |
|---|---:|
| Build pulita (`make clean && make -j2`) | Superata |
| Descrittori dei kernel | Tutti corretti |
| Avvisi del compilatore | 131 (invariati) |
| `verifica-comandi` | 84 su 84 |
| Boot Manager in QEMU | Raggiunto, 1920×1080 |
| Personal Edition | Login, desktop, menu Start, Impostazioni verificati |
| AI, intenti | 98,80% sull’insieme di prova |
| Build vecchie riparate | v0.2.2.2, 0.2.4.2_prototype X e XI |
| Linea ARM 0.0.8 | Desktop verificato su ARM64 e ARM32 |

Il Boot Manager permette anche di verificare il CRC di ogni kernel con il tasto **C**; dal terminale:

```bash
python3 tools/controlla_descrittori.py natalizioos-0.2.5.99.14_DEV.img
```

La verifica del boot conferma la compilazione e l’avvio. Non sostituisce la verifica interattiva di ogni desktop, driver e applicazione.

## Limitazioni note

- Il sistema non implementa ancora un isolamento completo dei processi.
- Il modello di memoria virtuale per processo non è completo.
- Il bridge Mach copre esclusivamente le API utilizzate dagli strati presenti nel progetto.
- Desktop 2 copia e converte l’intero framebuffer software a ogni frame.
- La dimensione di ogni kernel è vincolata dalla sua capacità di caricamento; quando un kernel è pieno se ne aggiunge uno nuovo.
- L’avvio è solo BIOS: sui PC reali serve la modalità Legacy/CSM.
- Il driver AC’97 rileva il codec e regola il volume, ma non riproduce ancora suoni.
- I firmware della 0.2.4.2_prototype I/II e III non avviano ancora il loro kernel.
- Dentro QEMU senza accelerazione l’Emulator è lento: una build vecchia grafica arriva al login in 1–3 minuti.
- Le prestazioni e la compatibilità hardware non sono garantite al di fuori delle configurazioni testate in QEMU.

## Roadmap

- **0.2.5.99.15**: Qwen3 in un kernel dedicato, archivio delle build vecchie incluso nella release, kernel “lanciatore” per avviare le build vecchie in modo nativo (QEMU, PC reali, VMware, VirtualBox), driver AHCI, lettori di binari Mach-O e PE.
- **Fino alla 0.2.6.0**: completamento del porting RhapsodiOS, tutte le build vecchie funzionanti, driver per hardware reale, primi programmi a riga di comando di Windows e macOS.
- **0.2.6.0** correzioni · **0.2.7.0** Desktop III · **0.2.8.0** compatibilità di file, immagini, audio e archivi · **0.2.9.0** file manager · **0.3.0** setup, OOBE, Store · **0.3.1** canali insider e package manager NATPKG.
- **Linee lunghe**: kernel a 64 bit, compatibilità con le app di Windows e macOS, AI locale più grande, APK ARM, macchine virtuali reali nella Hypervisor.

## Licenza e proprietà intellettuale

Il repository è distribuito con la **Licenza Proprietaria NATALIZIOOS**, disponibile nel file [`LICENSE`](LICENSE) (anche in `LICENZA_PROPRIETARIA_NATALIZIOOS.md`). Il Software è concesso in licenza e non viene venduto.

La licenza consente esclusivamente l’uso personale o interno per valutazione, studio, ricerca, sviluppo e dimostrazione, oltre alla compilazione e all’esecuzione in ambienti personali o di laboratorio. Le modifiche sono consentite solo per uso interno e non distribuito.

Sono vietati, salvo autorizzazione scritta del titolare, la pubblicazione, la redistribuzione, la sublicenza, la vendita, l’uso commerciale, l’integrazione in prodotti o servizi di terzi, la distribuzione di fork o binari derivati e l’uso dei nomi o dei loghi del progetto per suggerire approvazione o affiliazione.

**Driver**: i file dello strato `natkpi` (`drivers/natkpi*.c`) sono distribuiti con la doppia licenza **BSD-2-Clause OR GPL-2.0**, a scelta di chi li riceve; i testi completi sono in [`licenze/`](licenze/).

I componenti di terze parti eventualmente presenti possono essere soggetti a condizioni aggiuntive. Devono essere conservate tutte le note di copyright e le attribuzioni incluse nei rispettivi file. La licenza proprietaria non concede diritti su materiali che il titolare non sia autorizzato a concedere.

Per i termini completi, le limitazioni di responsabilità e la procedura per richiedere autorizzazioni speciali, consultare [`LICENSE`](LICENSE).

## Contributi

Per contribuire al progetto:

1. compilare la modalità interessata;
2. avviare l’immagine in QEMU;
3. verificare il percorso di boot coinvolto e il CRC del kernel modificato;
4. eseguire `make stato` quando cambiano codice o dimensioni;
5. indicare toolchain, target e configurazione QEMU utilizzati;
6. preservare le attribuzioni presenti nei componenti interessati.

Le modifiche a bootloader, layout dell’immagine, memoria e framebuffer devono essere isolate e accompagnate da una verifica riproducibile.

## Immagini

### v0.2.5.99.14

![Boot Manager 2.0.9 con la vGPU 4](07-boot-manager.png)
![Personal 0.0.65: login](08-personal-login.png)
![Personal 0.0.65: desktop](09-personal-desktop.png)
![Personal 0.0.65: menu Start con la ricerca](10-personal-start.png)
![Personal 0.0.65: Impostazioni, Aspetto](11-personal-impostazioni.png)
![vGPU realistica 4: i sei temi](12-vgpu4-temi.png)
![TV 0.1.55: Camino](13-tv-camino.png)
![Serie i 0.1.25: SNDBRKMSG](14-serie-i.png)
![Hypervisor 0.1.25: Mappa della memoria](15-hypervisor-mappa.png)
![Gaming 0.3.8: Coppie con le carte di Natale](16-gaming-coppie.png)
![Programming Languages 0.56: f-string del Python](17-ide-python.png)
![Linea ARM 0.0.8: desktop su ARM64](18-arm64-desktop.png)

### Release precedenti

![Descrizione della foto](01-avvio.png)
![Descrizione della foto](02-desktop1.png)
![Descrizione della foto](03-desktop2.png)
![Descrizione della foto](04-cruscotto.png)
![Descrizione della foto](06-memoria.png)

## README della release v0.2.5.33

Il testo completo del README precedente è conservato qui, senza modifiche.

<details>
<summary>Mostra il README della v0.2.5.33</summary>


# NATALIZIOOS

[![Release](https://img.shields.io/badge/release-v0.2.5.33-1f6feb.svg)](CHANGELOG.md)
[![Architettura](https://img.shields.io/badge/architettura-x86%20%7C%2032--bit-6f42c1.svg)](Makefile)
[![Toolchain](https://img.shields.io/badge/toolchain-Clang%20%7C%20NASM%20%7C%20LLD-555555.svg)](Makefile)
[![Esecuzione](https://img.shields.io/badge/emulatore-QEMU-4c9f70.svg)](Makefile)
[![Build](https://img.shields.io/badge/build-verified-success.svg)](BUILD_STATUS.md)
[![Stato](https://img.shields.io/badge/stato-development-f0ad4e.svg)](BUILD_STATUS.md)
[![Licenza](https://img.shields.io/badge/licenza-proprietaria-b91c1c.svg)](LICENSE)

![Logo NATALIZIOOS](logo.png)

## Identità visiva
> **NATALIZIOOS** è un sistema operativo sperimentale freestanding per architetture x86 a 32 bit. Il progetto implementa una catena di avvio BIOS, un kernel monolitico, driver hardware, gestione della memoria, filesystem virtuali, shell e tre ambienti desktop sviluppati a basso livello.La release descritta da questo repository è la **`v0.2.5.33`**. L’immagine principale viene generata come disco raw avviabile e può essere eseguita in ambiente **QEMU** per attività di sviluppo, verifica e studio dei sistemi operativi.

> **Stato del progetto** — NATALIZIOOS è in sviluppo. Le funzionalità, le API interne e il layout dell’immagine possono cambiare tra le release. Il progetto non è destinato a sistemi di produzione né all’installazione su hardware contenente dati importanti.

> **Proprietà** — NATALIZIOOS è un progetto proprietario. Il codice sorgente, la documentazione, gli asset grafici, gli script, le immagini e gli altri materiali del repository sono soggetti alla [Licenza Proprietaria NATALIZIOOS](LICENSE). Nessun diritto di copia, modifica, redistribuzione, sublicenza o uso commerciale è concesso al di fuori dei termini della licenza o di un’autorizzazione scritta del titolare.

## Sommario
- [Identità visiva](#identità-visiva)
- [Obiettivi](#obiettivi)
- [Metriche complete del repository](#metriche-complete-del-repository)

- [Panoramica tecnica](#panoramica-tecnica)
- [Funzionalità](#funzionalità)
- [Ambienti desktop](#ambienti-desktop)
- [Struttura del repository](#struttura-del-repository)
- [Requisiti](#requisiti)
- [Compilazione](#compilazione)
- [Esecuzione con QEMU](#esecuzione-con-qemu)
- [Percorso firmware](#percorso-firmware)
- [Specifiche tecniche e prestazioni del firmware](#specifiche-tecniche-e-prestazioni-del-firmware)
- [Verifica della build](#verifica-della-build)
- [Limitazioni note](#limitazioni-note)
- [Licenza e proprietà intellettuale](#licenza-e-proprietà-intellettuale)
- [Contributi](#contributi)
- [Immagini](#Immagini)

## Obiettivi

NATALIZIOOS nasce come piattaforma di ricerca e sperimentazione su tre aree principali:

1. **Sistemi operativi freestanding** — avvio senza dipendenze da un sistema ospitante, gestione diretta delle risorse e sviluppo di una toolchain minima.
2. **Grafica a basso livello** — controllo del framebuffer, rendering di primitive, gestione dell’input e costruzione di ambienti desktop senza framework del sistema ospitante.
3. **Strati software orientati agli oggetti** — runtime Objective-C locale, classi, selettori, dispatch dei messaggi e un modello ridotto di applicazione, finestra e vista eseguito nel contesto del sistema operativo.

Il progetto privilegia la leggibilità dell’architettura, la verificabilità del percorso di boot e la separazione tra componenti sperimentali.

## Metriche complete del repository

Le metriche riportate di seguito descrivono l’intero perimetro tecnico della release: sistema base, tre ambienti desktop, componenti di runtime e grafica, firmware e strumenti di sviluppo. Il conteggio è stato eseguito sulle righe dei file sorgente effettivamente presenti nell’archivio; sono esclusi immagini disco, file binari generati e directory di build.

| Area | Righe | Perimetro |
|---|---:|---|
| Sistema base | 46.344 | Boot, kernel, driver, filesystem e userspace. Include le implementazioni del Desktop 1 e del Desktop 3. |
| Desktop 1 | 3.270 | Sottosezione di `kernel/desktop.c`, già compresa nel sistema base. |
| Desktop 2 | 14.474 | Core completo in `desktop2_core/`. |
| Desktop 3 | 1.103 | Sottosezione di `kernel/desktop3.c`, già compresa nel sistema base. |
| Runtime e componenti grafici | 6.893 | Runtime Objective-C, AppKit, motore grafico, bridge, DriverKit, SoundKit e utility integrate. |
| Firmware | 31.500 | Sorgenti di `6.10_OLD/` e `6.10_NEW/`. |
| Script e strumenti | 769 | Script di build, verifica e utility di sviluppo. |
| **Totale sorgente analizzato** | **99.980** | Categorie additive, con Desktop 1 e Desktop 3 evidenziati senza duplicazione. |

Desktop 1 e Desktop 3 sono riportati anche come indicatori separati per rendere leggibile la consistenza dei due ambienti, ma non vengono sommati una seconda volta al totale del sistema base. Il totale completo corrisponde quindi a **99.980 righe di sorgente**. Per aggiornare le metriche automatiche della build è disponibile `make stato`.

## Panoramica tecnica

Il processo di avvio segue questa sequenza:

```text
Immagine BIOS raw
      │
      ├── Stage 1: bootstrap iniziale
      ├── Stage 2: caricamento del kernel
      └── Kernel NATALIZIOOS
             ├── GDT, IDT, PIC e timer
             ├── memoria fisica, paging e heap
             ├── driver video, input e storage
             ├── VFS e filesystem
             ├── shell e login
             └── ambiente grafico o testuale
```

Stage 1 viene scritto nel settore iniziale dell’immagine. Stage 2 viene collocato a partire dal settore 1. Il kernel viene scritto a partire dal settore 9 e caricato in memoria prima del passaggio alla modalità protetta.

Il limite di caricamento imposto dal bootloader è una caratteristica tecnica rilevante: ogni incremento significativo del kernel deve essere valutato anche in relazione alla capacità di caricamento disponibile.

## Funzionalità

### Kernel e servizi fondamentali

- ingresso in modalità protetta x86;
- gestione GDT, IDT, PIC e interrupt hardware;
- gestore della memoria fisica, paging e heap del kernel;
- timer e primitive di scheduling;
- gestione di utenti, sessioni e shell;
- framebuffer e modalità grafiche a risoluzione variabile;
- filesystem virtuale, RAMFS e N.A.T.FS;
- logging diagnostico tramite seriale;
- supporto a immagini persistenti e snapshot QEMU.

### Driver e accesso all’hardware

La directory `drivers/` contiene i moduli per i principali dispositivi utilizzati dal progetto:

- VGA e framebuffer;
- tastiera e mouse PS/2;
- timer;
- controller ATA;
- enumerazione PCI;
- rilevamento CPU;
- RTC;
- speaker;
- UART;
- memoria e strumenti diagnostici;
- componenti di storage e monitoraggio del sistema.

### Runtime e servizi grafici

Il sottosistema `objc/` implementa un runtime compatto con:

- registrazione e ricerca dei selettori;
- registro delle classi;
- ereditarietà e ricerca dei metodi;
- cache per il dispatch dei messaggi;
- creazione e gestione delle istanze;
- `objc_msgSend` in Assembly x86.

Il sottosistema `appkit/` espone un modello ridotto di:

- `NSView` per viste e gerarchie di contenuti;
- `NSWindow` per finestre e contenitori;
- `NSApplication` per la gestione dell’applicazione e il ciclo di rendering.

Il sottosistema `gfx/` supporta un motore vettoriale con stato grafico, traslazioni, tracciati, riempimenti e bordi, oltre a un percorso di disegno diretto sul framebuffer.

### Utility e applicazioni

La directory `ported/` contiene comandi di sistema e funzioni libc-style utilizzati dalla shell e dagli ambienti grafici. Il Desktop 1 e il Desktop 2 includono inoltre strumenti per filesystem, diagnostica hardware, memoria, processi, storage, configurazione video e produttività di base.

## Ambienti desktop

NATALIZIOOS include tre ambienti desktop indipendenti. La separazione consente di verificare tre modelli differenti di gestione dell’interfaccia senza sovrapporre i rispettivi percorsi di rendering e input.

| Ambiente | Avvio | Caratteristiche |
|---|---|---|
| **Desktop 1** | `desktop` oppure `gui` | Desktop nativo su framebuffer con finestre, barra delle applicazioni, terminale, editor, file manager, calcolatrice e strumenti diagnostici. |
| **Desktop 2** | `desktop2` oppure `gui2` | Desktop con core applicativo separato, bridge di input/framebuffer, file manager, terminale, applicazioni e giochi integrati. |
| **Desktop 3** | Selezione dal menu post-login | Ambiente di integrazione per runtime, viste, finestre, rendering, rilevamento dispositivi e componenti audio. |

### Desktop 1

Desktop 1 è l’ambiente grafico nativo più esteso del progetto. Le applicazioni sono raggruppate in aree funzionali come dischi, diagnostica, sistema e file.

Sono inclusi strumenti per:

- navigazione del VFS;
- terminale ed editor;
- informazioni su CPU, memoria, PCI, ATA e framebuffer;
- monitoraggio dei task e dell’heap;
- boot log, interrupt e porte I/O;
- integrità dell’immagine e mappa dei settori;
- risoluzione, orologio, calendario e prestazioni;
- calcolo e conversione di valori.

### Desktop 2

Desktop 2 utilizza il codice contenuto in `desktop2_core/` e comunica con il kernel attraverso `kernel/desktop2.c`. Il bridge:

1. riceve gli eventi di tastiera e mouse già decodificati dai driver;
2. li converte nel formato eventi del core del desktop;
3. esegue il frame loop del core applicativo;
4. converte il framebuffer software nel formato utilizzato dal framebuffer di NATALIZIOOS.

La documentazione tecnica del bridge e delle relative limitazioni è disponibile in [`desktop2_core/README-PORT.md`](desktop2_core/README-PORT.md).

### Desktop 3

Desktop 3 è un ambiente tecnico dedicato alla verifica dello stack grafico e orientato agli oggetti del sistema. L’implementazione principale si trova in `kernel/desktop3.c`.

Il desktop costruisce una gerarchia composta da applicazione, finestre e viste. Il rendering viene eseguito attraverso il motore grafico del progetto, con coordinate locali e stato grafico annidato.

La release attuale include:

- pannello di menu;
- finestra Workspace;
- finestra Inspector;
- finestra degli strumenti di sistema;
- viste e finestre gestite tramite il modello AppKit locale;
- rendering con riempimenti, bordi, tracciati e traslazioni;
- rilevamento di CPU, disco e memoria tramite DriverKit;
- indicatore audio basato su smoothing e conversione mu-law;
- verifiche integrate per comandi, memoria, filesystem, bridge e runtime;
- area degli strumenti scorrevole tramite i tasti freccia.

La risoluzione di riferimento è **1024×768**. Premere `Esc` per tornare al menu di selezione dell’ambiente.

Desktop 3 non è ancora un window manager completo: la sua finalità attuale è verificare l’integrazione degli strati grafici e orientato agli oggetti all’interno del kernel.

## Struttura del repository

```text
boot/             Bootstrap BIOS e caricamento del kernel
kernel/           Kernel, shell, login e ambienti desktop
drivers/          Driver hardware e servizi di piattaforma
fs/               VFS, RAMFS e N.A.T.FS
userspace/        Applicazioni e componenti user-facing
desktop2_core/    Core indipendente del Desktop 2
objc/             Runtime Objective-C locale
appkit/           NSView, NSWindow e NSApplication
gfx/              Motore grafico vettoriale e diretto
mach/             Bridge per le API Mach utilizzate dal progetto
driverkit/        Modello orientato agli oggetti dei dispositivi
soundkit/         Meter audio e logica di visualizzazione
ported/           Utility e funzioni libc-style
scripts/          Script di build e verifica
tools/            Utility di sviluppo
assets/           Asset grafici del progetto, incluso il logo vettoriale
6.10_OLD/         Percorso firmware completo
6.10_NEW/         Percorso firmware leggero
```

## Requisiti

### Toolchain

- GNU Make;
- NASM;
- Clang e LLD, oppure GCC/binutils con output ELF32 freestanding;
- Python 3;
- QEMU System x86.

Su Debian o Ubuntu:

```bash
sudo apt update
sudo apt install make nasm clang lld qemu-system-x86 python3
```

La build non utilizza la libc del sistema ospitante, gli header standard del sistema o un runtime hosted.

## Compilazione

Eseguire i comandi dalla directory principale del repository.

### Immagine grafica

```bash
make
```

Il comando predefinito genera:

```text
natalizioos-0.2.5.33.img
```

Per una ricostruzione esplicita, preceduta dalla pulizia degli output precedenti:

```bash
make graphic
```

### Immagine testuale

```bash
make text
```

Il target genera:

```text
natalizioos-text-0.2.5.33.img
```

La build testuale è mantenuta per compatibilità con i flussi precedenti. Il percorso di sviluppo principale è la build grafica.

### Target di utilità

```bash
make help         # Elenca i target disponibili
make info         # Mostra le dimensioni dei componenti dell’immagine
make dump         # Mostra il settore iniziale dell’immagine
make stato        # Rigenera BUILD_STATUS.md
make clean        # Rimuove build e immagini generate
make reset-disk   # Ricrea l’immagine grafica
```

> `make graphic` elimina gli output precedenti. Conservare una copia dell’immagine prima di eseguire il target se è necessario mantenere un artefatto già generato.

## Esecuzione con QEMU

### Avvio grafico

```bash
make run-gui
```

### Avvio senza finestra grafica

```bash
make run
```

### Avvio della build testuale

```bash
make run-text
```

### Sessione non persistente

Per impedire che le scritture di una sessione modifichino l’immagine:

```bash
qemu-system-x86_64 \
  -drive format=raw,file=natalizioos-0.2.5.33.img,snapshot=on \
  -m 64M
```

Per i test persistenti è disponibile:

```bash
make run-persist
```

Utilizzare sempre una copia dell’immagine durante le prove che modificano il filesystem.

### UART

Per esporre la seriale su TCP `127.0.0.1:4444`:

```bash
make run-gui-uart
```

I target `run-text-uart`, `run-gui-proxy` e `run-text-proxy` sono disponibili per i flussi diagnostici documentati nel Makefile.

## Percorso firmware

Le directory `6.10_OLD/` e `6.10_NEW/` contengono due percorsi separati per l’integrazione del kernel in un’immagine firmware. Non sono necessari per il normale sviluppo con QEMU.

```bash
make firmware-img
make run-firmware
make run-firmware-lite
```

Dopo `make firmware-img`, verificare l’immagine con:

```bash
./verifica_immagine.sh
```

Lo script controlla la posizione del kernel, gli offset di caricamento, la geometria dell’immagine e le impronte dei componenti principali.

## Specifiche tecniche e prestazioni del firmware

Le prestazioni del firmware sono riportate in termini di footprint, capacità di caricamento, layout su disco e configurazione di esecuzione. I valori seguenti provengono dalle build completate nella release `v0.2.5.33`; non sono stime teoriche.

### Footprint degli artefatti

| Artefatto | Firmware completo | Firmware leggero | Note |
|---|---:|---:|---|
| Stage 1 | 512 byte | 512 byte | Settore BIOS iniziale. |
| Stage 2 | 40.463 byte | 1.238 byte | Capacità configurata: 65.536 byte, pari a 128 settori. |
| Kernel NATALIZIOOS | 519.804 byte | 519.804 byte | Immagine raw caricata come `OS.BIN`. |
| Boot EFI | 4.608 byte | 4.608 byte | Artefatto EFI generato dalla build. |
| Suite diagnostica | 32.768 byte | 32.768 byte | Componente separato nell’immagine firmware. |
| Immagine disco | 10 MiB | 6 MiB | Rispettivamente 20.480 e 12.288 settori da 512 byte. |

Il kernel occupa **1.016 settori/clusters** nell’immagine FAT16. Rispetto al limite di caricamento del percorso BIOS di 1.152 settori, il footprint attuale utilizza circa **l’88,2%** della capacità disponibile. Il margine residuo è quindi di 136 settori, pari a circa 69.632 byte prima dell’espansione del formato o del loader.

### Utilizzo della capacità di Stage 2

Nel firmware completo Stage 2 utilizza circa **il 61,7%** del limite configurato (`40.463 / 65.536` byte). Il firmware leggero utilizza circa **l’1,9%** dello stesso limite (`1.238 / 65.536` byte). Questa differenza riflette la quantità di servizi inclusi nei due percorsi e non rappresenta, da sola, una misura del tempo di avvio.

### Layout e località dei dati

| Area | Firmware completo | Firmware leggero |
|---|---:|---:|
| Stage 2 NATALIZIOOS | LBA 14.000 | — |
| Kernel NATALIZIOOS | LBA 15.000 | LBA 2.000 |
| Suite diagnostica | LBA 3.000 | LBA 3.000 |
| Log di sistema | LBA 2.000 | LBA 11.000 |
| Partizione utilizzabile | LBA 34–20.445 | LBA 34–12.253 |

Il layout separa il kernel, i log, la suite diagnostica e i componenti di aggiornamento. Nel firmware completo le capsule `UPDATE.CAP` e `ROLLBACK.CAP` occupano 80 settori ciascuna; nel firmware leggero le capsule generate occupano 3 settori ciascuna, con 2.048 byte effettivamente presenti nel contenitore FAT16.

### Configurazione di riferimento

Le build firmware sono state eseguite con NASM, Python 3 e QEMU System x86. I target di esecuzione del Makefile utilizzano `qemu-system-i386`, 64 MiB di RAM, VGA standard e seriale su standard output. La build è stata completata per entrambi i percorsi; il conteggio dei byte e il layout sono verificabili nuovamente con:

```bash
make firmware-img
make -C 6.10_NEW
make -C 6.10_OLD info
make -C 6.10_NEW info
```

Il progetto non include ancora un benchmark temporale automatizzato per misurare millisecondi di boot, throughput del framebuffer o latenza dei driver. Per questo motivo, questa sezione distingue intenzionalmente le metriche di footprint e layout dai benchmark dinamici: i valori riportati descrivono risorse occupate e capacità disponibili, non una promessa di prestazioni runtime su hardware reale.


## Verifica della build

`BUILD_STATUS.md` è un documento generato da `scripts/stato_build.py`. Per aggiornarlo:

```bash
make stato
```

La procedura legge la versione dal Makefile, conta le righe dei gruppi sorgente e tenta le build grafica e testuale prima di aggiornare lo stato.

Risultati verificati per questa release:

| Controllo | Risultato |
|---|---:|
| Build grafica | Superata |
| Build testuale | Superata |
| Kernel grafico | 519.804 byte |
| Kernel testuale | 156.596 byte |
| Boot in QEMU | Raggiunta la fase di login grafico |
| Memoria QEMU utilizzata nel test | 64 MiB |
| Firma del boot sector | `55 AA` |

La verifica del boot conferma la compilazione e l’avvio iniziale. Non sostituisce la verifica interattiva di ogni desktop, driver e applicazione.

## Limitazioni note

- Il sistema non implementa ancora un isolamento completo dei processi.
- Il modello di memoria virtuale per processo non è completo.
- Il bridge Mach copre esclusivamente le API utilizzate dagli strati presenti nel progetto.
- Desktop 3 è un ambiente di integrazione grafica, non ancora un window manager completo.
- Desktop 2 copia e converte l’intero framebuffer software a ogni frame.
- La dimensione del kernel è vincolata dalla capacità di caricamento dello Stage 2.
- Alcuni componenti sono sperimentali o storici e non appartengono alla build predefinita.
- Le prestazioni e la compatibilità hardware non sono garantite al di fuori delle configurazioni testate in QEMU.

## Licenza e proprietà intellettuale

Il repository è distribuito con la **Licenza Proprietaria NATALIZIOOS**, disponibile nel file [`LICENSE`](LICENSE). Il Software è concesso in licenza e non viene venduto.

La licenza consente esclusivamente l’uso personale o interno per valutazione, studio, ricerca, sviluppo e dimostrazione, oltre alla compilazione e all’esecuzione in ambienti personali o di laboratorio. Le modifiche sono consentite solo per uso interno e non distribuito.

Sono vietati, salvo autorizzazione scritta del titolare, la pubblicazione, la redistribuzione, la sublicenza, la vendita, l’uso commerciale, l’integrazione in prodotti o servizi di terzi, la distribuzione di fork o binari derivati e l’uso dei nomi o dei loghi del progetto per suggerire approvazione o affiliazione.

I componenti di terze parti eventualmente presenti possono essere soggetti a condizioni aggiuntive. Devono essere conservate tutte le note di copyright e le attribuzioni incluse nei rispettivi file. La licenza proprietaria non concede diritti su materiali che il titolare non sia autorizzato a concedere.

Per i termini completi, le limitazioni di responsabilità e la procedura per richiedere autorizzazioni speciali, consultare [`LICENSE`](LICENSE).

## Contributi

Per contribuire al progetto:

1. compilare la modalità interessata;
2. avviare l’immagine in QEMU;
3. verificare il percorso di boot coinvolto;
4. eseguire `make stato` quando cambiano codice o dimensioni;
5. indicare toolchain, target e configurazione QEMU utilizzati;
6. preservare le attribuzioni presenti nei componenti interessati.

Le modifiche a bootloader, layout dell’immagine, memoria e framebuffer devono essere isolate e accompagnate da una verifica riproducibile.

## Immagini
![Descrizione della foto](01-avvio.png)
![Descrizione della foto](02-desktop1.png)
![Descrizione della foto](03-desktop2.png)
![Descrizione della foto](04-cruscotto.png)
![Descrizione della foto](06-memoria.png)

</details>



