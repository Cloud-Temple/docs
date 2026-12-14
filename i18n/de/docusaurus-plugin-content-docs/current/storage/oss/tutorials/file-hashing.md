---
title: Add File HASH (Checksum)
---

The Cloud Temple Object Storage service supports file integrity verification via metadata (checksums). Some clients, such as `mc`, can automatically calculate and attach this hash, while for others, it must be specified manually.

### 1. Automatic calculation of MD5 with `mc`

The MinIO client (`mc`) can compute an MD5 hash on the fly and attach it to the object during upload. The hash is then visible in the `ETag` field of the object's metadata.

```bash


# Local MD5 calculation for verification
❯ md5 test.txt
MD5 (test.txt) = 8b34b2754802a46e3475998dfcf76f83

# File upload with MD5 calculation
❯ mc cp --md5 test.txt cloudtemple-fr1/demo-app/
...test.txt: 18 B / 18 B [================] 100.00% 111 B/s 0s

# Verification der Objekt-Metadaten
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

Der `ETag` entspricht tatsächlich dem MD5-Hash der lokalen Datei.

### 2. Manual addition of a SHA-256 hash

You can also manually add a hash (for example, SHA-256) as an S3 attribute during upload.

```bash

# Local calculation of SHA-256

❯ shasum -a 256 test.txt
2c5165a6a9af06b197b63b924d7ebaa0448bc6aebf8d2e8e3f58ff0597f12682  test.txt

# Upload file passing hash as attribute

❯ mc cp test.txt cloudtemple-fr1/demo-app/ --attr "checksum-sha256=$(shasum -a 256 test.txt | cut -f1 -d' ')"
...test.txt: 18 B / 18 B [================] 100.00% 141 B/s 0s

# Metadata verification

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

### 3. Prüfsummenfehler mit aktuellen AWS-Tools

Seit Version 2.23.0 berechnet AWS CLI standardmäßig eine `CRC64NVME`-Prüfsumme, die der Dienst nicht unterstützt: Manche Uploads werden dann mit einem Fehler `InvalidRequest` abgelehnt. Andere Tools, die auf einem AWS-SDK basieren, können sich je nach Version ebenso verhalten. Die anzuwendenden Einstellungen und ihre Unterschiede sind unter [Prüfsummen der AWS-Tools konfigurieren](./checksum-aws.md) beschrieben.
