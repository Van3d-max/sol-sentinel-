# Revisione settimanale degli agenti

Generata il 30/11/2026 01:48. Modalità **automatica**: le proposte forti vengono applicate da sole (al massimo 3 filtri per agente) e un filtro che peggiora i risultati viene tolto da solo.

## Agente lenta (SOL-EUR)

Nessuna operazione chiusa finora: niente da imparare.

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

_Analisi di Claude non richiesta o non disponibile._

### Proposte di questa settimana

Dati insufficienti: 0 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente btc_intermedio (BTC-EUR)

Nessuna operazione chiusa finora: niente da imparare.

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

_Analisi di Claude non richiesta o non disponibile._

### Proposte di questa settimana

Dati insufficienti: 0 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente btc_lento (BTC-EUR)

Nessuna operazione chiusa finora: niente da imparare.

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

_Analisi di Claude non richiesta o non disponibile._

### Proposte di questa settimana

Dati insufficienti: 0 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente btc_veloce (BTC-EUR)

Nessuna operazione chiusa finora: niente da imparare.

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

_Analisi di Claude non richiesta o non disponibile._

### Proposte di questa settimana

Dati insufficienti: 0 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente eth_intermedio (ETH-EUR)

Nessuna operazione chiusa finora: niente da imparare.

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

_Analisi di Claude non richiesta o non disponibile._

### Proposte di questa settimana

Dati insufficienti: 0 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente eth_lento (ETH-EUR)

Nessuna operazione chiusa finora: niente da imparare.

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

_Analisi di Claude non richiesta o non disponibile._

### Proposte di questa settimana

Dati insufficienti: 0 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente eth_veloce (ETH-EUR)

| | Operazioni | Vinte | Risultato | Senza commissioni | Commissioni | Calo massimo |
|---|---|---|---|---|---|---|
| Ultimi 7 giorni | 1 | 0% | -0.71 € | +0.49 € | 1.20 € | 0.71 € |
| Dall'inizio | 1 | 0% | -0.71 € | +0.49 € | 1.20 € | 0.71 € |

Motivi di uscita: notizia shock 1 (-0.71 €)

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

### Analisi di Claude

### Cosa è successo
Nell'ultima settimana il bot ha fatto **una sola operazione** su ETH-EUR, lunedì 23 novembre alle 16:15, ed è finita in perdita: **-0,71 €** netti. È durata circa 16 minuti (0,26 ore) ed è stata chiusa dalla regola "notizia shock", per la notizia di una grossa vendita di ETH da parte di un ETF BlackRock.

Le commissioni sono state 1,20 €. Senza commissioni l'operazione avrebbe guadagnato +0,49 €. La perdita quindi è dovuta alle commissioni, non al movimento del prezzo.

Con una sola operazione non si può dire nulla di solido su come va la strategia. Win rate 0%, media e calo massimo coincidono tutti con questo singolo trade.

### Perché ha perso (cause probabili)
- **Commissioni troppo pesanti per un'operazione così breve.** 1,20 € di costi contro un guadagno lordo di 0,49 €. Se l'operazione è piccola, le commissioni mangiano quasi qualsiasi movimento. È l'osservazione più concreta che emerge dai dati.
- **Uscita per notizia, non per stop o target.** L'operazione è stata chiusa dalla regola notizia shock prima che stop (1,95%) o target (2,93%) fossero raggiunti. Questa uscita ha probabilmente evitato una perdita più grande, ma non posso confermarlo con i dati che ho.
- **Notizia negativa arrivata subito dopo l'ingresso.** Può essere semplice sfortuna di tempistica. Il contesto mostra un valore notizie di 0,094, basso, quindi al momento dell'ingresso il bot non vedeva allarmi.
- **Ingresso con prezzo già distante dalla media (2,4%).** È un dato del contesto, ma con un solo caso non so se sia rilevante. Non lo considero una causa dimostrata.

Non vedo uno schema: un trade non lo mostra. Anche il filtro candidato sull'orario 13-18 si basa solo su questa operazione e il test lo ha giustamente scartato (servono almeno 8 operazioni).

### Cosa proverei
1. **Non cambiare le regole di ingresso per ora.** Un solo trade non basta e rischierei di adattare il bot al caso.
2. **Continuare la simulazione** fino ad avere almeno 8-10 operazioni prima di valutare filtri.
3. **Controllare la dimensione della posizione rispetto alle commissioni.** Se 1,20 € sono tipici per ogni operazione, l'obiettivo minimo del 2,2% potrebbe non bastare a coprirli su importi piccoli. Conviene verificarlo con i numeri reali.
4. **Rivedere a parte la regola notizia shock**, quando ci saranno più casi: capire se le uscite per notizia evitano perdite o chiudono troppo presto.

### Proposte di questa settimana

Dati insufficienti: 1 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente intermedio (SOL-EUR)

Nessuna operazione chiusa finora: niente da imparare.

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

_Analisi di Claude non richiesta o non disponibile._

### Proposte di questa settimana

Dati insufficienti: 0 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente shib_intermedio (SHIB-EUR)

Nessuna operazione chiusa finora: niente da imparare.

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

