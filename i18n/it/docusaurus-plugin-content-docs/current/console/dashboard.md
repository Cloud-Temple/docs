---
title: Personalizzare la dashboard
---

import vueEnsemble from '@site/docs/console/images/dashboard_vue_ensemble.png'
import personnaliser from '@site/docs/console/images/dashboard_personnaliser.jpg'
import catalogue from '@site/docs/console/images/dashboard_catalogue.jpg'
import reglages from '@site/docs/console/images/dashboard_reglages_carte.jpg'
import onglets from '@site/docs/console/images/dashboard_onglets.jpg'
import alertesSelection from '@site/docs/console/images/dashboard_alertes_selection.jpg'
import consommation from '@site/docs/console/images/dashboard_consommation_options.jpg'
import commandes from '@site/docs/console/images/dashboard_commandes_options.jpg'
import compteurs from '@site/docs/console/images/dashboard_compteurs.jpg'
import activite from '@site/docs/console/images/dashboard_activite_options.jpg'

La dashboard della Console Cloud Temple raccoglie le informazioni del vostro tenant sotto forma di **card**: alert, consumo, quote, attività, supporto e risorse. È possibile scegliere le card da visualizzare, regolare il loro contenuto e distribuirle in schede.

<img src={vueEnsemble} alt="Vue d'ensemble d'un tableau de bord personnalisé en mode clair : onglet Exploitation avec les cartes Quotas, Occupation de l'infrastructure, Support et Incidents ; valeurs masquées" />

*Esempio di disposizione personalizzata nella scheda Esploitation. I valori dei contatori e delle gauge sono mascherati per questa illustrazione.*

