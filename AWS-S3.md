# AWS S3 – Complete Learning Guide

**Environment:** Ubuntu WSL2 + AWS CLI + AWS Emulator + StackPort  
**Bucket:** `vinayak-learning-bucket`  
**Region:** `us-east-1`  
**Endpoint:** `https://127.0.0.1:9297`

---

# 1. What is Amazon S3?

Amazon S3 (Simple Storage Service) is an object storage service.

You can use it to store:

- Images
- Videos
- PDF documents
- Backups
- Application files
- Logs
- Other types of files

### Important S3 terminology

| Term | Meaning |
|---|---|
| Bucket | Container that stores objects |
| Object | A file stored in S3 |
| Object Key | Full path/name of an object |
| Prefix | Folder-like part of an object key |
| Metadata | Information about an object |
| Region | AWS geographical location |

**Important:** S3 does not use normal folders internally. It stores objects with keys that can contain `/` characters.

For example:

```text
images/profile.jpg
documents/resume.pdf
videos/demo.mp4
```

These are object keys, not necessarily real folders.

---

# 2. Our Local AWS Environment

We are using:

- Ubuntu inside WSL2
- AWS CLI
- AWS Emulator
- StackPort dashboard

We are not using a real AWS account for this practice.

Our local account ID is:

```text
000000000000
```

## 2.1 Start AWS Emulator

Open your first Ubuntu terminal.

Run:

```bash
aws-emulator --bind 127.0.0.1 --port 9297 --telemetry off
```

Keep this terminal open.

### Check emulator health

Open another Ubuntu terminal:

```bash
curl -k https://127.0.0.1:9297/__admin/health
```

Expected output:

```text
ok
```

## 2.2 Our custom `awslocal` command

We created a custom Bash function so that we don't need to enter the long AWS configuration every time.

It is saved in:

```text
~/.bashrc
```

Function:

```bash
awslocal() {
    env \
        -u AWS_ACCESS_KEY_ID \
        -u AWS_SECRET_ACCESS_KEY \
        -u AWS_SESSION_TOKEN \
        -u AWS_PROFILE \
        AWS_ENDPOINT_URL=https://127.0.0.1:9297 \
        AWS_SHARED_CREDENTIALS_FILE="$HOME/.aws/emulator/9297/emulator_credentials" \
        AWS_CONFIG_FILE="$HOME/.aws/emulator/9297/config" \
        AWS_CA_BUNDLE="$HOME/.aws/emulator/9297/ca.pem" \
        AWS_EC2_METADATA_DISABLED=true \
        AWS_DISABLE_HOST_PREFIX_INJECTION=true \
        AWS_REGION=us-east-1 \
        AWS_DEFAULT_REGION=us-east-1 \
        aws "$@"
}
```

We added the AWS CLI location to PATH:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

Reload Bash configuration:

```bash
source ~/.bashrc
```

### Test the command

```bash
awslocal sts get-caller-identity
```

Example output:

```json
{
    "UserId": "AIDAH5I7GEMO7ADXNFAZU",
    "Account": "000000000000",
    "Arn": "arn:aws:iam::000000000000:user/emulator"
}
```

This confirms that AWS CLI is communicating with the local emulator.

**Remember:** Use `awslocal` for our local AWS Emulator practice. Use `aws` for commands targeting your normal AWS configuration.

---

# 3. Create an S3 Bucket

A bucket is the main container in which we store S3 objects.

### Command

```bash
awslocal s3api create-bucket --bucket vinayak-learning-bucket
```

Example output:

```json
{
    "Location": "/vinayak-learning-bucket",
    "BucketArn": "arn:aws:s3:::vinayak-learning-bucket"
}
```

### List all buckets

```bash
awslocal s3api list-buckets
```

Example output:

```json
{
    "Buckets": [
        {
            "Name": "vinayak-learning-bucket",
            "CreationDate": "2026-12-04T06:50:31+00:00",
            "BucketArn": "arn:aws:s3:::vinayak-learning-bucket"
        }
    ]
}
```

### Check a particular bucket

```bash
awslocal s3api head-bucket --bucket vinayak-learning-bucket
```

