---
title: Domande frequenti sull'IAM
---
import shivaOnboard_001 from '@site/docs/console/iam/images/shiva_onboard_001.png'

# Domande frequenti sull'IAM

Le domande comuni su account, diritti e accesso alla Console. Le procedure passo passo si trovano in [Onboarding](../onboarding.md); il riferimento completo è nei [concetti IAM](concepts.md).

<a id="tenant"></a>
<a id="création-dun-tenant"></a>
<a id="selection-dun-tenant"></a>

## Come creare o scegliere un tenant?

La creazione di un tenant avviene __in self-service__ dalla Console, senza richiesta di servizio preliminare: __'Amministrazione > Tenants'__, pulsante __'Nuovo tenant'__. Il tenant di lavoro si seleziona dal __selettore di tenant__ della barra superiore.

Vedi [Scegliere o creare un ambiente](../onboarding.md#tappa-3-scegliere-o-creare-un-ambiente).

*__Nota:__ Le risorse di un tenant sono di sua proprietà e non sono condivise con gli altri tenant.*

L'eliminazione di un tenant rimuove automaticamente i permessi assegnati su tale tenant e elimina i token di accesso personale (PAT) ad esso associati. Gli account utente e i loro permessi sugli altri tenant vengono conservati.

<a id="comptes-daccès-à-la-console"></a>
<a id="création-dun-compte-utilisateur-dans-votre-organisation"></a>

## Come aggiungere un utente?

Per invito, da __'Amministrazione > Utenti'__, pulsante __'Nuovo utente'__. Le credenziali sono globali alla vostra [organizzazione](concepts.md#organizzazioni), indipendentemente dal directory di autenticazione.

*__Nota__ : Per aggiungere un utente, è necessario possedere il diritto __'iam_write'__.*

Vedi [Invitare i collaboratori](../onboarding.md#tappa-4-invitare-i-vostri-collaboratori) e il [riferimento](concepts.md#creazione-di-un-account-utente-nella-vostra-organizzazione).

<a id="affectation-des-permissions-à-un-utilisateur"></a>

## Come aggiungere un permesso?

Per impostazione predefinita, un utente non ha alcun diritto. Dalla pagina degli utenti, aprite il menu __'Azioni'__ dell'utente e scegliete __'Modifica'__. I permessi vengono assegnati __tenant per tenant__: non esiste un'assegnazione globale a livello di organizzazione.

Vedi l'[assegnazione dei permessi in un tenant](concepts.md#assegnazione-dei-permessi-in-un-tenant).

I permessi assegnati a un utente non hanno una data di scadenza configurabile. I [PAT](../api.md#creare-una-chiave-api) hanno una data di scadenza obbligatoria e una validità massima di 12 mesi.

## Perché non posso aggiungere un permesso?

Per aggiungere un permesso, è necessario possedere il permesso __'iam_write'__ nonché il __permesso che si desidera aggiungere__.

<a id="permissions"></a>

## Quali sono i permessi disponibili per gli account utente della Console?

Vedi l'elenco dei [permessi disponibili](concepts.md#permessi-disponibili-per-gli-utenti-della-vostra-organizzazione) e la loro definizione.

## Come auditare gli accessi/permessi degli utenti?

Andate sulla pagina __'Utenti'__ e fate clic sul pulsante __'Esporta CSV'__: otterrete l'elenco degli utenti e dei loro accessi.

## Come eliminare un utente?

Nel menu __'Amministrazione'__ sulla barra verde a sinistra dello schermo, nel sottomenu __'Utenti'__, fate clic sull'icona __'Azioni'__ dell'utente target e scegliete __'Elimina'__.

L'eliminazione dell'account rimuove automaticamente i suoi permessi in tutti i tenant dell'organizzazione e elimina i suoi token di accesso personale (PAT) associati.

*__Nota__ :*

- *Non è possibile eliminare sé stessi, né eliminare un utente __'Proprietario'__.*
- *Se si tratta di un utente federato, __assicuratevi che l'utente sia stato eliminato anche dal directory di identità__.*

## Perché alcuni utenti sono grigiati?

Gli utenti grigiati sono quelli che non hanno validato il proprio account. Al momento della creazione dell'account, l'utente ha ricevuto un'email di verifica.

<img src={shivaOnboard_001} />

L'account rimane grigiato finché la verifica non è stata completata. Se il link è scaduto, utilizzate l'azione __'Riiscrizione'__: vedi la [riiscrizione di un utente](concepts.md#reiscrizione-di-un-utente).

## Come reimpostare la propria password?

È possibile reimpostare la password dalla pagina di accesso della Console facendo clic su __'Password dimenticata?'__.

## Cos'è il MFA ed è obbligatorio?

Il MFA (multi-factor authentication) è un concetto di verifica dell'identità di un utente in due fasi, chiamato __autenticazione a doppio fattore__.

L'utente deve fornire due prove di identità distinte. Nel caso della Console, l'autenticazione a doppio fattore è obbligatoria e richiede di inserire un codice monouso una volta che l'utente ha inserito la password del proprio account.

## Cos'è un Personal Access Token (PAT)?

La generazione di una chiave API, anche chiamata __Personal Access Token (PAT)__, è un modo sicuro per connettersi alle API Console senza passare da un'interfaccia grafica. Vedi la [documentazione dell'API](../api.md).

<a id="gestion-des-accès-et-authentification"></a>
<a id="autorisation-daccès-à-la-console--ip-autorisées"></a>

## Come autorizzare un nuovo indirizzo IP ad accedere alla Console?

La Console essendo ospitata su un'infrastruttura qualificata SecNumCloud, il suo accesso è limitato agli indirizzi IP pubblici autorizzati. L'elenco è quello dell'__organizzazione__: si consulta e si arricchisce da __'Amministrazione > Accessi'__, con i diritti `console_public_access_read` e `console_public_access_write`. L'eliminazione di un indirizzo avviene tramite una richiesta di supporto nella Console.

Vedi [Aggiungere un indirizzo IP](../onboarding.md#aggiungere-un-indirizzo-ip).

## Come federare l'autenticazione con il nostro annuario?

La federazione di identità si configura a livello di organizzazione: vedi i [meccanismi di autenticazione](concepts.md#meccanismi-di-autenticazione) e i [tutorial di federazione di identità](/console/iam/tutorials).

<a id="changer-la-langue-dun-utilisateur"></a>

## Come cambiare la lingua di un utente?

Nel proprio __'Profilo'__, in alto a destra dello schermo, nei __'Impostazioni utente'__. Vedi [Cambiare la lingua di un utente](concepts.md#modificare-la-lingua-di-un-utente).

<a id="abonnement-aux-notifications-thématiques"></a>

## Come ricevere le notifiche via email?

Nel profilo utente, scheda __'I miei abbonamenti'__, attivate le tematiche desiderate. Vedi l'[abbonamento alle notifiche tematiche](concepts.md#sottoscrizione-alle-notifiche-tematiche).