Questa pagina descrive la dashboard di un **tenant**. La [vista organizzazione](./console_quickstart.md#vista-organizzazione) dispone della propria dashboard.

## Accedere alla dashboard

1. Accedete alla Console e [scegliete il tenant di lavoro](./onboarding.md#scegliere-il-proprio-tenant-di-lavoro).
2. Aprite **Dashboard** nella navigazione.

La disposizione iniziale presenta **I miei alert**, **Consumo**, **I miei ordini** e **Attività delle ultime 24 h**, in base ai servizi e ai diritti disponibili. Utilizzate il pulsante **Aggiorna** in alto nella pagina per ricaricare i dati.

:::info[Un contenuto adattato ai vostri accessi]
Il catalogo delle card e le informazioni proposte dipendono dai prodotti attivati sul tenant, dalle risorse disponibili e dalle vostre autorizzazioni. Personalizzare la dashboard non conferisce alcun diritto aggiuntivo sui servizi.
:::

## Aggiungere e regolare una card

<img src={personnaliser} alt="Bouton Personnaliser et bouton de rafraîchissement du tableau de bord" />

1. Cliccate su **Personalizza** in alto nella pagina.
2. Cliccate su **Aggiungi una card** nella griglia.
3. Nel **Catalogo delle card**, cliccate su **Aggiungi** accanto al tipo desiderato.
4. Regolate la card nel pannello che si apre a destra della pagina.
5. Cliccate su **Termina** per uscire dalla personalizzazione.

<img src={catalogue} alt="Extrait du catalogue proposant les cartes Alertes, Consommation, Quotas, Occupation, Support, Incidents et Interventions" style={{maxWidth: 380}} />

Lo stesso tipo di card può essere aggiunto più volte con impostazioni diverse. È possibile, ad esempio, creare una card per gli alert critici e una seconda per l'insieme degli alert, oppure separare gli ordini aperti dagli ordini chiusi.

In modalità personalizzazione, il pulsante di impostazioni sopra ogni card consente di riaprire le sue impostazioni. Le modifiche vengono applicate man mano. Chiudere il pannello riporta alla griglia senza annullare le modifiche.

### Nome, larghezza e densità

- **Nome della card**: inserite un titolo di massimo 60 caratteri nell'intestazione o nel pannello di impostazioni. Eliminate il titolo personalizzato per recuperare quello del tipo di card.
- **Larghezza**: scegliete il numero di colonne occupate o allargate il bordo destro della card. La griglia comprende fino a quattro colonne, in base alla larghezza dello schermo.
- **Densità**: scegliete **Compatta** o **Confortevole** per adattare la presentazione dei numeri, delle gauge e delle liste.

L'altezza segue il contenuto. Le card **I miei ordini** e **Attività delle ultime 24 h** consentono anche di scegliere un'altezza di **4, 6 o 10 righe**.

<img src={reglages} alt="Réglages d'une carte : nom, largeur de une à quatre colonnes et densité compacte ou confortable" style={{maxWidth: 380}} />

### Spostare o rimuovere una card

Su uno schermo che consente lo spostamento, trascinate la card per la sua maniglia o l'intestazione verso la posizione desiderata. Su uno schermo stretto, le card si impilano e le possibilità di larghezza e spostamento si adattano allo spazio disponibile.

Per rimuovere una card, cliccate sul suo cestino e confermate. Il pulsante **Annulla** del messaggio visualizzato consente di tornare su questa rimozione per qualche secondo. Riguarda l'ultima azione annullabile e non costituisce un storico di tutte le vostre modifiche. È inoltre possibile aggiungere di nuovo questo tipo di card dal catalogo.

Rimuovere una card modifica solo la vostra dashboard: le risorse che presenta restano disponibili nelle pagine dei servizi.

## Distribuire le card in schede

Le schede consentono di raggruppare le card per utilizzo, ad esempio per il monitoraggio degli alert, del consumo o delle operazioni. La dashboard può contenere fino a **otto schede**.

1. Attivate **Personalizza**.
2. Cliccate su **Distribuisci in schede** per creare una seconda scheda. Il pulsante **+** della barra consente poi di aggiungerne altre.
3. Selezionate una scheda e utilizzate la sua matita per rinominarla.
4. Per spostare una card in un'altra scheda, scegliete la **Scheda** di destinazione nelle sue impostazioni. È anche possibile depositare la card sulla scheda di destinazione tramite trascinamento.
5. Cliccate su **Termina**.

<img src={onglets} alt="Onglets Principal et Infrastructure, avec les commandes de renommage, suppression, ajout d'onglet et ajout de carte" />

Il cestino della scheda selezionata consente di eliminarla dopo conferma, insieme alle card che contiene. L'ultima scheda non può essere eliminata. Quando la disposizione non comprende più di una scheda, la barra delle schede scompare dopo la personalizzazione.

## Scegliere le informazioni da visualizzare

| Card | Informazioni visualizzate | Impostazioni specifiche |
| --- | --- | --- |
| **I miei alert** | Alert delle risorse e dei servizi accessibili. | Alert monitorati, raggruppati per prodotto; livello minimo **Attenzione** o **Critico**; visualizzazione **Elenco** o **Per dominio**. |
| **Consumo** | Consumo del mese in corso o andamento mensile, con accesso al gestore dei costi. | Periodo, previsione di fine mese, confronto con il mese precedente; storico di 3, 6 o 12 mesi, o durata automatica in base alla larghezza; ripartizione per prodotto o totale. |
| **Quote** | Utilizzo delle quote per i prodotti che espongono questa informazione. | Prodotti da visualizzare. |
| **Occupazione dell'infrastruttura** | Tasso di occupazione CPU, RAM e storage delle infrastrutture VMware e OpenIaaS, quando le metriche sono accessibili. | Prodotti da visualizzare. |
| **Supporto** | Ticket aperti, risposte e validazioni attese, incidenti di supporto. | Contatori da visualizzare. |
| **Incidenti** | Incidenti aperti sul tenant e incidenti mutualizzati. | Contatori da visualizzare. |
| **Interventi** | Interventi in corso e pianificati. | Contatori da visualizzare. |
| **I miei ordini** | Ultimi ordini aperti o chiusi e il loro stato. | Stato, prodotti e numero di righe. |
| **Attività delle ultime 24 h** | Attività create nelle ultime 24 ore, con il loro stato e le informazioni di avanzamento o di errore disponibili. | Tutte le attività o solo gli errori; numero di righe. |
| **Le mie risorse** | Contatori delle risorse dei prodotti accessibili. | Contatori da visualizzare, raggruppati per prodotto. |

### Leggere gli alert

Nelle impostazioni di **I miei alert**, selezionate gli alert da monitorare. Ogni prodotto può essere espanso per selezionare gli alert uno per uno; la sua casella consente di selezionare o deselezionare l'intero gruppo. È così possibile monitorare le macchine virtuali in errore senza visualizzare tutti gli alert del prodotto.

<img src={alertesSelection} alt="Sélection des alertes surveillées, avec le groupe VM Instances déplié" style={{maxWidth: 380}} />

Il livello **Attenzione** include gli avvisi e gli alert critici; il livello **Critico** conserva solo gli alert critici. Con quest'ultimo livello, le impostazioni propongono solo gli alert suscettibili di essere critici.

La visualizzazione **Per dominio** raggruppa gli alert. A seconda del dominio, un clic apre direttamente la pagina interessata o filtra l'elenco nella card. **Mostra tutto** rimuove questo filtro. Gli alert che dispongono di un link consentono di accedere alla pagina corrispondente.

Un messaggio **Nessun alert in corso** riguarda solo gli alert monitorati e i dati accessibili. Se un caricamento fallisce, la card segnala i domini interessati: questo errore non deve essere interpretato come assenza di alert.

### Interpretare il consumo, le quote e l'occupazione

- **Consumo**: scegliete **Mese in corso** per una sintesi, o **Più mesi** per seguire l'andamento. Attivate le informazioni di previsione di fine mese e di confronto con il mese precedente secondo il vostro bisogno. Per lo storico, scegliete una durata automatica in base alla larghezza della card, o fissate 3, 6 o 12 mesi, poi una visualizzazione **Per prodotto** o **Totale**. La previsione è una stima. Per consultare il dettaglio, aprite il [Gestore dei costi](./billing/concepts.md).
- **Quote**: le gauge rappresentano l'utilizzo dei limiti del prodotto. Per VM Instances, la quota massima resta soggetta allo stock disponibile.
- **Occupazione dell'infrastruttura**: i numeri corrispondono all'ultimo valore disponibile, mediato sugli host e sugli spazi di storage. Descrivono l'occupazione dell'infrastruttura, e non il tasso di utilizzo di una quota. Una misura assente o in errore appare come non disponibile, non come occupazione nulla.

<img src={consommation} alt="Options de consommation : période, informations complémentaires et durée de l'historique" style={{maxWidth: 380}} />

Per le card **Quote** e **Occupazione dell'infrastruttura**, selezionate i prodotti desiderati nelle impostazioni. Due card separate possono servire a confrontare i prodotti, con un titolo proprio per ciascuna.

### Selezionare i contatori

Le card **Supporto**, **Incidenti**, **Interventi** e **Le mie risorse** propongono un elenco di contatori da spuntare. Per le risorse, espandete il prodotto per scegliere ogni contatore, o utilizzate la casella del prodotto per selezionare il gruppo. Ad esempio, una card può visualizzare le macchine virtuali VMware e un'altra le zone di disponibilità.

<img src={compteurs} alt="Choix des compteurs de ressources, avec les machines virtuelles et les zones de disponibilité VMware" style={{maxWidth: 380}} />

### Filtrare gli ordini

Nei **I miei ordini**, scegliete lo stato **Aperto** o **Chiuso**, i prodotti da monitorare e il numero di righe da visualizzare. Aggiungete due card se desiderate conservare le due viste affiancate. Il link **Vedi tutto** dà accesso alla pagina completa degli ordini.

<img src={commandes} alt="Paramètres des commandes : hauteur de 4, 6 ou 10 lignes, densité et statut ouvert ou fermé" style={{maxWidth: 380}} />

### Consultare le attività

Scegliete **Tutte** o **Solo errori** nelle impostazioni, poi 4, 6 o 10 righe secondo lo spazio desiderato.

<img src={activite} alt="Paramètres de la carte Activité des dernières 24 h : hauteur, densité et filtre des échecs" style={{maxWidth: 380}} />

Quando la card è impostata su **Tutte**, i filtri **Tutte**, **Errori** e **In corso** consentono di scegliere le attività elencate. Cliccate su un'attività per consultarne il dettaglio.

Il perimetro è quello dei vostri diritti sul registro delle attività. Quando è limitato alle vostre operazioni, la card visualizza **Solo le vostre attività**. Per uno storico più ampio, utilizzate la pagina [Log](./console_quickstart.md#registrazione---monitoraggio-delle-attività).

### Esempi di organizzazione

- **Esploitation**: una scheda con gli alert critici a tutta larghezza, le attività in errore e gli interventi pianificati.
- **Capacità**: una scheda che raggruppa le quote, l'occupazione dell'infrastruttura e i contatori delle risorse, con una card per prodotto se necessario.
- **Monitoraggio dei costi e delle richieste**: una scheda con lo storico del consumo su 12 mesi, gli ordini aperti e i ticket in attesa di risposta.

Questi esempi si compongono con le card disponibili per il vostro utente. Non sono modelli da importare: aggiungete le card e i loro filtri dal catalogo.

## Salvare e ritrovare la vostra disposizione

La disposizione, le schede e le impostazioni delle card sono proprie del **vostro utente e del tenant selezionato**. Vengono salvate automaticamente durante la personalizzazione. Dopo aver effettuato le vostre modifiche, cliccate su **Termina** e verificate il messaggio che conferma il salvataggio.

Una disposizione salvata può essere ritrovata con lo stesso account sullo stesso tenant da un altro browser o dispositivo. Gli altri utenti conservano la propria disposizione. Ogni tenant possiede le proprie impostazioni.

:::warning[Se il salvataggio fallisce]
Un messaggio indica che le modifiche non hanno potuto essere salvate e sono, per il momento, conservate solo in questo browser. Non sono quindi garantite su un altro dispositivo. Se la dashboard è segnalata come troppo voluminosa, rimuovete alcune card o contatori.
:::

Alla prossima apertura, la Console tenta di riprendere le modifiche conservate localmente. Se un'altra disposizione è stata salvata nel frattempo su un altro dispositivo, essa sostituisce le modifiche locali non salvate; un messaggio ve ne informa.

## Tornare alla disposizione iniziale

In modalità **Personalizza**, cliccate su **Reimposta**. Questa azione ripristina la disposizione iniziale e le sue card, in base ai vostri accessi, sostituendo le vostre schede e impostazioni personalizzate. Il pulsante **Annulla** del messaggio di conferma consente di tornare alla disposizione precedente finché questo messaggio è visualizzato.

## Comprendere uno stato vuoto o un errore

| Messaggio o situazione | Azione possibile |
| --- | --- |
| Una card non appare nel catalogo. | Verificate i prodotti attivati sul tenant e le vostre autorizzazioni presso il suo amministratore. |
| **Niente da visualizzare** in una card. | Aprite le sue impostazioni e selezionate le informazioni da presentare. |
| Nessuna attività, ordine o alert. | Verificate il periodo, lo stato e i filtri scelti. Un risultato vuoto è distinto da un errore di caricamento. |
| Alcuni dati non hanno potuto essere caricati. | Utilizzate il pulsante di nuovo tentativo della card, quando è proposto, o **Aggiorna** in alto nella pagina. |
| **La vostra dashboard è vuota**. | Cliccate su **Personalizza** per aggiungere card o reimpostare la disposizione. |

Se un errore persiste, [contattate il supporto](./console_quickstart.md#accesso-al-supporto-tecnico) specificando la card interessata e il messaggio visualizzato.
