---
title: Allowing the Console and VM Instances to access a bucket
---

A **Private** or **Custom** bucket only accepts requests coming from its allowed IP addresses. Some Cloud Temple services access your buckets from their own addresses: they are therefore denied until you allow them. This authorization is a **consent** that you give bucket by bucket and service by service, and that you can withdraw at any time.

This page describes what each consent opens, how to give or withdraw it from the Console or through the API, and how to recognize it in the list of allowed addresses of a bucket.

## Services concerned

| Service | Why it accesses the bucket | What the consent opens |
|---|---|---|
| **Cloud Temple Console** | From the Console, browse the files and folders of the bucket, display their versions and the incomplete uploads | The egress addresses of the Console are added to the allowed addresses of the bucket |
| **VM Instances** | [Import a disk](../../../public_cloud/vm_instances/tutorials/import_disks.md) from a file in the bucket | The egress addresses of VM Instances are added to the allowed addresses, and VM Instances can **read** the objects of the bucket, read-only, with a dedicated service account |

VM Instances only reads your objects from its own egress addresses, whatever the access type of the bucket. Its service account does not appear among your storage accounts, and it can only read the objects of the buckets that allowed it.

:::caution[Uploading and downloading files from the Console]
The Console consent is not enough to upload or download files: your browser then transfers the data directly with the bucket, from the **public egress IP address** of your workstation. On a Private or Custom bucket, this address must also be allowed. See [Manage access to my bucket](./bucket-access.md) and [Configuring CORS on an S3 bucket](./cors.md).
:::

## Consent rules

- **Per bucket and per service**: allowing the Console on a bucket allows neither VM Instances, nor the Console on another bucket.
- **The access type does not change**: giving or withdrawing a consent never changes the type of the bucket (Public, Private or Custom).
- **The addresses are managed by Cloud Temple**: when Cloud Temple changes the egress addresses of a service, it updates the buckets that allowed it, with no action on your side. These addresses are never stored as your own entries.
- **Revocable at any time**: withdrawing removes the addresses of the service and, for VM Instances, its read right. Your own addresses stay as they are.
- **Traced**: every change that grants or withdraws a consent is recorded in the activity of the change.

Depending on the access type of the bucket:

| Access type | Cloud Temple Console | VM Instances |
|---|---|---|
| **Private** | Consent possible | Consent possible |
| **Custom** | Consent possible | Consent possible |
| **Public** | Not applicable: the bucket is not filtered by address | Consent possible (see below) |

:::info[Why a VM Instances consent on a Public bucket]
The Public type removes the IP address filtering, but on its own grants no read right on the objects. On a Public bucket, the Console needs no authorization: only the address filtering was blocking it. VM Instances, on the other hand, reads your objects with its own service account, which has no right until you allow it: whatever the access type, the consent is what gives it this read right.
:::

Changing the access type of a bucket has the following effects on the consents:

- **Private ↔ Custom**: the consents are kept.
- **To Public**: the Console consent is withdrawn; the VM Instances consent is kept, and its addresses come back if the bucket returns to Private or Custom.
- **To Private**: your own entries (addresses and descriptions) are replaced by the public IP addresses of your tenant; the consents are kept.

## From the Cloud Temple Console

When a Console feature needs an access that the bucket denies, the Console displays a message offering to allow the service concerned: the Cloud Temple Console to browse the files, VM Instances to import a disk. Once accepted, the access is effective within a few moments.

To view or withdraw a consent, open the **Bucket settings** tab of the bucket, **Cloud Temple access** section. In the list of allowed addresses of a Custom bucket, the addresses managed by Cloud Temple are grouped separately: deleting those of a service withdraws the consent given to that service.

Only a user with the `object-storage_write` permission can grant or withdraw a consent.

## Through the API

The examples use an access token obtained as described in the [Console API documentation](../../../console/api.md).

### Consent fields

Two boolean fields carry the consent, on the creation of a bucket (`POST /v1/buckets`) and on the update of its access (`PUT /v1/buckets/{bucket}/whitelist`):

| Field | Service | Accepted access types |
|---|---|---|
| `consoleAccess` | Cloud Temple Console | `private`, `custom` |
| `vmiAccess` | VM Instances | `private`, `custom`, `public` |

`true` grants the consent, `false` withdraws it. The `accessType` field is mandatory on the update: send back the current type of the bucket to keep it unchanged.

### Creating a bucket with a consent

```bash
curl -s -X POST 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"name": "my-bucket", "accessType": "private", "consoleAccess": true, "vmiAccess": true}'
```

On a `custom` bucket created with a consent but without `ipWhiteList`, your own entries are the public IP prefixes of your tenant.

### Granting or withdrawing a consent

Grant the Console access to a Custom bucket, without changing your own addresses:

```bash
curl -s -X PUT 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets/my-bucket/whitelist' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"accessType": "custom", "consoleAccess": true}'
```

Withdraw the VM Instances access to a Private bucket:

```bash
curl -s -X PUT 'https://shiva.cloud-temple.com/api/storage/object/v1/buckets/my-bucket/whitelist' \
  -H "Authorization: Bearer ${ACCESS_TOKEN}" \
  -H 'Content-Type: application/json' \
  -d '{"accessType": "private", "vmiAccess": false}'
```

For both requests, the `201` response returns in the `Location` header the identifier of the activity that tracks the change.

### What decides a consent

On `PUT /v1/buckets/{bucket}/whitelist`, the consent of each service is decided in this order:

1. **The field sent** (`consoleAccess`, `vmiAccess`): `true` grants, `false` withdraws.
2. **Otherwise, the list sent** (`ipWhiteList`, Custom bucket): the consent is granted if the list contains an address of the service, withdrawn otherwise.
3. **Otherwise, the consent already recorded** is kept.

:::caution[Replacing the list of a Custom bucket]
`ipWhiteList` replaces the whole list. If you send it without `consoleAccess` or `vmiAccess`, and without the addresses of an allowed service, the consent of that service is **withdrawn**. To change your addresses without touching the consents, send the `consoleAccess` and `vmiAccess` fields with their current value, or send back the complete list read with `GET /v1/buckets/{bucket}/whitelist?includeDescriptions=true`.
:::

If a Custom bucket already contained the addresses of a Cloud Temple service before consent existed, this access is considered allowed and is kept.

### Reading the consent state

`GET /v1/buckets/{bucket}` returns the `consoleAccess` and `vmiAccess` fields of the bucket.

`GET /v1/buckets/{bucket}/whitelist?includeDescriptions=true` returns each allowed address with its origin in the `source` field:

| `source` | Origin |
|---|---|
| `client` | On a Custom bucket, an address you added; on a Private bucket, a public IP address of your tenant |
| `client-vpc` | A public IP address of one of your VPCs (internet gateway or floating IP) |
| `cloudtemple-console` | An egress address of the Cloud Temple Console, present with your consent |
| `cloudtemple-vmi` | An egress address of VM Instances, present with your consent |

Without the `includeDescriptions=true` parameter, the response of this same endpoint is a plain array of addresses, without origin: the Cloud Temple addresses are included too.

## With Terraform

The Cloud Temple Terraform provider does not manage consent. The rules above apply to the requests it sends: when it updates the `whitelist` list of a Custom bucket, a consent is withdrawn if the list does not contain the addresses of the service. To keep it, add to `whitelist` the `cidr` values that the API returns with the `cloudtemple-console` or `cloudtemple-vmi` source.
