---
title: Concepts
sidebar_position: 2
---

<a id="concepts-du-stockage-objet-oss"></a>

## Overview

**Object Storage** is a distributed, scalable, and cost-effective storage service for unstructured data. Compatible with the S3 protocol, it automatically replicates data across three availability zones and does not charge for outbound transfers. It is suitable for archiving, backup, and application data storage in a sovereign environment.

### Target audiences and use cases

- **Application developers**: storage for cloud-native applications and microservices.
- **DevOps teams**: backup and archiving of critical data.
- **Large-scale data**: cost-effective management of large volumes.
- **Rich content**: images, videos, and documents.
- **Public sector**: long-term archiving compliant with sovereignty requirements.

## Benefits

| Benefit                  | Description                                                                          |
|---------------------------|--------------------------------------------------------------------------------------|
| Scalability               | The horizontal architecture adapts to the growth of your data.                       |
| Durability and redundancy | Data is automatically distributed across three availability zones.                   |
| No egress fees            | Outbound transfer of your data is free.                                              |
| S3 compatibility          | Existing S3 tools and SDKs work without any adaptation.                              |

## Features

| Feature                  | Description                                                                 |
|--------------------------|-----------------------------------------------------------------------------|
| S3-compatible API        | Access via the S3 API, 97% compatible with AWS S3.                          |
| Bucket type              | A single type: "Performance".                                               |
| 3-zone replication       | Automatic redundancy across three availability zones.                        |
| Erasure Coding           | EC 12+4 protection.                                                          |
| Encryption at rest       | Server-side encryption, enabled at the *namespace* level.                    |
| Pre-signed requests      | Secure temporary URLs.                                                       |
| Network access modes     | Control of bucket network exposure (public, private, custom).                |
| Universal clients        | AWS-CLI, S3CMD, minio-CLI, MC CLI.                                           |

### Key components

- **Objects**: the fundamental data stored in the service. An object consists of data (the file itself) and metadata (descriptive information about the object).
- **Buckets (containers)**: objects are organized into buckets. A bucket is a container for objects, and its name must be unique within the service.
- **Keys**: each object in a bucket is uniquely identified by a key (a file name).
- **Endpoints**: the regional URLs you use to access the service API.

### Endpoints and addressing styles

The endpoint of an account is the URL of its *namespace*: `https://YOUR_NAMESPACE.s3.fr1.cloud-temple.com`. The `fr1` region is the only one available. A bucket can be addressed in two ways:

| Style | URL format |
|---|---|
| *Path-style* | `https://YOUR_NAMESPACE.s3.fr1.cloud-temple.com/YOUR_BUCKET/object` |
| *Virtual-hosted* (*host-style*) | `https://YOUR_BUCKET.YOUR_NAMESPACE.s3.fr1.cloud-temple.com/object` |

- The region is the one in the URL. The region parameter of AWS tools (`region`, `region_name`) has no effect on the service: any value is accepted, including `us-east-1`, the default value of many tools.
  The service accepts all values in the same way; only the behavior of some tools changes:
  - with `us-east-1`, Boto3 generates pre-signed URLs with SigV2 signing (SigV4 with other values); pre-signed URLs for bucket operations, such as listing, are then rejected (`SignatureDoesNotMatch`). To generate pre-signed URLs, force SigV4 with `Config(signature_version="s3v4")`;
  - when creating a bucket, AWS CLI sends the region (`LocationConstraint`) except with `us-east-1`; the bucket is created in either case.
- In your tools (AWS CLI, SDKs, Rclone, Restic, etc.), always specify the *namespace* URL, without the bucket name: with an endpoint that contains the bucket, requests fail (`NoSuchKey`).
- With this endpoint, AWS CLI and Boto3 use *path-style* by default. To switch to *virtual-hosted*, add `addressing_style = virtual` under `s3 =` in the profile in `~/.aws/config`, or `Config(s3={"addressing_style": "virtual"})` in Boto3.
- *Virtual-hosted* requires a DNS-compatible bucket name; otherwise, only *path-style* is possible. The Console shows whether the TLS certificate of your *namespace* for *virtual-hosted* is available.