A successful response normally has no output and exits with status `0`.

---

# 4. Create Local Folders and Files

We created this folder structure:

```bash
mkdir -p my-files/images my-files/documents my-files/videos
```

Check folders:

```bash
find my-files -type d
```

Example output:

```text
my-files
my-files/images
my-files/documents
my-files/videos
```

### Create sample files

```bash
echo "This is my profile image file" > my-files/images/profile.jpg

echo "This is my logo file" > my-files/images/logo.png

echo "My resume content" > my-files/documents/resume.pdf

echo "My invoice content" > my-files/documents/invoice.pdf

echo "My demo video file" > my-files/videos/demo.mp4
```

List all files:

```bash
find my-files -type f
```

Example output:

```text
my-files/images/profile.jpg
my-files/images/logo.png
my-files/documents/resume.pdf
my-files/documents/invoice.pdf
my-files/videos/demo.mp4
```

**Note:** These are text-based practice files with image, PDF and video extensions. They are not actual media files.

---

# 5. Upload Files to S3

## 5.1 Upload a single file

```bash
echo "Hello AWS S3! This is my first file." > hello.txt
```

Upload:

```bash
awslocal s3 cp hello.txt s3://vinayak-learning-bucket/
```

Example output:

```text
upload: ./hello.txt to s3://vinayak-learning-bucket/hello.txt
```

## 5.2 Upload a folder recursively

```bash
awslocal s3 cp my-files/ s3://vinayak-learning-bucket/ --recursive
```

Example output:

```text
upload: my-files/documents/invoice.pdf to s3://vinayak-learning-bucket/documents/invoice.pdf
upload: my-files/images/logo.png to s3://vinayak-learning-bucket/images/logo.png
upload: my-files/images/profile.jpg to s3://vinayak-learning-bucket/images/profile.jpg
upload: my-files/documents/resume.pdf to s3://vinayak-learning-bucket/documents/resume.pdf
upload: my-files/videos/demo.mp4 to s3://vinayak-learning-bucket/videos/demo.mp4
```

**Important:** The command uploads the contents of `my-files/`, not the outer `my-files/` directory itself.

The S3 object keys become:

```text
documents/invoice.pdf
documents/resume.pdf
images/logo.png
images/profile.jpg
videos/demo.mp4
```

---

# 6. List S3 Objects

### List all buckets

```bash
awslocal s3 ls
```

### List objects inside a bucket

```bash
awslocal s3 ls s3://vinayak-learning-bucket/
```

### List objects recursively

```bash
awslocal s3 ls s3://vinayak-learning-bucket/ --recursive
```

Example output:

```text
2026-12-04 07:03:05         19 documents/invoice.pdf
2026-12-04 07:03:05         18 documents/resume.pdf
2026-12-04 07:03:05         21 images/logo.png
2026-12-04 07:03:05         30 images/profile.jpg
2026-12-04 07:03:05         19 videos/demo.mp4
```

The output shows:

- Date and time
- File size in bytes
- Object key

### List only one prefix

```bash
awslocal s3 ls s3://vinayak-learning-bucket/images/
```

Example:

```text
2026-12-04 07:03:05         21 logo.png
2026-12-04 07:03:05         30 profile.jpg
```

---

# 7. Download Files from S3

## 7.1 Download one object

```bash
mkdir -p s3-downloads
```

Download:

```bash
awslocal s3 cp \
s3://vinayak-learning-bucket/images/profile.jpg \
s3-downloads/profile.jpg
```

Example output:

```text
download: s3://vinayak-learning-bucket/images/profile.jpg to s3-downloads/profile.jpg
```

Check content:

```bash
cat s3-downloads/profile.jpg
```

## 7.2 Download an entire bucket

```bash
mkdir -p s3-downloads
```

Run:

```bash
awslocal s3 cp \
s3://vinayak-learning-bucket/ \
s3-downloads/ \
--recursive
```

This downloads all objects while preserving their relative paths.

---

# 8. Delete S3 Objects

### Delete one object

```bash
awslocal s3 rm s3://vinayak-learning-bucket/images/profile.jpg
```

