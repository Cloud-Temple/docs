---
title: Configurare il CORS di un bucket S3
---

Il **CORS** (*Cross-Origin Resource Sharing*) è il meccanismo con cui un browser chiede allo storage a oggetti l'autorizzazione a chiamare un bucket da una pagina web ospitata su un altro dominio. Riguarda soltanto le richieste che portano un'intestazione `Origin`: quelle emesse da un browser, o da un proxy che inoltra tale intestazione. Gli accessi tramite SDK, CLI, strumento di backup o script, senza intestazione `Origin`, non sono mai soggetti al CORS.

Questa pagina descrive la configurazione CORS che Cloud Temple applica ai vostri bucket, cosa succede quando una richiesta viene rifiutata, e come gestire questa configurazione in autonomia.

## Perché il CORS è necessario

Quando inviate o scaricate un file dalla Console Cloud Temple, il vostro browser chiama **direttamente** il bucket, con un URL pre-firmato generato dalla Console. Lo storage a oggetti vede quindi una richiesta proveniente dall'origine `https://VOSTRO_TENANT.shiva.cloud-temple.com`, e il browser esige che il bucket la autorizzi esplicitamente: è il ruolo della configurazione CORS.

Lo stesso vale per qualsiasi applicazione web che chiami un bucket dal browser dei suoi utenti: l'origine di tale applicazione deve essere accettata dalla configurazione CORS del bucket.

