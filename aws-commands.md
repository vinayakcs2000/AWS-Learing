# AWS Emulator Setup & AWS S3 Commands

A beginner-friendly guide to running AWS Emulator locally on Ubuntu WSL2 and practising Amazon S3 operations using AWS CLI.

**Environment:** Ubuntu WSL2 + AWS CLI + AWS Emulator

**Emulator endpoint:** `https://127.0.0.1:9297`

**AWS Region:** `us-east-1`

**Learning bucket:** `vinayak-learning-bucket`

---

# Part 1: AWS Emulator Setup

## 1. Start AWS Emulator

Open your first Ubuntu terminal and execute:

```bash
aws-emulator --bind 127.0.0.1 --port 9297 --telemetry off
```

Keep this terminal open while working with AWS services.

## 2. Check AWS Emulator Credentials

Open a second Ubuntu terminal.

Check the emulator credentials file:

```bash
cat ~/.aws/emulator/9297/emulator_credentials
```

**Security:** This file contains local emulator credentials. Never share its contents publicly or commit it to Git.

## 3. Configure AWS CLI Environment Variables

Execute these commands in your second terminal:

```bash
export AWS_ENDPOINT_URL=https://127.0.0.1:9297

export AWS_SHARED_CREDENTIALS_FILE="$HOME/.aws/emulator/9297/emulator_credentials"

export AWS_CONFIG_FILE="$HOME/.aws/emulator/9297/config"

export AWS_CA_BUNDLE="$HOME/.aws/emulator/9297/ca.pem"

export AWS_EC2_METADATA_DISABLED=true

export AWS_DISABLE_HOST_PREFIX_INJECTION=true

export AWS_REGION=us-east-1

export AWS_DEFAULT_REGION=us-east-1

unset AWS_ACCESS_KEY_ID AWS_SECRET_ACCESS_KEY AWS_SESSION_TOKEN AWS_PROFILE
```

These settings connect AWS CLI to your local emulator instead of real AWS.

## 4. Check Emulator Health

```bash
curl -k https://127.0.0.1:9297/__admin/health
```

Expected output:

```text
ok
```

## 5. Verify AWS CLI Connection

```bash
aws sts get-caller-identity
```

Expected account:

```text
000000000000
```

This is the local emulator account, not a real AWS account.

---

# Part 2: AWS S3 Bucket Operations

## 6. Create an S3 Bucket

```bash
aws s3api create-bucket --bucket vinayak-learning-bucket
```

This creates a new bucket named `vinayak-learning-bucket`.

## 7. List All S3 Buckets

```bash
aws s3api list-buckets
```

Displays all available buckets.

## 8. Check a Specific Bucket

```bash
aws s3api head-bucket --bucket vinayak-learning-bucket
```

Checks whether the bucket exists and is accessible.

---

# Part 3: Local File Operations

## 9. Create a Local File

```bash
echo "Hello AWS S3! This is my first file." > hello.txt
```

Creates `hello.txt` and writes text into it.

## 10. Read a Local File

```bash
cat hello.txt
```

Displays the file content.

## 11. Create a Download Directory

```bash
mkdir -p s3-downloads
```

Creates a directory for downloaded S3 files.

---

# Part 4: Upload Files to S3

## 12. Upload a File

```bash
aws s3 cp hello.txt s3://vinayak-learning-bucket/
```

Uploads `hello.txt` into your S3 bucket.

## 13. Upload a File Using a Folder-Like Key

```bash
aws s3 cp hello.txt s3://vinayak-learning-bucket/documents/hello.txt
```

Uploads the file using the object key `documents/hello.txt`.

**Important:** S3 uses object keys and prefixes, not traditional filesystem folders.

## 14. Synchronize a Local Directory with S3

```bash
aws s3 sync ./uploads/ s3://vinayak-learning-bucket/uploads/
```

Uploads and synchronizes files from a local directory to S3.

---

# Part 5: List and Inspect S3 Objects

## 15. List Objects in a Bucket

```bash
aws s3 ls s3://vinayak-learning-bucket/
```

Lists objects at the bucket's top level.

## 16. List All Objects Recursively

```bash
aws s3 ls s3://vinayak-learning-bucket/ --recursive
```

Lists all objects, including nested object keys.

## 17. List Objects Using S3 API

```bash
aws s3api list-objects-v2 --bucket vinayak-learning-bucket
```

Lists objects using the low-level S3 API.

## 18. Get Object Metadata

```bash
aws s3api head-object \
  --bucket vinayak-learning-bucket \
  --key hello.txt
```

Displays object metadata, such as content length and content type.

---

# Part 6: Download Files from S3

## 19. Download a File

```bash
aws s3 cp s3://vinayak-learning-bucket/hello.txt ./
```

Downloads the object into the current directory.

## 20. Download with a Different Filename

```bash
aws s3 cp \
  s3://vinayak-learning-bucket/hello.txt \
  ./s3-downloads/hello-downloaded.txt
```

Downloads the object with a different local filename.

## 21. Download Using S3 API