Example output:

```text
delete: s3://vinayak-learning-bucket/images/profile.jpg
```

### Delete an entire prefix

```bash
awslocal s3 rm s3://vinayak-learning-bucket/images/ --recursive
```

This removes every object under the `images/` prefix.

### Delete all objects in a bucket

```bash
awslocal s3 rm s3://vinayak-learning-bucket/ --recursive
```

**Warning:** This removes every object in the bucket. It does not delete the bucket itself.

---

# 9. Delete an S3 Bucket

An S3 bucket must be empty before it can be deleted.

### Delete a bucket

```bash
awslocal s3api delete-bucket --bucket vinayak-learning-bucket
```

### Delete a bucket and all its objects

```bash
awslocal s3 rb s3://vinayak-learning-bucket --force
```

Example output:

```text
delete: s3://vinayak-learning-bucket/documents/invoice.pdf
delete: s3://vinayak-learning-bucket/videos/demo.mp4
remove_bucket: vinayak-learning-bucket
```

**Warning:** `--force` deletes the bucket's objects too. Use it carefully.

---

# 10. Synchronize Local Files with S3

The `sync` command compares two locations and transfers files that need updating.

## 10.1 Download using sync

Create a local folder:

```bash
mkdir -p ~/aws-learning/s3-sync-test
```

Download:

```bash
awslocal s3 sync \
s3://vinayak-learning-bucket/ \
~/aws-learning/s3-sync-test/
```

Example output:

```text
download: s3://vinayak-learning-bucket/documents/invoice.pdf to aws-learning/s3-sync-test/documents/invoice.pdf
download: s3://vinayak-learning-bucket/documents/resume.pdf to aws-learning/s3-sync-test/documents/resume.pdf
download: s3://vinayak-learning-bucket/videos/demo.mp4 to aws-learning/s3-sync-test/videos/demo.mp4
download: s3://vinayak-learning-bucket/images/profile.jpg to aws-learning/s3-sync-test/images/profile.jpg
download: s3://vinayak-learning-bucket/images/logo.png to aws-learning/s3-sync-test/images/logo.png
```

Verify:

```bash
find ~/aws-learning/s3-sync-test -type f
```

## 10.2 Modify a local file

```bash
echo "This is my updated profile image content" \
> ~/aws-learning/s3-sync-test/images/profile.jpg
```

Check:

```bash
cat ~/aws-learning/s3-sync-test/images/profile.jpg
```

Output:

```text
This is my updated profile image content
```

## 10.3 Upload changes using sync

```bash
awslocal s3 sync \
~/aws-learning/s3-sync-test/ \
s3://vinayak-learning-bucket/
```

Example output:

```text
upload: aws-learning/s3-sync-test/images/profile.jpg to s3://vinayak-learning-bucket/images/profile.jpg
```

Only the changed file was uploaded.

## 10.4 Verify the updated object

```bash
awslocal s3 cp s3://vinayak-learning-bucket/images/profile.jpg -
```

Output:

```text
This is my updated profile image content
```

The `-` means print the file content to the terminal instead of saving it as a file.

**Note:** `sync` compares files using size and modification information. It is not a guaranteed byte-by-byte comparison of every object.

By default, sync does not delete destination files that are absent from the source. The `--delete` option changes that behaviour, so use it carefully.

---

# 11. Inspect S3 Object Metadata

Metadata is information about an object.

Run:

```bash
awslocal s3api head-object \
    --bucket vinayak-learning-bucket \
    --key images/profile.jpg
```

Example output:

```json
{
    "AcceptRanges": "bytes",
    "LastModified": "2026-12-04T07:32:51+00:00",
    "ContentLength": 41,
    "ETag": "\"e4395f748db7813a0f8c13e9492cef88\"",
    "ContentType": "image/jpeg",
    "ServerSideEncryption": "AES256",
    "Metadata": {}
}
```

### Understand the fields

| Field | Meaning |
|---|---|
| LastModified | Last modification time |
| ContentLength | Object size in bytes |
| ETag | Object identifier/check value |
| ContentType | MIME type |
| ServerSideEncryption | Encryption setting |
| Metadata | Custom metadata |

