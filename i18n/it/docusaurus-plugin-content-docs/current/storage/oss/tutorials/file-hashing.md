---
title: Aggiungere l'hash di un file (Checksum)
---

Il servizio di Archiviazione Oggetti di Cloud Temple supporta il controllo dell'integrità dei file tramite i metadati (checksum). Alcuni client, come `mc`, possono calcolare e associare automaticamente questo hash, mentre per altri è necessario specificarlo manualmente.

### 1. Calcolo automatico del MD5 con `mc`

Il client MinIO (`mc`) può calcolare in tempo reale un hash MD5 e associarlo all'oggetto durante l'upload. L'hash sarà successivamente visibile nel campo `ETag` dei metadati dell'oggetto.

```bash


# Calcolo del MD5 locale per verifica
❯ md5 test.txt
MD5 (test.txt) = 8b34b2754802a46e3475998dfcf76f83

# Upload del file con calcolo del MD5
❯ mc cp --md5 test.txt cloudtemple-fr1/demo-app/
...test.txt: 18 B / 18 B [================] 100.00% 111 B/s 0s

# Verification of object metadata
❯ mc stat cloudtemple-fr1/demo-app/test.txt
Name      : test.txt
Date      : 2024-06-08 10:21:31 CEST
Size      : 18 B
ETag      : 8b34b2754802a46e3475998dfcf76f83
Type      : file
Encryption: SSE-S3
Metadata  :
    Content-Type: text/plain
```

The `ETag` matches the MD5 hash of the local file.

### 2. Manual addition of a SHA-256 hash

You can also manually add a hash (for example, SHA-256) as an S3 attribute during upload.

```bash

# Calcolo SHA-256 locale

❯ shasum -a 256 test.txt
2c5165a6a9af06b197b63b924d7ebaa0448bc6aebf8d2e8e3f58ff0597f12682  test.txt

# Upload del file passando l'hash come attributo

❯ mc cp test.txt cloudtemple-fr1/demo-app/ --attr "checksum-sha256=$(shasum -a 256 test.txt | cut -f1 -d' ')"
...test.txt: 18 B / 18 B [================] 100.00% 141 B/s 0s

# Verification of metadata

❯ mc stat cloudtemple-fr1/demo-app/test.txt
Name      : test.txt
Date      : 2024-06-08 10:41:17 CEST
Size      : 18 B
ETag      : 8b34b2754802a46e3475998dfcf76f83
Type      : file
Encryption: SSE-S3
Metadata  :
    X-Amz-Meta-Checksum-Sha256: 2c5165a6a9af06b197b63b924d7ebaa0448bc6aebf8d2e8e3f58ff0597f12682
    Content-Type              : text/plain

```
The SHA-256 hash is now present in the object's custom metadata.

### 3. Errori di checksum con gli strumenti AWS recenti

Dalla versione 2.23.0, AWS CLI calcola per impostazione predefinita un checksum `CRC64NVME`, che il servizio non supporta: alcuni invii vengono quindi rifiutati con un errore `InvalidRequest`. Altri strumenti basati su un SDK AWS possono, a seconda della versione, comportarsi allo stesso modo. Le impostazioni da applicare, e le loro differenze, sono descritte in [Configurare il checksum degli strumenti AWS](./checksum-aws.md).
