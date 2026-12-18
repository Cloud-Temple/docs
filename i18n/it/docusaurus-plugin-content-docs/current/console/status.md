---
title: Operazioni pianificate e gestione degli incidenti
---
import shivaInterventionMenu01 from '@site/docs/console/images/shiva_intervention_menu01.png'
import shivaInterventionMenu03 from '@site/docs/console/images/shiva_intervention_menu03.png'
import shivaInterventionMenu04 from '@site/docs/console/images/shiva_intervention_menu04.png'
import shivaInterventionMenu05 from '@site/docs/console/images/shiva_intervention_menu05.png'
import consoleIncidentsAcces from '@site/docs/console/images/console_incidents_acces.jpg'
import shivaIncident_002 from '@site/docs/console/images/shiva_incident_002.png'
import shivaIncident_003 from '@site/docs/console/images/shiva_incident_003.png'
import shivaIncident_004 from '@site/docs/console/images/shiva_incident_004.png'
import shivaIncident_005 from '@site/docs/console/images/shiva_incident_005.png'
import shivaIncident_006 from '@site/docs/console/images/shiva_incident_006.png'

Come ogni piattaforma di infrastruttura Cloud, la piattaforma Cloud Temple è soggetta a lavori e manutenzione hardware e software su base regolare.

## Accesso alle operazioni e agli incidenti in corso

L'icona di monitoraggio delle operazioni consente di visualizzare le operazioni pianificate sull'infrastruttura Cloud Temple nonché gli incidenti aperti sul tenant. Questa icona è accessibile nella barra delle icone in alto a sinistra dello schermo e ha la forma di un'icona __'Strumenti'__

<img src={shivaInterventionMenu01} />

Questa icona ha lo scopo di fornire una visibilità sulle interventi pianificati, in corso e terminati e/o sugli incidenti sul tenant.

Quando sono in corso interventi e/o incidenti, un numero appare sull'icona.

Cliccando su visualizzazione rapida, è possibile trovare gli interventi in corso. È inoltre possibile cliccare su __'Tutti gli interventi'__ o __'Tutti gli incidenti e i report del tenant'__ per visualizzare maggiori dettagli.

<img src={shivaInterventionMenu03} />

## Monitoraggio degli interventi pianificati

La pagina Interventi è composta da due schede. La prima scheda consente di visualizzare gli interventi previsti per i prossimi 60 giorni e gli interventi in corso.

<img src={shivaInterventionMenu04} />

Gli interventi terminati, invece, sono visibili nella seconda scheda 'Terminato'. Gli interventi terminati sono conservati e accessibili per 60 giorni nel passato, consentendo un monitoraggio completo della cronologia delle operazioni di manutenzione.

<img src={shivaInterventionMenu05} />

L'accesso a queste informazioni richiede per il profilo dell'utente il permesso '__intervention_read__'.

## Gestione degli incidenti

Si distinguono due tipi di incidenti: gli incidenti globali, che interessano l'intero sistema, e gli incidenti specifici di un perimetro cliente, che interessano esclusivamente le risorse o i servizi associati a un particolare cliente.

### Incidenti globali

Il recupero delle informazioni relative agli incidenti globali non richiede alcun permesso particolare. Un banner rosso viene visualizzato fin dal collegamento alla console per avvisare della presenza di un incidente globale in fase di risoluzione. L'utente ha la possibilità di nascondere temporaneamente questo banner durante la propria sessione, ma esso riapparirà a ogni nuovo collegamento o durante un aggiornamento della pagina, finché l'incidente non viene risolto.

L'icona di allerta nel banner superiore consente di accedere alle informazioni sugli incidenti globali.

<img src={consoleIncidentsAcces} alt="Icône d'alerte des incidents globaux dans le bandeau supérieur" />

Un pulsante __'Maggiori informazioni'__ reindirizza alla pagina pubblica di monitoraggio degli incidenti, consentendo di accedere a informazioni aggiuntive sull'incidente in corso:

<img src={shivaIncident_002} />

È possibile ottenere i report degli incidenti globali. L'accesso a questi report richiede il permesso specifico '__incident_management__'. I report degli incidenti globali sono archiviati e accessibili per 60 giorni dopo la loro risoluzione, garantendo una tracciabilità completa degli eventi di sistema.

Ecco un esempio della scheda che visualizza questi report:

<img src={shivaIncident_003} />

### Incidenti su un perimetro committente

La visibilità degli incidenti specifici di un perimetro cliente richiede il permesso __incident_read__. Questi incidenti sono rappresentati da un'icona dedicata, accompagnata da un badge rosso che indica il numero di incidenti in corso.

L'icona è cliccabile, consentendo di elencare i ticket associati agli incidenti. Ogni ticket include un link ai dettagli dell'incidente, offrendo la possibilità di monitorare l'avanzamento della loro risoluzione. Gli incidenti risolti e i relativi resoconti (CR) restano consultabili per 60 giorni, consentendo un'analisi retrospettiva e un monitoraggio delle azioni correttive adottate.

<img src={shivaIncident_004} />

Per consultare i dettagli di un incidente, è necessario essere l'autore del ticket di incidente o disporre del permesso __support_management__.

### Gestione delle notifiche

Al fine di informare rapidamente gli utenti in caso di nuovo incidente, è stato implementato un sistema di notifiche via e-mail. Dal proprio profilo utente, una scheda intitolata '*I miei abbonamenti*' consente agli utenti di abbonarsi alle notifiche per entrambi i tipi di incidenti. In questo modo, riceveranno un e-mail in un tempo molto breve al momento della dichiarazione o della risoluzione di un incidente.

<img src={shivaIncident_005} />

L'oggetto dell'e-mail indicherà il tipo di incidente e, nel caso di un incidente legato a un perimetro, il nome del perimetro interessato. La notifica conterrà inoltre un link che consente di accedere direttamente ai dettagli dell'incidente:

<img src={shivaIncident_006} />
