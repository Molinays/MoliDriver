<h1 align="center">MoliDriver</h1>

<p align="center">
  <strong>Trova, scarica e installa i driver giusti per il tuo PC.</strong><br>
  Fissi e portatili, Windows 10 e 11.
</p>

<p align="center">
  <a href="https://github.com/Molinays/MoliDriver/releases/latest"><img alt="Versione" src="https://img.shields.io/github/v/release/Molinays/MoliDriver?style=flat-square&label=VERSIONE&color=2B45FF"></a>
  <img alt="Windows" src="https://img.shields.io/badge/WINDOWS-10%20%7C%2011-2B45FF?style=flat-square">
</p>

<p align="center">
  <img src="docs/aggiornamenti.png" alt="Elenco dei driver da aggiornare" width="900">
</p>

## Scarica

| File | Quando usarlo |
|---|---|
| **[MoliDriver-Setup.exe](https://github.com/Molinays/MoliDriver/releases/latest/download/MoliDriver-Setup.exe)** | Si installa nel PC, con il collegamento nel menu Start |
| **[MoliDriver-Portable.exe](https://github.com/Molinays/MoliDriver/releases/latest/download/MoliDriver-Portable.exe)** | Si avvia subito, senza installazione. Comodo su una chiavetta |

All'avvio Windows chiede i permessi di amministratore: servono per installare i driver.

Se compare **"PC protetto da Windows"**, premi **Ulteriori informazioni**, poi **Esegui comunque**: MoliDriver non ha una firma digitale a pagamento. L'impronta SHA-256 di ogni file è nella [pagina della versione](https://github.com/Molinays/MoliDriver/releases/latest).

## Come si usa

1. Premi **Cerca aggiornamenti**. Il controllo non modifica nulla.
2. Scegli i driver. Un clic su una riga mostra versione, data, peso, fonte e novità.
3. Premi **Installa selezionati**. Prima viene creato un punto di ripristino.
4. Alla fine leggi il riepilogo e, se serve, riavvia.

La prima ricerca di solito dura meno di un minuto, sui PC con molti componenti anche di più: Microsoft limita le richieste ravvicinate e MoliDriver aspetta quando glielo chiede. Puoi premere **Mostra i risultati** in qualsiasi momento.

## Dove cerca

- **Microsoft:** Windows Update e il catalogo Microsoft Update
- **Componenti:** NVIDIA, AMD, Intel
- **Produttori di PC e schede madri:** ASUS, Dell, HP, Lenovo, per il modello esatto

Se più fonti hanno un driver per lo stesso dispositivo, ne propone uno solo. BIOS e firmware sono esclusi.

**Anche ciò che è scollegato.** Controlla i dispositivi USB usati su questo PC nell'ultimo anno, come una chiavetta Wi-Fi o Bluetooth. Il driver nuovo viene preparato, e Windows lo valuta quando li ricolleghi.

**La marca conta.** Lo stesso componente può avere driver personalizzati per i PC di altre marche. Per i componenti interni MoliDriver accetta solo driver di chi ha fatto il chip, della marca del tuo PC o di Microsoft.

**Fa tutto da solo.** La prima volta ti chiede di accettare le licenze dei produttori, in un'unica finestra. Poi scarica e installa senza altre domande. Resta una finestra da completare solo in pochi casi:

- il Bluetooth Intel, se non c'è una versione nel catalogo Microsoft: l'installazione silenziosa riavvierebbe il PC da sola
- le Radeon su Windows 10 e quelle precedenti alla serie RX 5000
- Armoury Crate

## Portatili

<p align="center">
  <img src="docs/touchpad.png" alt="Scheda di un touchpad" width="900">
</p>

- **Touchpad.** Trova i driver ELAN, Synaptics e ASUS. Se Windows usa il touchpad come un mouse, senza scorrimento con due dita, propone quello del produttore
- **Tasti Fn e luce della tastiera.** Riconosce i dispositivi di ASUS, HP, Lenovo, Dell, Acer e MSI, anche quando Windows li chiama "sconosciuti"
- **Colori della tastiera.** Li gestisce l'app della marca. MoliDriver installa quella giusta: OMEN Gaming Hub e Lenovo Vantage dal Microsoft Store, Armoury Crate dal sito ASUS
- **ASUS fino al 2019.** Installa ATK Package per i tasti Fn e Smart Gesture per i gesti del touchpad
- **Acer e MSI.** I driver arrivano dal catalogo Microsoft, più un collegamento alla pagina ufficiale

Dopo aver installato un driver del chipset può comparire un dispositivo nuovo, per esempio il touchpad. In quel caso premi **Controlla di nuovo**.

## Se qualcosa va storto

- Un driver fatto per un'altra marca compare in cima ai risultati, con il tasto **Rimuovi**
- Un driver che fallisce viene ritentato altre 2 volte, poi si passa al successivo e leggi il motivo
- Se un dispositivo smette di funzionare, usa il **punto di ripristino** di Windows
- In **Driver installati**, **Salva una copia** esporta i driver aggiunti a Windows, **Installa da file** li rimette e **Rimuovi driver** ne toglie uno
- In **Cronologia** trovi l'esito di ogni installazione

I file scaricati vengono controllati prima dell'installazione: firma digitale o impronta quando il produttore le fornisce, e in ogni caso la verifica di Windows, che accetta solo driver firmati.

## Aggiornamenti

MoliDriver controlla da solo se c'è una versione nuova e ti chiede prima di installarla. Le novità sono nelle [versioni pubblicate](https://github.com/Molinays/MoliDriver/releases).

---

© 2026 Moli. Tutti i diritti riservati.
