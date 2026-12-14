---
title: Using the Python SDK (Boto3)
---

Boto3 is the AWS software development kit (SDK) for Python. It enables you to create, configure, and manage S3-compatible services, such as Cloud Temple object storage, directly from your Python applications.

## Installation

The library installation is straightforward using pip, the Python package manager:

```bash
pip install boto3
```

## Boto3 Client Configuration

To interact with the service, you must initialize a Boto3 client by providing your credentials and the specific endpoint for Cloud Temple.

```python
import boto3

# Your credentials
access_key = 'YOUR_ACCESS_KEY'
secret_key = 'YOUR_SECRET_KEY'
endpoint_url = 'https://YOUR_NAMESPACE.s3.fr1.cloud-temple.com'
region = 'fr1'

# Bucket name for examples
bucket_name = 'mon-bucket-test'
```

:::info[Region]
The Cloud Temple region (`fr1`) is the one that appears in the endpoint URL. The `region_name` parameter of AWS tools, however, has no effect on the service: any value is accepted, including `us-east-1`, the default value of many tools.
:::

### Create the Client

```python
s3 = boto3.client(
    "s3",
    aws_access_key_id=access_key,
    aws_secret_access_key=secret_key,
    endpoint_url=endpoint_url,
    region_name=region,
)
```

Boto3's default configuration, which signs requests with **SigV4**, works for all the operations described on this page. The following examples assume that this `s3` client and the variables above are defined.

:::caution[SigV2 Signing]
SigV2 signing (`signature_version='s3'`) is deprecated and not recommended. With it, many requests addressed to the bucket fail with the `SignatureDoesNotMatch` error (listing, bulk delete, reading the bucket configuration), in *path-style* and, for some of them, in *virtual-hosted* as well. Use SigV4 signing, Boto3's default configuration.
:::

## 1. List files in an S3 bucket

To list all objects in a bucket, you can use a `paginator`. This is the most robust method for traversing a large number of objects without risking API response limits.

```python
paginator = s3.get_paginator("list_objects_v2")

for page in paginator.paginate(Bucket=bucket_name):
    for obj in page.get("Contents", []):
        print(f"{obj['Key']} - {obj['Size']} bytes")
```

## 2. Upload an object (Upload)

The `put_object` method allows you to upload data to a bucket. It is particularly useful when the data is generated or manipulated in memory.

```python
import json

json_file = {
    "id": 12345,
    "nom": "Dupont",
    "prenom": "Claire",
    "email": "claire.dupont@example.com",
    "actif": True,
    "date_creation": "2024-10-15T08:30:00Z",
}

key = "users/dupont_claire.json"

# Convert to JSON string then to bytes
body_bytes = json.dumps(json_file, indent=2).encode("utf-8")

result = s3.put_object(
    Bucket=bucket_name,
    Key=key,
    Body=body_bytes,
    ContentType="application/json",
)
print(f"Upload successful : {result['ResponseMetadata']['HTTPStatusCode']}")
```

For a file on disk, the `upload_file` method automatically splits large files into several parts (*multipart upload*):

```python
s3.upload_file("archive.tar.gz", bucket_name, "backups/archive.tar.gz")
```

### Define permissions (ACL) during upload

You can specify access permissions (ACL) directly when calling `put_object`:

```python
result = s3.put_object(
    Bucket=bucket_name,
    Key=key,
    Body=body_bytes,
    ContentType="application/json",
    ACL="public-read",  # Make the object publicly readable
)
```

## 3. Read an object (Download)

To retrieve the content of an object, use the `get_object` method. It returns an object of type `StreamingBody` that you can read to obtain the raw data.

```python
response = s3.get_object(Bucket=bucket_name, Key="users/dupont_claire.json")
content = response["Body"].read().decode("utf-8")
print(content)
```

## 4. Delete an object

The `delete_object` method allows you to permanently delete an object from a bucket.

```python
key = "users/dupont_claire.json"
result = s3.delete_object(Bucket=bucket_name, Key=key)
print(f"Deletion: {result['ResponseMetadata']['HTTPStatusCode']}")
```

## 5. Make an object public (Read All)

If an object already exists, you can modify its permissions to make it publicly readable using the `put_object_acl` method.

:::danger[Attention]
Making an object public means that anyone with the URL can access it. Use this option with caution and in accordance with your security policy.
:::

```python
key = "users/dupont_claire.json"
s3.put_object_acl(Bucket=bucket_name, Key=key, ACL="public-read")

public_url = f"{endpoint_url.rstrip('/')}/{bucket_name}/{key}"
print("Public URL:", public_url)
```

## Troubleshooting

The most frequent error messages are listed in [Resolve Common Errors](./common-errors.md).

### Error `InvalidRequest` on the Checksum Algorithm

If an upload or a bulk delete fails with `The algorithm type you specified in x-amz-checksum- header is invalid` or `Checksum algorithm provided is unsupported`, the Boto3 version you are using computes by default a checksum that the service does not support. See [Configure the Checksum of AWS Tools](./checksum-aws.md).

### Error `SignatureDoesNotMatch`

If you receive this error, check the following:

1. That your secret key (`aws_secret_access_key`) is correct; an unknown access key produces the `InvalidAccessKeyId` error
2. That the client is not configured with SigV2 signing (`signature_version='s3'`)

### Error `NoSuchKey` on a Bucket Operation

Check that `endpoint_url` is the URL of your *namespace* (`https://YOUR_NAMESPACE.s3.fr1.cloud-temple.com`), without the bucket name. See [Endpoints and Addressing Styles](../concepts.md#endpoints-and-addressing-styles).
