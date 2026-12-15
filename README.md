# MorphText per SolidCraft

Plug-in per **SolidCraft** che crea scritte 3D con **effetto morphing**: un oggetto solo che,
guardato da lati diversi, mostra parole diverse.

- il **Testo 1** si legge dalla vista **Frontale**;
- il **Testo 2** si legge dalla vista **Destra**;
- il **Testo 3**, facoltativo, si legge dalla vista **Superiore**.

La scritta poggia su una base raccordata ed è pronta per la stampa 3D: come solido unico
oppure con le lettere separate, da incastrare nella base.

Autore: Nervino666 · Licenza: [Apache 2.0](LICENSE) · Per SolidCraft 0.61 o successivo, Windows.
Esiste anche la versione per Rhinoceros: [MorphText-Rhinoceros](https://github.com/Nervino666/MorphText-Rhinoceros).

![Scritta morphing PROVA / GIOCO](immagini/morphtext-iso.png)

| Vista Frontale | Vista Destra |
|---|---|
| ![Dal fronte si legge PROVA](immagini/morphtext-fronte.png) | ![Da destra si legge GIOCO](immagini/morphtext-destra.png) |

*Lo stesso oggetto: dal fronte si legge PROVA, da destra GIOCO.*

---

## Installazione

### Da GitHub, con aggiornamento online (consigliato)

1. Apri SolidCraft.
2. Vai in **Preferences › Plugins** e scegli l'installazione da **GitHub / URL**.
3. Scrivi l'indirizzo del repository:

   ```
   Nervino666/MorphText-SolidCraft
   ```

4. La schermata di conferma mostra cosa chiede il plug-in: comandi di modellazione e di misura,
   più il gruppo **plugin**, che serve solo al comando *Aggiorna* per installare la nuova
   versione. Il plug-in **non accede a file né alla rete**. Premi **Install**.

### Dal file .zip

1. Apri la pagina **[Releases](../../releases)** e scarica `morphtext-<versione>.zip`. Puoi
   scaricarlo anche da questa pagina. **Non estrarlo:** SolidCraft installa lo zip così com'è.
2. In SolidCraft vai in **Preferences › Plugins › Install plugin...** e scegli il file `.zip`.
3. Conferma i permessi con **Install**.

Anche installato così, il plug-in si aggiorna online con il comando **Aggiorna**, descritto qui sotto.

### Aggiornamento online

Nella scheda **Model**, gruppo **MorphText**, c'è il comando **Aggiorna**:

1. Premi **Aggiorna**: si apre una piccola finestra. In alto compare se su GitHub c'è una versione
   più recente, per esempio *"Disponibile MorphText 1.5.2 (ora hai la 1.5.1)"*, oppure *"Hai già
   l'ultima versione"*.
2. Se c'è una nuova versione, spunta **Installa la nuova versione** e premi **Esegui**.
3. Chiudi e riapri la finestra di MorphText: ora usi la nuova versione.

È SolidCraft a scaricare il pacchetto dalla pagina Releases di questo progetto; il plug-in gli
chiede solo di farlo. Il comando c'è dalla versione 1.5.0: chi ha una versione precedente
installa la 1.5.0 una volta a mano.

### Disinstallare

In **Preferences › Plugins** seleziona *MorphText* e scegli **Remove**.

---

## Come si usa

Nella scheda **Model**, gruppo **MorphText**, premi **Scritta morphing**. Si apre la finestra dei
parametri.

1. Scrivi **Testo 1** e **Testo 2**, e se vuoi il **Testo 3**.
2. Scegli font e misure. Con la casella **Preview** il modello si aggiorna mentre cambi i valori.
3. Premi **Esegui**. Durante il calcolo la finestra di avanzamento mostra la fase e la **percentuale**, per esempio "Lettera 3 di 5 - 42%".
4. Controlla il risultato dalle viste **Front**, **Right** e **Top**, poi esporta in **STL** o
   **3MF** per la stampa.

### Testi

| Campo | Significato |
|---|---|
| Testo 1, 2, 3 | Le parole lette dalle tre viste. Gli spazi separano le parole. |
| Font | Uno dei font installati con Windows, oppure il font interno di SolidCraft: sempre presenti, veloci e senza errori. |
| Grassetto, Corsivo | Lo stile del font. Se il font non ha lo stile chiesto, viene usato quello che ha. |

### Lettere

| Campo | Significato |
|---|---|
| Altezza lettere | Altezza della H maiuscola, in mm. |
| Spazio tra le lettere | Distanza fra una lettera e la successiva. |
| Ingrossa tratto | Allarga il tratto di ogni lettera di questi mm per lato, mentre i fori si stringono. Con tre testi aiuta molto. |
| Tutto maiuscolo | Lettere alte uguali: nessuna viene tagliata da una lettera più bassa. Consigliato. |
| Stessa altezza per tutte le lettere | Ingrandisce in proporzione minuscole e lettere tonde o accentate fino all'altezza della H. |

### Base di appoggio

| Campo | Significato |
|---|---|
| Forma della base | Rettangolo lungo la scritta, rettangolo dritto con i lati paralleli agli assi X e Y, oppure base che segue le lettere. |
| Spessore base | 0 = nessuna base. |
| Margine, raggio | Spazio attorno alle lettere e raccordo degli angoli. |
| Unisci | Lettere e base in un solo solido, pronto per l'STL. Con tre testi lettere e base restano corpi separati, appena sovrapposti: esportali insieme in un unico STL o 3MF, lo slicer li stampa come un pezzo solo. |

### Stampa separata e assemblaggio

Con **Lettere separate dalla base** ogni lettera è un pezzo a sé, con sotto un **tenone**, e la base
ha gli **incavi** corrispondenti: si stampano separatamente e poi si incastrano.

![Lettere separate con tenone e base con gli incavi](immagini/morphtext-incastri.png)

| Campo | Significato |
|---|---|
| Profondità dell'incastro | Altezza del tenone. La base deve restare chiusa sotto l'incavo per almeno 0,6 mm: con 3 mm di base l'incastro arriva al massimo a 2,4 mm. |
| Gioco dell'incastro | Aria per lato fra tenone e incavo. 0,2 mm va bene per la maggior parte delle stampanti FDM. |

Le lettere tonde (O, S, G…) vengono spianate alla linea di base, così hanno tutte un appoggio
piano.

### Consigli

- I font **bastoni in grassetto**, come Arial, Arial Black o Impact, danno il risultato migliore.
- Testi di **lunghezza diversa** vanno bene: le lettere del testo più corto vengono ripetute e
  sovrapposte, così da quella vista si legge una lettera sola.
- Con **tre testi** usa parole con lo stesso numero di lettere e un po' di *Ingrossa tratto*: se
  una lettera resta divisa in più pezzi, il riepilogo lo segnala.
- Con **tre testi** le lettere **strette** (I, J, 1, !) tagliano le lettere delle altre viste nella
  stessa posizione: per esempio dall'alto una E sopra la I di un'altra parola diventa una lineetta.
  MorphText lo segnala; usa il font **Courier New**, la cui I ha le grazie larghe, oppure cambia
  parola.

| Tre testi: SOLE / MARE / LUNA | Vista Superiore: LUNA |
|---|---|
| ![Tre testi con tratto ingrossato](immagini/morphtext-tre-testi.png) | ![Dall'alto si legge LUNA](immagini/morphtext-tre-testi-sopra.png) |

---

## Come funziona

Per ogni posizione la lettera del Testo 1 viene estrusa lungo Y, quella del Testo 2 lungo X e
quella del Testo 3 lungo Z; le estrusioni vengono poi intersecate. Le posizioni sono disposte in
diagonale, così da ogni vista le lettere non si coprono a vicenda. Tutto è costruito con i comandi
di SolidCraft, quindi il modello resta modificabile nella timeline.

## Licenza

Apache License 2.0: vedi [LICENSE](LICENSE). Puoi usare e ridistribuire MorphText, anche per
scopi commerciali, mantenendo l'avviso di copyright e la licenza.

Le immagini mostrano modelli di esempio generati con questo plug-in.