_Analisi di Claude non richiesta o non disponibile._

### Proposte di questa settimana

Dati insufficienti: 0 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente shib_lento (SHIB-EUR)

Nessuna operazione chiusa finora: niente da imparare.

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

_Analisi di Claude non richiesta o non disponibile._

### Proposte di questa settimana

Dati insufficienti: 0 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente shib_veloce (SHIB-EUR)

| | Operazioni | Vinte | Risultato | Senza commissioni | Commissioni | Calo massimo |
|---|---|---|---|---|---|---|
| Ultimi 7 giorni | 0 | — | — | — | — | — |
| Dall'inizio | 3 | 0% | -7.72 € | -4.15 € | 3.56 € | 7.72 € |

Motivi di uscita: stop loss 2 (-5.56 €), trend finito 1 (-2.16 €)

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

### Analisi di Claude

### Cosa è successo
Nella settimana **shib_veloce** ha fatto solo **3 operazioni su SHIB-EUR**, tutte in perdita (0% vinte). Il totale è **-7,72 €**.

- 2 uscite per stop loss: -5,56 € in tutto (-2,80 e -2,76).
- 1 uscita per "trend finito": -2,16 €.
- Le commissioni sono state **3,56 €**, circa il 46% della perdita. Senza commissioni il risultato sarebbe -4,15 €.
- Il calo massimo coincide con la perdita totale, perché non c'è stato nessun guadagno a compensare.
- Il limite di perdita giornaliera (10 €) non è mai stato raggiunto.

### Perché ha perso (cause probabili)
Con 3 operazioni **non c'è abbastanza materiale per dire cosa non funziona**. Posso solo indicare ipotesi, non conclusioni:

- **Commissioni pesanti rispetto ai margini.** Per ogni operazione si pagano circa 1,19 € di commissioni. Anche un'operazione che va "quasi bene" parte già in svantaggio. Questo è l'unico dato abbastanza chiaro, ma non spiega da solo le perdite: anche senza commissioni il risultato sarebbe negativo.
- **Ingresso lontano dalla media (prima operazione).** Era a 4,2% dalla media, contro circa 1-1,5% delle altre. Può voler dire che il bot ha comprato dopo che il prezzo aveva già corso, e lo stop è scattato dopo 2 ore. È una sola operazione e non fa uno schema.
- **Trend debole (terza operazione).** La forza del trend era 0,15%, molto bassa rispetto a 1,15% e 1,48% delle altre. Il segnale era fragile e infatti è finito con "trend finito". Anche qui è un caso singolo.
- **Troppo permissivo?** La soglia di ingresso a 0,0 non filtra nulla. Questo però è solo un dubbio sulla configurazione, non è dimostrato dai dati.
- **Fasce orarie e giorni:** non dicono niente. Ogni fascia ha 1 operazione e tutte sono in perdita, quindi nessuna si distingue. I tre "filtri migliori" proposti dall'analisi sono rumore: ciascuno si basa su una sola operazione e non supera il minimo di 8 richiesto.

Una settimana di 3 operazioni perse può essere sfortuna come può essere una strategia debole. Non si può distinguere.

