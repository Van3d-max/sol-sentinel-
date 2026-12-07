# Revisione settimanale degli agenti

Generata il 07/12/2026 01:39. Modalità **automatica**: le proposte forti vengono applicate da sole (al massimo 3 filtri per agente) e un filtro che peggiora i risultati viene tolto da solo.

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
| Ultimi 7 giorni | 0 | — | — | — | — | — |
| Dall'inizio | 1 | 0% | -0.71 € | +0.49 € | 1.20 € | 0.71 € |

Motivi di uscita: notizia shock 1 (-0.71 €)

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

### Analisi di Claude

### Cosa e' successo
Nell'ultima settimana il bot ha fatto **una sola operazione** su ETH-EUR, lunedì 23 novembre alle 16:15. È durata circa 15 minuti (0,26 ore) ed è stata chiusa per "notizia shock": la notizia parlava di BlackRock che vende 1 milione di ETH (circa 1,75 miliardi di dollari). Il risultato netto è **-0,71 €**.

Senza le commissioni (1,20 €) l'operazione sarebbe stata in guadagno di +0,49 €. La perdita quindi viene tutta dai costi, non dal movimento del prezzo.

### Perche' ha perso (cause probabili)
Con una sola operazione **non si può parlare di schemi**. Posso solo dire cosa è successo in questo caso:

- **La notizia negativa ha fatto uscire il bot subito.** L'uscita non è arrivata dallo stop o dal take profit, ma dalla regola "notizia shock". Il prezzo era in realtà leggermente positivo prima dei costi.
- **Le commissioni pesano molto.** 1,20 € di costi su un'operazione che lordo valeva 0,49 € trasformano un piccolo guadagno in una perdita. Questo è un limite strutturale: con operazioni così piccole e veloci i costi mangiano il margine.
- **Il contesto all'ingresso era un po' tirato.** La distanza dalla media era 2,37% e la forza del trend 1,88%, cioè il prezzo era già abbastanza lontano dalla media: possibile ingresso in ritardo. Ma è solo un'ipotesi, non posso confermarla con un dato solo.
- **Il segnale delle notizie era basso (0,094) all'ingresso**, quindi la notizia shock probabilmente è arrivata dopo, ed era difficile da prevedere.

Il filtro candidato (ora tra 13 e 18) è stato scartato dal test, giustamente: serve un minimo di 8 operazioni e ce n'è una. Sarebbe inventare uno schema da un solo caso.

### Cosa proverei
- **Non cambiare nulla alle regole per ora.** Una perdita di 0,71 € non basta per giudicare la strategia.
- **Aspettare più dati**: almeno 8-10 operazioni prima di valutare qualunque filtro, meglio ancora qualche decina.
- **Guardare il peso delle commissioni** quando ci saranno più operazioni: se i costi restano più grandi del guadagno lordo medio, il problema è la strategia (obiettivo troppo piccolo rispetto ai costi), non l'orario o il giorno.
- **Verificare la regola "notizia shock"** su più casi: capire se uscire così presto aiuta o se taglia operazioni che sarebbero poi andate bene. Con un caso solo non lo so.

Nessun filtro da proporre: i dati non lo giustificano.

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
- Nella settimana ci sono state solo **3 operazioni**, tutte perdenti (0% vinte), per un totale di **-7,72 €**.
- Due sono finite in stop loss (-5,56 €) e una per "trend finito" (-2,16 €).
- Le **commissioni valgono 3,56 €**, quasi metà della perdita. Senza commissioni la perdita sarebbe stata -4,15 €.
- Il calo massimo coincide con la perdita totale (7,72 €), perché non c'è stata nessuna vittoria. Il limite di perdita giornaliera (10 €) non è mai stato raggiunto.
- Due operazioni sono durate circa 20-21 ore, sul grafico a 15 minuti. È un tempo lungo per una strategia che si chiama "veloce".

### Perché ha perso (cause probabili)
Con 3 operazioni **non si può dire che esista uno schema**. Ecco cosa si può dire e cosa no:
- **Commissioni:** è l'unico elemento abbastanza solido. Dalle cifre, stimo che ogni operazione costi circa 1,2 € di commissioni, forse attorno all'1% del capitale impiegato (è una stima, non un dato). L'obiettivo minimo è 2,2%, quindi buona parte del guadagno possibile verrebbe mangiata dai costi. Lo stop è all'1,5% circa, e con le commissioni la perdita reale è più alta.
- **Mercato:** probabilmente è stata una settimana poco favorevole al trend (due stop in due giorni vicini). Ma 3 casi non bastano per dirlo con certezza.
- **Orari e giorni:** le tre operazioni sono in tre fasce orarie diverse e tutte in giorni feriali. Non emerge nessuna differenza utile.
- **Contesto:** un'operazione è entrata con il prezzo lontano dalla media (4,2%) e un'altra con trend quasi assente (0,15%). Sono singoli casi, e non li considero cause dimostrate.

### Cosa proverei
- **Non cambierei nessuna regola in base a questa settimana.** Il campione è troppo piccolo e ogni modifica sarebbe un adattamento al caso.
- Aspetterei **almeno 8-10 operazioni** (meglio 20 o più) prima di valutare filtri.
- Intanto verificherei l'**impatto delle commissioni**: quanto pesano rispetto all'obiettivo del 2,2% e se la dimensione dell'operazione è adatta.
- Controllerei se è normale che le operazioni durino 20 ore con candele da 15 minuti, o se uscita e take profit sono troppo larghi per questa coppia.
- I filtri per fascia oraria che il sistema ha trovato sono tutti inutili: ognuno "evita" una sola perdita. Il test li ha già scartati per mancanza di dati, e sono d'accordo.

### Proposte di questa settimana