**Important:** ETag is not always an MD5 checksum. Its meaning depends on the upload method and encryption settings.

---

# 12. S3 Backup and Restore

Our AWS Emulator currently stores data in memory.

This means S3 data may disappear when the emulator stops or restarts.

We created two scripts to protect our practice data.

## 12.1 Create backup folders

```bash
mkdir -p ~/aws-learning/scripts
mkdir -p ~/aws-learning/backups/s3
```

## 12.2 Backup script

File:

```text
~/aws-learning/scripts/backup-s3.sh
```

Complete script:

```bash
#!/bin/bash

set -e

# Make AWS CLI available
export PATH="$HOME/.local/bin:$PATH"

# Local AWS command
awslocal() {
    env \
        -u AWS_ACCESS_KEY_ID \
        -u AWS_SECRET_ACCESS_KEY \
        -u AWS_SESSION_TOKEN \
        -u AWS_PROFILE \
        AWS_ENDPOINT_URL=https://127.0.0.1:9297 \
        AWS_SHARED_CREDENTIALS_FILE="$HOME/.aws/emulator/9297/emulator_credentials" \
        AWS_CONFIG_FILE="$HOME/.aws/emulator/9297/config" \
        AWS_CA_BUNDLE="$HOME/.aws/emulator/9297/ca.pem" \
        AWS_EC2_METADATA_DISABLED=true \
        AWS_DISABLE_HOST_PREFIX_INJECTION=true \
        AWS_REGION=us-east-1 \
        AWS_DEFAULT_REGION=us-east-1 \
        aws "$@"
}

BACKUP_DIR="$HOME/aws-learning/backups/s3"
DATE=$(date +"%Y-%m-%d_%H-%M-%S")
CURRENT_BACKUP="$BACKUP_DIR/$DATE"

mkdir -p "$CURRENT_BACKUP"

echo "Starting S3 backup..."

# Get bucket names
awslocal s3api list-buckets \
    --query "Buckets[].Name" \
    --output text > "$CURRENT_BACKUP/buckets.txt"

# Backup each bucket
while read -r BUCKET
do
    [ -z "$BUCKET" ] && continue

    echo "Backing up bucket: $BUCKET"

    mkdir -p "$CURRENT_BACKUP/$BUCKET"

    awslocal s3 cp \
        "s3://$BUCKET/" \
        "$CURRENT_BACKUP/$BUCKET/" \
        --recursive

done < "$CURRENT_BACKUP/buckets.txt"

echo "Backup completed!"
echo "Backup location: $CURRENT_BACKUP"
```

### Make it executable

```bash
chmod +x ~/aws-learning/scripts/backup-s3.sh
```

### Run backup

```bash
~/aws-learning/scripts/backup-s3.sh
```

Example output:

```text
Starting S3 backup...
Backing up bucket: vinayak-learning-bucket
download: s3://vinayak-learning-bucket/documents/invoice.pdf
download: s3://vinayak-learning-bucket/documents/resume.pdf
download: s3://vinayak-learning-bucket/images/profile.jpg
download: s3://vinayak-learning-bucket/images/logo.png
download: s3://vinayak-learning-bucket/videos/demo.mp4
Backup completed!
Backup location: /home/vinayak/aws-learning/backups/s3/2026-12-04_07-11-41
```

## 12.3 Verify backup

```bash
find ~/aws-learning/backups/s3/2026-12-04_07-11-41 -type f
```

Example output:

```text
buckets.txt
vinayak-learning-bucket/images/profile.jpg
vinayak-learning-bucket/images/logo.png
vinayak-learning-bucket/documents/invoice.pdf
vinayak-learning-bucket/documents/resume.pdf
vinayak-learning-bucket/videos/demo.mp4
```

Check bucket names:

```bash
cat ~/aws-learning/backups/s3/2026-12-04_07-11-41/buckets.txt
```

Output:

```text
vinayak-learning-bucket
```

## 12.4 Restore script

File:

```text
~/aws-learning/scripts/restore-s3.sh
```