:::caution[Bucket Private e Custom]
Su un bucket **Private** o **Custom**, la configurazione CORS non basta: la richiesta parte dal browser dell'utente, quindi dall'**indirizzo IP pubblico di uscita** della sua postazione (NAT, proxy o VPN compresi). Questo indirizzo deve figurare anche tra gli indirizzi autorizzati del bucket. Vedere [Gestire l'accesso al mio bucket](./bucket-access.md).
:::

## Configurazione applicata da Cloud Temple

Alla creazione di un bucket, Cloud Temple vi applica una configurazione CORS composta da due regole, in questo ordine:

| Regola | Origini autorizzate | Metodi | Intestazioni autorizzate | Intestazioni esposte | Durata della cache del preflight |
|---|---|---|---|---|---|
| Console Cloud Temple | `https://*.shiva.cloud-temple.com` | `GET`, `HEAD`, `PUT` | `*` | `ETag` | 3000 s |
| Tutte le origini | `*` | `GET`, `HEAD`, `PUT`, `POST`, `DELETE` | `*` | `ETag` | 3000 s |

- La **prima regola** autorizza l'invio e il download di file dalla Console Cloud Temple.
- La **seconda regola** fa sì che una richiesta con intestazione `Origin` ottenga lo stesso risultato di una richiesta senza. Senza di essa, il servizio rifiuterebbe qualsiasi richiesta la cui origine non sia quella della Console (vedere [Capire i rifiuti](#capire-i-rifiuti)).

I bucket creati prima dell'introduzione di questa configurazione sono stati aggiornati da Cloud Temple, senza alcuna azione da parte vostra:

- un bucket senza configurazione CORS ha ricevuto le due regole sopra indicate;
- un bucket che portava già una configurazione CORS definita da voi ha conservato le vostre regole così com'erano; la regola *Console Cloud Temple* è stata aggiunta dopo di esse, senza la regola *Tutte le origini*, poiché avevate scelto le vostre origini;
- un bucket la cui configurazione conteneva già la regola *Console Cloud Temple* non è stato modificato.

:::info[Una configurazione scritta una sola volta]
Cloud Temple scrive questa configurazione alla creazione del bucket e non la riscrive in seguito. Se la modificate o la eliminate con i vostri strumenti, la vostra configurazione fa fede: il servizio non la ripristina.
:::

## Capire i rifiuti

Il comportamento dello storage a oggetti dipende dalla presenza di una configurazione CORS sul bucket:

- **Bucket senza configurazione CORS**: l'intestazione `Origin` viene ignorata. Le richieste firmate o pre-firmate non vengono rifiutate per un motivo CORS, qualunque sia la loro origine, ma nessuna intestazione CORS viene restituita e ogni richiesta di **preflight** (`OPTIONS`) viene rifiutata. Un browser non può quindi né inviare né leggere un file.
- **Bucket con una configurazione CORS**: ogni richiesta che porta un'intestazione `Origin` deve corrispondere a una regola, per origine e metodo. Altrimenti viene rifiutata, **anche se correttamente firmata o pre-firmata**. Una richiesta senza intestazione `Origin` non viene mai rifiutata per un motivo CORS; la firma, gli indirizzi IP autorizzati e i diritti dell'account continuano ad applicarsi.

I sintomi più comuni:

| Sintomo | Causa | Azione |
|---|---|---|
| `403 InvalidCorsRequest` sulla richiesta `OPTIONS` (preflight) | Nessuna configurazione CORS, oppure nessuna regola copre l'origine, il metodo e le intestazioni richiesti | Aggiungere una regola che copra l'origine dell'applicazione (vedere sotto) |
| `403 InvalidCorsRequest` su una richiesta `GET`, `PUT`… con intestazione `Origin`, mentre la stessa richiesta senza `Origin` risponde `200` | Esiste una configurazione CORS, ma nessuna regola copre questa origine o questo metodo | Aggiungere l'origine a una regola, oppure ripristinare la regola *Tutte le origini* |
| `403` con il codice `AccessDenied` | Non è un rifiuto CORS: indirizzo IP non autorizzato o diritti insufficienti | Vedere [Gestire l'accesso al mio bucket](./bucket-access.md) e le [Domande frequenti](../faq.md) |
| Nella Console Cloud Temple, l'invio di un file fallisce con un errore di rete (*Network Error*) | La configurazione CORS del bucket non accetta più la Console, oppure l'indirizzo IP della postazione non è autorizzato su un bucket Private o Custom | Ripristinare la regola *Console Cloud Temple*, oppure autorizzare l'indirizzo IP della postazione |

:::tip[Diagnosticare con curl]
Ripetete la richiesta del browser con e senza intestazione `Origin`. Se viene rifiutata solo la richiesta con `Origin`, il problema è effettivamente legato al CORS.

```bash
# Preflight come lo emette un browser prima di un invio (PUT)
curl -s -o /dev/null -w '%{http_code}\n' -X OPTIONS \
  'https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com/VOSTRO_BUCKET/file.txt' \
  -H 'Origin: https://app.esempio.com' \
  -H 'Access-Control-Request-Method: PUT' \
  -H 'Access-Control-Request-Headers: content-type'

# Stesso URL pre-firmato, con e poi senza Origin
curl -s -o /dev/null -w '%{http_code}\n' -H 'Origin: https://app.esempio.com' 'URL_PREFIRMATO'
curl -s -o /dev/null -w '%{http_code}\n' 'URL_PREFIRMATO'
```
:::

## Gestire la configurazione CORS in autonomia

La configurazione CORS di un bucket si legge, si scrive e si elimina con i comandi S3 standard, da un account di archiviazione con il ruolo **maintainer** sul bucket.

:::danger[Attenzione]
La scrittura di una configurazione CORS **sostituisce l'intera** configurazione esistente: non aggiunge una regola. Leggete sempre la configurazione in vigore prima di scriverla, e riprendete le regole che volete conservare. Se la regola *Console Cloud Temple* scompare, l'invio e il download di file dalla Console smettono di funzionare su quel bucket.
:::

### Leggere la configurazione

```bash
aws s3api get-bucket-cors --bucket VOSTRO_BUCKET \
  --endpoint-url https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com
```

Un bucket senza configurazione risponde con l'errore `NoSuchCORSConfiguration`.

### Scrivere una configurazione

Create un file `cors.json`. L'esempio seguente riproduce la configurazione applicata da Cloud Temple:

```json
{
  "CORSRules": [
    {
      "AllowedOrigins": ["https://*.shiva.cloud-temple.com"],
      "AllowedMethods": ["GET", "HEAD", "PUT"],
      "AllowedHeaders": ["*"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    },
    {
      "AllowedOrigins": ["*"],
      "AllowedMethods": ["GET", "HEAD", "PUT", "POST", "DELETE"],
      "AllowedHeaders": ["*"],
      "ExposeHeaders": ["ETag"],
      "MaxAgeSeconds": 3000
    }
  ]
}
```

Poi applicatelo:

```bash
aws s3api put-bucket-cors --bucket VOSTRO_BUCKET --cors-configuration file://cors.json \
  --endpoint-url https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com
```

Per **limitare le origini** autorizzate ai soli vostri domini, sostituite `*` nella seconda regola con l'elenco delle vostre origini, ad esempio `"AllowedOrigins": ["https://app.esempio.com"]`. Tenete presente che qualsiasi richiesta con un altro `Origin` verrà allora rifiutata, compresi i download di font o immagini avviati da un browser da un sito di terzi.

:::info[Intestazione restituita]
Per una regola la cui origine è `*`, il servizio restituisce in `Access-Control-Allow-Origin` l'origine del chiamante, e non `*`.
:::

### Eliminare la configurazione

```bash
aws s3api delete-bucket-cors --bucket VOSTRO_BUCKET \
  --endpoint-url https://VOSTRO_NAMESPACE.s3.fr1.cloud-temple.com
```

Il bucket torna allo stato *senza configurazione CORS* descritto sopra: le richieste con `Origin` vengono di nuovo accettate, ma ogni preflight viene rifiutato, e l'invio di file dalla Console Cloud Temple non funziona più.
