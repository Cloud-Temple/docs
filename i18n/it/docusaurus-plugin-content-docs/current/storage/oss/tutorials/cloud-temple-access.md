---
title: Autorizzare l'accesso della Console e di VM Instances a un bucket
---

Un bucket **Private** o **Custom** accetta solo le richieste provenienti dai suoi indirizzi IP autorizzati. Alcuni servizi Cloud Temple accedono ai vostri bucket dai propri indirizzi: vengono quindi rifiutati finché non li avete autorizzati. Questa autorizzazione è un **consenso** che date bucket per bucket e servizio per servizio, e che potete revocare in qualsiasi momento.

Questa pagina descrive cosa apre ciascun consenso, come darlo o revocarlo dalla Console o tramite l'API, e come riconoscerlo nell'elenco degli indirizzi autorizzati di un bucket.

## Servizi interessati

| Servizio | Perché accede al bucket | Cosa apre il consenso |
|---|---|---|
| **Console Cloud Temple** | Dalla Console, sfogliare i file e le cartelle del bucket, visualizzarne le versioni e i caricamenti incompleti | Gli indirizzi di uscita della Console vengono aggiunti agli indirizzi autorizzati del bucket |
| **VM Instances** | [Importare un disco](../../../public_cloud/vm_instances/tutorials/import_disks.md) da un file del bucket | Gli indirizzi di uscita di VM Instances vengono aggiunti agli indirizzi autorizzati, e VM Instances può **leggere** gli oggetti del bucket, in sola lettura, con un account di servizio dedicato |

VM Instances legge i vostri oggetti solo dai propri indirizzi di uscita, qualunque sia il tipo di accesso del bucket. Il suo account di servizio non compare tra i vostri account di archiviazione, e può solo leggere gli oggetti dei bucket che lo hanno autorizzato.

:::caution[Caricamento e download di file dalla Console]
Il consenso della Console non basta per caricare o scaricare file: il browser trasferisce allora i dati direttamente con il bucket, dall'**indirizzo IP pubblico di uscita** della vostra postazione. Su un bucket Private o Custom, anche questo indirizzo deve essere autorizzato. Vedere [Gestire l'accesso al mio bucket](./bucket-access.md) e [Configurare il CORS di un bucket S3](./cors.md).
:::

## Regole del consenso

- **Per bucket e per servizio**: autorizzare la Console su un bucket non autorizza né VM Instances, né la Console su un altro bucket.
- **Il tipo di accesso non cambia**: dare o revocare un consenso non modifica mai il tipo del bucket (Public, Private o Custom).
- **Gli indirizzi sono gestiti da Cloud Temple**: quando Cloud Temple cambia gli indirizzi di uscita di un servizio, aggiorna i bucket che lo hanno autorizzato, senza alcuna azione da parte vostra. Questi indirizzi non vengono mai registrati come vostre voci.
- **Revocabile in qualsiasi momento**: la revoca rimuove gli indirizzi del servizio e, per VM Instances, il suo diritto di lettura. I vostri indirizzi restano invariati.
- **Tracciato**: ogni modifica che concede o revoca un consenso viene registrata nell'attività della modifica.

In base al tipo di accesso del bucket:

| Tipo di accesso | Console Cloud Temple | VM Instances |
|---|---|---|
| **Private** | Consenso possibile | Consenso possibile |
| **Custom** | Consenso possibile | Consenso possibile |
| **Public** | Non applicabile: il bucket non è filtrato per indirizzo | Consenso possibile (vedere sotto) |

:::info[Perché un consenso VM Instances su un bucket Public]
Il tipo Public rimuove il filtraggio per indirizzo IP, ma da solo non concede alcun diritto di lettura sugli oggetti. Su un bucket Public, la Console non ha bisogno di alcuna autorizzazione: era bloccata solo dal filtraggio per indirizzo. VM Instances, invece, legge i vostri oggetti con il proprio account di servizio, che non ha alcun diritto finché non lo avete autorizzato: qualunque sia il tipo di accesso, è il consenso a dargli questo diritto di lettura.
:::

Cambiare il tipo di accesso di un bucket ha i seguenti effetti sui consensi:

- **Private ↔ Custom**: i consensi vengono mantenuti.
- **Verso Public**: il consenso della Console viene revocato; il consenso di VM Instances viene mantenuto, e i suoi indirizzi tornano se il bucket ritorna Private o Custom.
- **Verso Private**: le vostre voci (indirizzi e descrizioni) vengono sostituite dagli indirizzi IP pubblici del vostro tenant; i consensi vengono mantenuti.

## Dalla Console Cloud Temple

Quando una funzione della Console ha bisogno di un accesso che il bucket rifiuta, la Console mostra un messaggio che propone di autorizzare il servizio interessato: la Console Cloud Temple per sfogliare i file, VM Instances per importare un disco. Dopo l'accettazione, l'accesso è effettivo in pochi istanti.

