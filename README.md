# cf-s3-artifact-bucket.yaml

Creates an S3 bucket with public access fully blocked, HTTPS-only access
enforced via bucket policy, SSE-KMS encryption at rest (AWS managed key by
default, or a customer-managed KMS key if provided), and optional
versioning.

## Deploy from the AWS Console

1. Sign in to the AWS Console for the target account and switch to the
   correct region (top-right region selector).
2. Go to the **CloudFormation** service.
3. Click **Create stack** → **With new resources (standard)**.
4. Under **Prerequisite - Prepare template**, select **Choose an existing
   template**.
5. Under **Specify template**, select **Upload a template file**, click
   **Choose file**, and select `cf-s3-artifact-bucket.yaml`.
   Click **Next**.
6. On **Specify stack details**:
   - Enter a **Stack name** (e.g. `app-bucket-stack`).
   - Fill in the parameters:
     | Parameter | Notes |
     |---|---|
     | `BucketName` | Name of the S3 bucket to create |
     | `EnableVersioning` | `true`/`false` (default `true`) — leave enabled unless you have a specific reason not to |
     | `KmsKeyArn` | Optional. Leave blank to encrypt with the AWS managed S3 key (`alias/aws/s3`); provide a customer-managed KMS key ARN to use that key instead |
   - Click **Next**.
7. On **Configure stack options**, leave defaults (add tags/permissions
   boundary only if your account requires them) and click **Next**.
8. On **Review**, scroll down and confirm the stack details, then click
   **Submit**.
9. Wait for the stack **Status** to reach `CREATE_COMPLETE`.

## Best practice (optional, not enforced by this template): enable S3 server access logging

This template does not enable S3 server access logging, and does not
require you to. Whether to turn it on is a cost/visibility trade-off for
you to make (a destination bucket, plus the storage/request cost of the log
records themselves, scaling with how much the bucket is used) — it isn't
mandatory the way the public-access block and encryption above are. That
said, it's worth turning on for any bucket holding data you'd need to
investigate later: without it, there is no record of who accessed (or
attempted to access) objects in the bucket.

To enable it after this stack is deployed:

1. Have (or create) a **separate** S3 bucket to receive the logs — do not
   target the same bucket you're logging, and do not reuse a bucket that
   already receives another workload's logs without checking for prefix
   collisions.
2. **S3** console → open the bucket created by this stack → **Properties**
   tab → **Server access logging** → **Edit** → **Enable** → select the
   target (log destination) bucket and an optional prefix → **Save
   changes**. The console handles granting the log-delivery group the
   permissions it needs on the target bucket automatically.
3. Write or read a few objects in the source bucket and confirm log files
   start appearing under the configured prefix in the target bucket within
   a few hours (server access logging delivery is best-effort and can lag).

## Verify the deployment in the console

1. **CloudFormation** → open the stack → **Outputs** tab → note
   `BucketName`, `BucketArn`.
2. **S3** console → open the bucket → **Permissions** tab → confirm **Block
   all public access** shows all four settings **On**.
3. Still on **Permissions**, check **Bucket policy** → confirm a
   `DenyInsecureTransport` statement is present.
4. **Properties** tab → confirm **Bucket Versioning** matches
   `EnableVersioning`, and **Default encryption** shows `SSE-KMS` with the
   expected key (`aws/s3` or your `KmsKeyArn`).

## Updating or deleting the stack

- **Update**: select the stack in CloudFormation → **Update** → **Replace
  current template** (re-upload the YAML if it changed) or **Use current
  template** (to change parameters only) → adjust parameters → **Next** →
  **Submit**.
- **Delete**: select the stack → **Delete** → confirm. **This deletes the
  S3 bucket and everything in it** if the bucket is empty; if the bucket
  still contains objects (including old versions, if versioning was
  enabled), stack deletion will fail until the bucket is emptied — empty it
  manually first if you're sure you no longer need its contents.