Complete script:

```bash
#!/bin/bash

set -e

# AWS CLI path
export PATH="$HOME/.local/bin:$PATH"

# Local AWS command
awslocal() {
    env \
        -u AWS_ACCESS_KEY_ID \
        -u AWS_SECRET_ACCESS_KEY \
        -u AWS_SESSION_TOKEN \
        -u AWS_PROFILE \
        AWS_ENDPOINT_URL=https://127.0.0.1:9297 \
        AWS_SHARED_CREDENTIALS_FILE="$HOME/.aws/emulator/9297/emulator_credentials" \
        AWS_CONFIG_FILE="$HOME/.aws/emulator/9297/config" \
        AWS_CA_BUNDLE="$HOME/.aws/emulator/9297/ca.pem" \
        AWS_EC2_METADATA_DISABLED=true \
        AWS_DISABLE_HOST_PREFIX_INJECTION=true \
        AWS_REGION=us-east-1 \
        AWS_DEFAULT_REGION=us-east-1 \
        aws "$@"
}

# Get backup folder
BACKUP_DIR="$1"

if [ -z "$BACKUP_DIR" ] || [ ! -f "$BACKUP_DIR/buckets.txt" ]; then
    echo "Error: Please provide a valid backup folder."
    echo "Usage: $0 /path/to/backup"
    exit 1
fi

echo "Starting S3 restore..."

while read -r BUCKET
do
    [ -z "$BUCKET" ] && continue

    echo "Restoring bucket: $BUCKET"

    BUCKET_DIR="$BACKUP_DIR/$BUCKET"

    # Check if bucket exists
    if awslocal s3api head-bucket --bucket "$BUCKET" >/dev/null 2>&1; then
        echo "Bucket already exists."
    else
        echo "Creating bucket..."
        awslocal s3api create-bucket --bucket "$BUCKET"
    fi

    # Upload objects
    if [ -d "$BUCKET_DIR" ]; then
        awslocal s3 cp \
            "$BUCKET_DIR/" \
            "s3://$BUCKET/" \
            --recursive
    fi

done < "$BACKUP_DIR/buckets.txt"

echo "S3 restore completed!"
```

### Make it executable

```bash
chmod +x ~/aws-learning/scripts/restore-s3.sh
```

### Run restore

Replace the timestamp with the backup folder you want to restore:

```bash
~/aws-learning/scripts/restore-s3.sh \
~/aws-learning/backups/s3/2026-12-04_07-11-41
```

Example output:

```text
Starting S3 restore...
Restoring bucket: vinayak-learning-bucket
Creating bucket...
upload: .../documents/invoice.pdf
upload: .../documents/resume.pdf
upload: .../images/logo.png
upload: .../images/profile.jpg
upload: .../videos/demo.mp4
S3 restore completed!
```

### Verify restoration

```bash
awslocal s3api list-buckets
```

Then:

```bash
awslocal s3 ls s3://vinayak-learning-bucket/ --recursive
```

We successfully tested deleting the bucket and restoring all five objects from our local backup.

**Backup limitation:** These scripts preserve bucket names and object files. They do not preserve advanced S3 configurations such as bucket policies, lifecycle rules, version history, or access-control settings. Empty buckets are recreated, but advanced settings must be configured separately.

---

# 13. StackPort Dashboard

StackPort is our third-party dashboard for viewing local AWS Emulator resources.

### Start StackPort

Open another Ubuntu terminal:

```bash
source ~/stackport-env/bin/activate
```

Then:

```bash
AWS_ENDPOINT_URL=https://127.0.0.1:9297 stackport
```

Keep this terminal open.

Open your browser:

```text
http://localhost:8080
```

### View S3 resources

1. Open StackPort.
2. Select S3.
3. Open `vinayak-learning-bucket`.
4. Inspect the uploaded objects.

StackPort is a dashboard, not the storage engine. It does not make emulator data persistent.

---

# 14. Important Commands – Quick Reference

