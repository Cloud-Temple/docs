---
title: Configure the Checksum of AWS Tools
---

Since version **2.23.0**, AWS CLI computes a `CRC64NVME` checksum by default on every upload. Object Storage supports the `CRC32`, `CRC32C`, `SHA1` and `SHA256` algorithms, but not `CRC64NVME`: the request is then rejected.

The following tools compute by default a checksum that the service accepts and require no configuration:

| Tool | Versions observed |
|---|---|
| Python SDK Boto3 | 1.37, 1.44 |
| Rclone | 1.60, 1.76 |
| Terraform, AWS provider (`hashicorp/aws`) | 6.75 |

Other tools built on an AWS SDK may, depending on their version, behave like AWS CLI.

This page describes the two settings that prevent this error, how they differ, and their syntax for each tool.

## Symptoms

Uploading an object, synchronizing a folder, a bulk delete or writing a lifecycle rule fails with one of these errors:

```
An error occurred (InvalidRequest) when calling the PutObject operation: The algorithm type you specified in x-amz-checksum- header is invalid.
An error occurred (InvalidRequest) when calling the CreateMultipartUpload operation: Checksum algorithm provided is unsupported. Please try again with any of the valid types: [CRC32, CRC32C, SHA1, SHA256]
```

Reads, copies and deletions of individual objects are not affected.

## The Two Settings

| Setting | Scope | Effect |
|---|---|---|
| **Choose the algorithm**: `--checksum-algorithm CRC32` (or `CRC32C`, `SHA1`, `SHA256`) | The command or call where it appears | A supported checksum is computed and verified by the service: the integrity of the upload is still checked. The setting must be added to each upload command. |
| **Compute only when required**: `AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED` | All commands in the shell or profile | No checksum is computed when the operation does not require one. Commands remain unchanged, which suits tools whose options you do not control, but the upload no longer benefits from this integrity check. |

We recommend choosing the algorithm when you can modify the commands or the code. The two settings can be combined.

:::caution[Operations That Require a Checksum]
`WHEN_REQUIRED` does not apply to operations for which a checksum is mandatory, such as bulk delete (`aws s3api delete-objects`) or writing a lifecycle rule (`aws s3api put-bucket-lifecycle-configuration`): the tool then computes its default algorithm, and the request is rejected. For these operations, choose the algorithm explicitly.
:::

## Syntax by Tool

### AWS CLI

Choose the algorithm, command by command:

```bash
aws s3 cp file.dat s3://YOUR_BUCKET/ --checksum-algorithm CRC32 \
  --endpoint-url https://YOUR_NAMESPACE.s3.fr1.cloud-temple.com

aws s3 sync ./folder s3://YOUR_BUCKET/folder/ --checksum-algorithm CRC32 \
  --endpoint-url https://YOUR_NAMESPACE.s3.fr1.cloud-temple.com

aws s3api delete-objects --bucket YOUR_BUCKET --delete file://objects.json \
  --checksum-algorithm CRC32 \
  --endpoint-url https://YOUR_NAMESPACE.s3.fr1.cloud-temple.com
```

Compute only when required, for the current shell:

```bash
export AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
```

or permanently, in the profile in `~/.aws/config`:

```ini
[default]
request_checksum_calculation = when_required
```

### Python SDK (Boto3)

With its default configuration, Boto3 is not affected. If you want to set the algorithm, call by call:

```python
s3.put_object(Bucket="YOUR_BUCKET", Key="file.dat", Body=data, ChecksumAlgorithm="CRC32")
s3.upload_file("file.dat", "YOUR_BUCKET", "file.dat", ExtraArgs={"ChecksumAlgorithm": "CRC32"})
s3.delete_objects(Bucket="YOUR_BUCKET", Delete={"Objects": [{"Key": "file.dat"}]}, ChecksumAlgorithm="CRC32")
```

Or compute a checksum only when the operation requires one, for the whole client:

```python
from botocore.config import Config

s3 = boto3.client(
    "s3",
    endpoint_url="https://YOUR_NAMESPACE.s3.fr1.cloud-temple.com",
    config=Config(request_checksum_calculation="when_required"),
)
```

### Other Tools Built on an AWS SDK

If a tool produces the errors described above without letting you choose the algorithm, set the environment variable before running it:

```bash
export AWS_REQUEST_CHECKSUM_CALCULATION=WHEN_REQUIRED
```

This variable is recognized by the AWS SDKs that compute a checksum by default; it has no effect on operations with a mandatory checksum.