<a id="architecture-technique"></a>

## Architecture

The service is built on a distributed architecture that ensures high data durability and high availability. Objects are stored redundantly across multiple storage nodes, distributed over three availability zones.

- **Erasure Coding EC 12+4**: data is divided into 12 segments and supplemented by 4 parity segments.
- **Distribution**: segments are distributed across different nodes and racks.
- **Network**: high-performance network, up to 100 Gb/s.

Access to the service is provided through a standard RESTful API, compatible with the S3 protocol, which allows the use of a wide range of existing tools and SDKs. The service integrates with the Cloud Temple Console and can also be managed as Infrastructure as Code with Terraform.

## Regions and availability zones

Object Storage is available in the FR1 region. Data is distributed across three availability zones.

## Technical specifications

| Parameter             | Value                                |
|-----------------------|---------------------------------------|
| Compatibility         | 97% AWS S3                           |
| Object durability     | 99.9999999% (nine 9s) per year, within a single region |
| Erasure Coding        | EC 12+4                               |
| Network performance   | 1 Gbps guaranteed, up to 100 Gb/s     |
| Encryption            | TLS 1.2 / 1.3 in transit, AES-256 at rest |

Durability refers to the preservation of each stored object, for service usage in accordance with best practices and current standards. It does not cover modifications or deletions you perform, whether intentional or accidental, nor does it cover service usage in block mode, for example via FUSE, which is not permitted.

### Limits

- 999 buckets per tenant.
- 10 buckets accessible per storage account.
- 5 TiB per object.

<a id="sécurité-et-chiffrement"></a>

## Security and compliance

Object Storage is HDS and ISO 27001 certified, C5 compliant, and SecNumCloud qualified.

The security of your data is a priority. The service incorporates encryption mechanisms to protect your data, whether it is stored (at rest) or in transit over the network.

### Data at Rest Encryption (D@RE)

To protect your stored data, the service uses server-side encryption.

- **Activation**: D@RE encryption is enabled at the *namespace* level.
- **Algorithm**: **AES 256-bit** encryption certified **FIPS 140-3**, via the **RSA BSAFE Crypto-J** software library in version **7.x**.
- **Operation**: when you write an object to a bucket where D@RE is enabled, the service automatically encrypts your data before writing it to disk. Upon reading, the object is decrypted transparently. Encryption key management is fully handled by the service.

### Data in transit encryption

All communications with the service API, whether for uploading, downloading, or managing your data, must be secured.

- **Protocol**: the use of the **TLS (Transport Layer Security)** protocol, versions **1.2 and 1.3**, is mandatory.
- **Operation**: by using HTTPS for all your API requests, the data exchanged between your client and the servers is encrypted and protected against interception or tampering during transit.

## Service availability

The service availability target is 99.99%, measured over a month, including maintenance windows.

## Responsibilities

The division of responsibilities between the client and Cloud Temple is detailed in the [object storage RACI matrix](../../contractual/iaas/raci_s3.md).

## Reversibility

You can retrieve your data at any time, autonomously, using standard S3 tools.

| Operation                   | Description                                                                                  | Cost       |
|-----------------------------|----------------------------------------------------------------------------------------------|------------|
| Data retrieval              | Download of all your objects via the S3 API.                                                 | Free       |
| Outbound transfer           | No egress fees when transferring your data to another provider.                               | Free       |
| Migration assistance        | Technical support on request for complex migration operations.                               | On quote   |

## Upcoming developments

Follow the product evolution on the [Roadmap](https://github.com/orgs/Cloud-Temple/projects/2/views/1?filterQuery=secondary-product%3A%22Object+Storage%22).

## Pricing

The service is billed based on the capacity actually used, with no egress fees. Pricing is published on the Cloud Temple website product page:
[Object Storage — pricing](https://www.cloud-temple.com/produits/stockage-objet/).