Dati insufficienti: 3 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Agente veloce (SOL-EUR)

| | Operazioni | Vinte | Risultato | Senza commissioni | Commissioni | Calo massimo |
|---|---|---|---|---|---|---|
| Ultimi 7 giorni | 0 | — | — | — | — | — |
| Dall'inizio | 4 | 50% | -0.80 € | +4.01 € | 4.81 € | 4.82 € |

Motivi di uscita: trend finito 1 (-1.70 €), stop loss 1 (-3.12 €), take profit 2 (+4.02 €)

**Freno automatico:** non attivo, l'agente puo' entrare

**Filtri appresi attivi:**
- nessuno

### Analisi di Claude

### Cosa è successo
- Solo **4 operazioni** su SOL-EUR: 2 vinte e 2 perse, totale **-0,80 €**.
- Le vincite sono due take profit da +2,01 €. Le perdite sono un "trend finito" (-1,70 €) e uno stop loss (-3,12 €).
- Perdita media (-2,41 €) più grande della vincita media (+2,01 €): con il 50% di vincite il conto resta in rosso.
- **Le commissioni (4,81 €) sono più grandi del guadagno lordo (4,01 €).** Senza commissioni il bot sarebbe in positivo, con le commissioni no.
- Nei dati c'è un'anomalia: tre operazioni sono del 3-4 novembre e una del 25 novembre, quindi non è davvero "una settimana". Inoltre la durata c'è solo per l'ultima operazione, quindi la "durata media 8,5 ore" vale per una sola operazione.

### Perché ha perso (cause probabili)
- **Poche operazioni: nessuno schema è affidabile.** Con 4 operazioni, ogni divisione per ora, notizie, distanza dalla media o forza del trend dipende dal caso. Per esempio, "forza trend sotto 0,354" ha perso 4,82 € e "sopra" ha guadagnato 4,02 €. Sembra netto, ma sono 2 operazioni per parte e non lo considero un segnale.
- **Le commissioni pesano molto.** Sono circa 1,2 € a operazione, più della metà di una vincita media. È la causa più concreta che vedo, anche se non conosco la dimensione delle posizioni.
- **Le regole di ingresso sono molto larghe.** `soglia_ingresso` a 0,0 non filtra nulla. È un'ipotesi: le due perdite avevano un trend debole (0,24 e 0,27) e le due vincite un trend più forte (0,35 e 0,60), ma resta un'ipotesi non verificata.
- Lo stop loss ha chiuso in perdita una sola volta. Non posso dire se lo stop sia troppo stretto o troppo largo.

### Cosa proverei
- **Non cambierei le regole in base a queste 4 operazioni.** I test sui filtri candidati (fascia notte 0-6 e fascia 13-18) non passano: servono almeno 8 operazioni e ne abbiamo 4.
- **Raccogliere più dati.** Prima di giudicare il bot servono almeno 20-30 operazioni, e conviene registrare la durata per ognuna.
- **Controllare le commissioni:** con quale dimensione di posizione e con quale tipo di ordine (maker o taker) vengono calcolate. Se ogni operazione paga circa 1,2 €, l'obiettivo minimo del 2,2% potrebbe non bastare.
- **Tenere d'occhio la forza del trend** come unica ipotesi da verificare, quando ci saranno abbastanza operazioni. Per ora non propongo filtri.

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

### Cosa è successo
Nell'ultima settimana il bot ha fatto **una sola operazione** su XRP-EUR: ingresso martedì 10 novembre alle 19:45, uscita dopo circa 3,75 ore per "trend finito". Il risultato netto è **-2,13 €**.

Di questi, -0,94 € vengono dal movimento di prezzo e **1,19 € dalle commissioni**. Le commissioni pesano quindi più della perdita sul prezzo. Lo stop (1,51%) non è scattato: il bot è uscito prima, quando il segnale di trend si è invertito.

### Perché ha perso (cause probabili)
Con una sola operazione non si può parlare di schemi. Quelle che seguono sono ipotesi da verificare, non conclusioni.

- **Commissioni alte rispetto al guadagno atteso.** L'obiettivo era 2,27%, appena sopra il minimo del 2,2%. Con tante commissioni, anche una perdita piccola sul prezzo diventa una perdita netta più grande.
- **Trend molto debole all'ingresso.** La forza del trend era 0,004%, quasi nulla. Può essere stato un segnale poco convinto, ma da un solo caso non lo posso dire con sicurezza.
- **Ingresso forse un po' in ritardo.** Il prezzo era all'1,6% dalla media, circa 2 volte l'ATR (0,755%). Può voler dire che il movimento era già in parte avvenuto, ma è solo una lettura possibile.
- **Fascia serale.** L'operazione è avvenuta di sera (19-23), ma con un solo caso non c'è nessuna prova che l'orario c'entri.

### Cosa proverei
- **Aspettare più dati.** Prima di cambiare qualcosa servono almeno una decina di operazioni, e il sistema stesso ne chiede almeno 8 per testare un filtro.
- **Controllare il peso delle commissioni** sulle prossime operazioni: se restano sopra metà del risultato lordo, l'obiettivo minimo del 2,2% potrebbe essere troppo vicino ai costi.
- **Tenere d'occhio** forza del trend e distanza dalla media nelle prossime operazioni, solo per vedere se tornano a essere un problema.
- **Non attivare nessun filtro per ora.** Il filtro candidato sull'orario 19-23 ha "guadagno 2,13 €" solo perché toglie l'unica operazione persa, e non dimostra niente.

### Proposte di questa settimana

Dati insufficienti: 1 operazioni, ne servono almeno 8 per proporre regole affidabili. Il freno automatico e le regole attuali restano in funzione.

## Proposte in attesa (non abbastanza forti per l'applicazione automatica)

Nessuna.