```bash
aws s3api get-object \
  --bucket vinayak-learning-bucket \
  --key hello.txt \
  downloaded.txt
```

Downloads an object using the low-level S3 API.

## 22. Synchronize S3 with a Local Directory

```bash
aws s3 sync s3://vinayak-learning-bucket/ ./s3-downloads/
```

Synchronizes objects from S3 to your local directory.

---

# Part 7: Copy and Move S3 Objects

## 23. Copy an Object

```bash
aws s3 cp \
  s3://vinayak-learning-bucket/hello.txt \
  s3://vinayak-learning-bucket/backup/hello.txt
```

Creates a copy of the object under a different key.

## 24. Move an Object

```bash
aws s3 mv \
  s3://vinayak-learning-bucket/hello.txt \
  s3://vinayak-learning-bucket/backup/hello.txt
```

Moves an object by copying it to the destination and removing the original.

## 25. Download and Remove the Original Object

```bash
aws s3 mv \
  s3://vinayak-learning-bucket/hello.txt \
  ./hello.txt
```

Downloads the object to your computer and removes the original S3 object.

---

# Part 8: Delete S3 Objects and Buckets

## 26. Delete a Single Object

```bash
aws s3 rm s3://vinayak-learning-bucket/hello.txt
```

Deletes a specific object.

## 27. Delete All Objects Recursively

```bash
aws s3 rm s3://vinayak-learning-bucket/ --recursive
```

Deletes all objects inside the bucket.

## 28. Delete an Empty Bucket

```bash
aws s3 rb s3://vinayak-learning-bucket
```

Deletes the bucket if it is empty.

## 29. Delete a Bucket and Its Objects

```bash
aws s3 rb s3://vinayak-learning-bucket --force
```

Deletes the bucket and its objects.

**Warning:** These delete operations are destructive. Do not run them against your learning bucket unless you intend to remove its data.

---

# Part 9: Difference Between AWS S3 and S3API

AWS CLI provides two ways to work with S3.

| `aws s3` | `aws s3api` |
|---|---|
| High-level commands | Low-level API commands |
| Easier for everyday file operations | More detailed control over S3 API features |
| `aws s3 cp` | `aws s3api put-object` |
| `aws s3 ls` | `aws s3api list-objects-v2` |
| `aws s3 rm` | `aws s3api delete-object` |

**Recommendation:** Use `aws s3` for everyday file operations and `aws s3api` when you need more detailed control.

---

# Part 10: Complete S3 Workflow

The following commands demonstrate the basic S3 workflow in order.

```bash
# 1. Create a local file
echo "Hello AWS S3!" > hello.txt

# 2. Create a bucket
aws s3api create-bucket --bucket vinayak-learning-bucket

# 3. List all buckets
aws s3api list-buckets

# 4. Upload a file
aws s3 cp hello.txt s3://vinayak-learning-bucket/

# 5. List objects
aws s3 ls s3://vinayak-learning-bucket/

# 6. Download a file
aws s3 cp s3://vinayak-learning-bucket/hello.txt ./downloaded.txt

# 7. Copy an object
aws s3 cp \
  s3://vinayak-learning-bucket/hello.txt \
  s3://vinayak-learning-bucket/backup.txt

# 8. Move an object
aws s3 mv \
  s3://vinayak-learning-bucket/backup.txt \
  s3://vinayak-learning-bucket/moved.txt

# 9. Delete an object
aws s3 rm s3://vinayak-learning-bucket/moved.txt

# 10. List remaining objects
aws s3 ls s3://vinayak-learning-bucket/ --recursive
```

---

# Part 11: Important S3 Concepts

| Concept | Meaning |
|---|---|
| Bucket | Container for storing objects |
| Object | A file stored in S3 |
| Object Key | Unique name/path of an object inside a bucket |
| Prefix | Beginning portion of an object key |
| Metadata | Information about an object |
| Bucket Policy | JSON-based access policy for a bucket |
| Versioning | Keeps multiple versions of an object |
| Lifecycle Rule | Automates object transitions and deletion |

### Example S3 Structure

```text
vinayak-learning-bucket/
│
├── hello.txt
│
├── documents/
│   ├── resume.pdf
│   └── invoice.pdf
│
└── images/
    ├── profile.jpg
    └── logo.png
```

**Important:** S3 uses object keys rather than traditional folders. For example, `documents/resume.pdf` is one complete object key.

---

# Part 12: Next Topics to Learn

1. S3 object metadata
2. S3 prefixes and folder organization
3. S3 bucket policies
4. S3 access permissions
5. S3 versioning
6. S3 lifecycle rules
7. S3 backup and restore using AWS Emulator

---

# Important Notes

- AWS CLI and AWS Emulator remain installed after a PC restart.
- Start the emulator again after restarting your PC.
- Run the CLI environment configuration commands again in a new terminal.
- The current emulator setup uses in-memory resources.
- S3 buckets and objects may disappear when the emulator stops.
- We will build backup and restore scripts separately to preserve S3 data.

**End of AWS S3 learning notes.**