| Task | Command |
|---|---|
| Check emulator identity | `awslocal sts get-caller-identity` |
| Create bucket | `awslocal s3api create-bucket --bucket BUCKET_NAME` |
| List buckets | `awslocal s3api list-buckets` |
| List objects | `awslocal s3 ls s3://BUCKET_NAME/` |
| Recursive listing | `awslocal s3 ls s3://BUCKET_NAME/ --recursive` |
| Upload file | `awslocal s3 cp FILE s3://BUCKET_NAME/` |
| Download file | `awslocal s3 cp s3://BUCKET_NAME/FILE .` |
| Recursive upload | `awslocal s3 cp FOLDER/ s3://BUCKET_NAME/ --recursive` |
| Recursive download | `awslocal s3 cp s3://BUCKET_NAME/ FOLDER/ --recursive` |
| Delete object | `awslocal s3 rm s3://BUCKET_NAME/FILE` |
| Delete bucket | `awslocal s3api delete-bucket --bucket BUCKET_NAME` |
| Delete bucket with objects | `awslocal s3 rb s3://BUCKET_NAME --force` |
| Synchronize files | `awslocal s3 sync LOCAL_FOLDER/ s3://BUCKET_NAME/` |
| Download using sync | `awslocal s3 sync s3://BUCKET_NAME/ LOCAL_FOLDER/` |
| Inspect object | `awslocal s3api head-object --bucket BUCKET_NAME --key OBJECT_KEY` |
| Run backup | `~/aws-learning/scripts/backup-s3.sh` |
| Run restore | `~/aws-learning/scripts/restore-s3.sh BACKUP_FOLDER` |

---

# 15. What Happens After Restarting the PC?

| Component | Persistence |
|---|---|
| Ubuntu WSL | Remains installed |
| AWS CLI | Remains installed |
| AWS Emulator | Remains installed |
| `awslocal` function | Remains configured in `.bashrc` |
| Backup scripts | Remain saved |
| Local backup files | Remain saved in WSL |
| Emulator S3 resources | May be lost when emulator stops or restarts |
| StackPort installation | Remains installed |

### Start everything again after PC restart

**Terminal 1 – AWS Emulator**

```bash
aws-emulator --bind 127.0.0.1 --port 9297 --telemetry off
```

**Terminal 2 – StackPort**

```bash
source ~/stackport-env/bin/activate
AWS_ENDPOINT_URL=https://127.0.0.1:9297 stackport
```

**Terminal 3 – AWS CLI**

```bash
awslocal sts get-caller-identity
```

If S3 resources have disappeared, restore them from a previous backup:

```bash
~/aws-learning/scripts/restore-s3.sh \
~/aws-learning/backups/s3/YOUR_BACKUP_TIMESTAMP
```

Always create a fresh backup before stopping the emulator if you have made new changes.

For additional safety, periodically copy your backups to your Windows filesystem or another drive.

---

# 16. AWS Learning Roadmap

Our planned learning sequence:

| No. | AWS Service | Status |
|---:|---|---|
| 1 | Amazon S3 | Completed |
| 2 | AWS Lambda | Next |
| 3 | Amazon DynamoDB | Pending |
| 4 | Amazon SQS | Pending |
| 5 | Amazon SNS | Pending |
| 6 | API Gateway | Pending |
| 7 | Amazon RDS | Pending |
| 8 | AWS IAM | Pending |
| 9 | Amazon EC2 | Pending |

After learning these services with AWS Emulator, we'll explore MinIO with Docker volumes for persistent S3-compatible storage.

---

# 17. S3 Practice Checklist

Use this checklist to check your understanding.

- [ ] Explain what an S3 bucket is.
- [ ] Explain what an S3 object is.
- [ ] Create a bucket using AWS CLI.
- [ ] Upload a single file.
- [ ] Upload a complete folder recursively.
- [ ] List all objects.
- [ ] Download a file.
- [ ] Delete an object.
- [ ] Delete a bucket.
- [ ] Synchronize local files with S3.
- [ ] Inspect object metadata.
- [ ] Create an S3 backup.
- [ ] Restore S3 data from a backup.
- [ ] View S3 resources in StackPort.

**S3 learning milestone: Completed.**

Next service: **AWS Lambda**.