### Cosa proverei
- **Non cambiare nulla di grosso adesso** e aspettare almeno 8-10 operazioni prima di trarre conclusioni. Cambiare regole su 3 casi significa adattarsi al caso.
- **Controllare le commissioni**: verificare quanto pesano rispetto alla dimensione della posizione e all'obiettivo di 2,2%. Se mangiano una parte troppo grande del profitto atteso, il problema è strutturale e non di timing.
- **Tenere d'occhio due variabili** nelle prossime operazioni: distanza dalla media (ingressi molto sopra l'1,5%) e forza del trend (molto sotto l'1%). Sono solo cose da osservare, non filtri da applicare ora.
- Non proporre filtri su orario o giorno: i dati non li giustificano.

### Proposte di questa settimana

Dati insufficienti: 3 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente veloce (SOL-EUR)

| | Operazioni | Vinte | Risultato | Senza commissioni | Commissioni | Calo massimo |
|---|---|---|---|---|---|---|
| Ultimi 7 giorni | 1 | 100% | +2.01 € | +3.22 € | 1.22 € | 0.00 € |
| Dall'inizio | 4 | 50% | -0.80 € | +4.01 € | 4.81 € | 4.82 € |

Motivi di uscita: trend finito 1 (-1.70 €), stop loss 1 (-3.12 €), take profit 2 (+4.02 €)

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

### Analisi di Claude

### Cosa è successo
- Ci sono state solo **4 operazioni** su SOL-EUR: 2 vinte e 2 perse. Il risultato netto è **-0,80 €**.
- Le uscite sono state 2 take profit (+4,02 € in tutto), 1 stop loss (-3,12 €) e 1 uscita per "trend finito" (-1,70 €).
- Prima delle commissioni il bot era in **positivo di +4,01 €**. Le commissioni (4,81 €) hanno più che cancellato il guadagno.
- Le vincite valgono in media +2,01 € e le perdite -2,41 €. Con il 50% di operazioni vinte questo basta per stare in leggera perdita.
- Le prime 3 operazioni sono del 3-4 novembre, l'ultima del 25 novembre. Le prime tre non hanno i dati su ATR, obiettivo e stop, quindi forse sono state fatte con una versione diversa delle regole. I dati sono poco omogenei.

### Perché ha perso (cause probabili)
- **Commissioni troppo pesanti rispetto al guadagno per operazione.** Sono circa 1,2 € a operazione, contro vincite nette di circa 2 €. È la causa più concreta che emerge dai numeri.
- **Perdite un po' più grandi delle vincite.** Lo stop loss da solo (-3,12 €) vale più di una vincita media.
- **Il resto è troppo poco per dire qualcosa.** Le due operazioni perse avevano una forza del trend bassa (0,24 e 0,27) e le due vinte più alta (0,35 e 0,60). Sembra uno schema, ma con 4 operazioni può essere puro caso. Lo stesso vale per fasce orarie, notizie e distanza dalla media. Non lo considero un risultato.

### Cosa proverei
- **Non cambierei nessuna regola per ora.** Una settimana con 4 operazioni non basta per dire che la strategia funziona o non funziona.
- **Controllerei le commissioni:** se si può, userei ordini che costano meno (per esempio limit invece di market) o punterei a obiettivi più grandi rispetto al costo. Con un obiettivo minimo del 2,2% le commissioni pesano comunque molto.
- **Terrei d'occhio la forza del trend** (soglia circa 0,35%) come ipotesi da verificare. Va riguardata quando ci saranno almeno 8-10 operazioni.
- **Verificherei le versioni delle regole** nei dati, così da non mescolare operazioni vecchie e nuove.
- Il test dei filtri candidati (ore 0-6 e 13-18) non è passato: servono almeno 8 operazioni e ce ne sono 4. Non propongo filtri.

### Proposte di questa settimana

Dati insufficienti: 4 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente xrp_intermedio (XRP-EUR)

Nessuna operazione chiusa finora: niente da imparare.

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

_Analisi di Claude non richiesta o non disponibile._

### Proposte di questa settimana

Dati insufficienti: 0 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente xrp_lento (XRP-EUR)

Nessuna operazione chiusa finora: niente da imparare.

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

_Analisi di Claude non richiesta o non disponibile._

### Proposte di questa settimana

Dati insufficienti: 0 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente xrp_veloce (XRP-EUR)

| | Operazioni | Vinte | Risultato | Senza commissioni | Commissioni | Calo massimo |
|---|---|---|---|---|---|---|
| Ultimi 7 giorni | 0 | — | — | — | — | — |
| Dall'inizio | 1 | 0% | -2.13 € | -0.94 € | 1.19 € | 2.13 € |

Motivi di uscita: trend finito 1 (-2.13 €)

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

### Analisi di Claude

### Cosa e' successo
Nell'ultima settimana il bot ha fatto **una sola operazione** su XRP-EUR. Ha aperto martedì sera alle 19:45 e ha chiuso dopo circa 3,75 ore con il motivo "trend finito". Il risultato netto è **-2,13 €**.

Delle perdite, **1,19 €** sono commissioni. Senza commissioni la perdita sarebbe stata di -0,94 €. L'uscita non è stata per stop ma per fine del trend, quindi il prezzo non ha toccato il limite di perdita.

Con n=1 non si può dire nulla sulla qualità della strategia: vinte 0% e media -2,13 € sono numeri che vengono da un solo caso.

### Perche' ha perso (cause probabili)
Sono solo ipotesi, non schemi dimostrati:
- **Commissioni pesanti rispetto al movimento.** Più della metà della perdita viene dai costi. Con un obiettivo minimo del 2,2% e movimenti corti, le commissioni mangiano molto margine.
- **Ingresso con trend quasi assente.** La forza del trend era 0,004%, praticamente nulla, e la soglia di ingresso è 0,0, quindi il segnale scatta facilmente. Potrebbe aver preso un incrocio debole, ma con un solo caso non si può confermare.
- **Prezzo già lontano dalla media** (1,6%), con obiettivo al 2,27%, appena sopra il minimo richiesto. Può darsi che il movimento fosse già in parte esaurito, ma resta un'osservazione su un singolo trade.
- L'orario (sera) e il giorno (feriale) **non vanno letti come cause**: c'è un solo dato.

### Cosa proverei
- **Non cambiare le regole per ora.** Con 1 operazione qualunque modifica sarebbe un adattamento al caso.
- **Aspettare almeno 8 operazioni**, la soglia che il sistema stesso richiede, prima di valutare filtri. Il filtro candidato sulla fascia 19-23 non passa il test per questo motivo, e giustamente.
- **Tenere d'occhio le commissioni** su più operazioni: se pesano sempre così, il problema potrebbe essere la struttura (obiettivo basso rispetto ai costi) più che l'ingresso.
- Quando ci saranno più dati, controllare se gli ingressi con forza del trend molto bassa perdono più spesso degli altri.

### Proposte di questa settimana

Dati insufficienti: 1 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Proposte in attesa (non abbastanza forti per l'applicazione automatica)

Nessuna.