Per visualizzare o revocare un consenso, aprite la scheda **Bucket settings** del bucket, sezione **Cloud Temple access**. Nell'elenco degli indirizzi autorizzati di un bucket Custom, gli indirizzi gestiti da Cloud Temple sono raggruppati a parte: eliminare quelli di un servizio revoca il consenso dato a quel servizio.

Solo un utente con il permesso `object-storage_write` può concedere o revocare un consenso.

## Tramite l'API

Gli esempi utilizzano un token di accesso ottenuto come descritto nella [documentazione dell'API della Console](../../../console/api.md).

### Campi del consenso

Due campi booleani portano il consenso, alla creazione di un bucket (`POST /v1/buckets`) e all'aggiornamento dei suoi accessi (`PUT /v1/buckets/{bucket}/whitelist`):

| Campo | Servizio | Tipi di accesso accettati |
|---|---|---|
| `consoleAccess` | Console Cloud Temple | `private`, `custom` |
| `vmiAccess` | VM Instances | `private`, `custom`, `public` |

`true` concede il consenso, `false` lo revoca. Il campo `accessType` è obbligatorio nell'aggiornamento: inviate di nuovo il tipo attuale del bucket per non cambiarlo.

### Creare un bucket con un consenso

```bash
curl -s -X POST 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"name": "my-bucket", "accessType": "private", "consoleAccess": true, "vmiAccess": true}'
```

Su un bucket `custom` creato con un consenso ma senza `ipWhiteList`, le vostre voci sono i prefissi IP pubblici del vostro tenant.

### Concedere o revocare un consenso

Concedere l'accesso della Console a un bucket Custom, senza modificare i vostri indirizzi:

```bash
curl -s -X PUT 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets/my-bucket/whitelist' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"accessType": "custom", "consoleAccess": true}'
```

Revocare l'accesso di VM Instances a un bucket Private:

```bash
curl -s -X PUT 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets/my-bucket/whitelist' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"accessType": "private", "vmiAccess": false}'
```

Per queste due richieste, la risposta `201` restituisce nell'intestazione `Location` l'identificativo dell'attività che segue la modifica.

### Cosa decide un consenso

Su `PUT /v1/buckets/{bucket}/whitelist`, il consenso di ciascun servizio viene deciso in questo ordine:

1. **Il campo inviato** (`consoleAccess`, `vmiAccess`): `true` concede, `false` revoca.
2. **Altrimenti, l'elenco inviato** (`ipWhiteList`, bucket Custom): il consenso viene concesso se l'elenco contiene un indirizzo del servizio, revocato altrimenti.
3. **Altrimenti, il consenso già registrato** viene mantenuto.

:::caution[Sostituire l'elenco di un bucket Custom]
`ipWhiteList` sostituisce l'intero elenco. Se lo inviate senza `consoleAccess` né `vmiAccess`, e senza gli indirizzi di un servizio autorizzato, il consenso di quel servizio viene **revocato**. Per modificare i vostri indirizzi senza toccare i consensi, inviate i campi `consoleAccess` e `vmiAccess` con il loro valore attuale, oppure inviate di nuovo l'elenco completo letto con `GET /v1/buckets/{bucket}/whitelist?includeDescriptions=true`.
:::

Se un bucket Custom conteneva già gli indirizzi di un servizio Cloud Temple prima dell'esistenza del consenso, questo accesso è considerato autorizzato e viene mantenuto.

### Leggere lo stato dei consensi

`GET /v1/buckets/{bucket}` restituisce i campi `consoleAccess` e `vmiAccess` del bucket.

`GET /v1/buckets/{bucket}/whitelist?includeDescriptions=true` restituisce ogni indirizzo autorizzato con la sua provenienza nel campo `source`:

| `source` | Provenienza |
|---|---|
| `client` | Su un bucket Custom, un indirizzo che avete aggiunto; su un bucket Private, un indirizzo IP pubblico del vostro tenant |
| `client-vpc` | Un indirizzo IP pubblico di uno dei vostri VPC (gateway internet o IP flottante) |
| `cloudtemple-console` | Un indirizzo di uscita della Console Cloud Temple, presente con il vostro consenso |
| `cloudtemple-vmi` | Un indirizzo di uscita di VM Instances, presente con il vostro consenso |

Senza il parametro `includeDescriptions=true`, la risposta di questo stesso endpoint è un semplice array di indirizzi, senza provenienza: anche gli indirizzi di Cloud Temple vi compaiono.

## Con Terraform

Il provider Terraform di Cloud Temple non gestisce il consenso. Le regole sopra si applicano alle richieste che invia: quando aggiorna l'elenco `whitelist` di un bucket Custom, un consenso viene revocato se l'elenco non contiene gli indirizzi del servizio. Per mantenerlo, aggiungete a `whitelist` i valori `cidr` che l'API restituisce con la sorgente `cloudtemple-console` o `cloudtemple-vmi`.
