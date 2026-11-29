# Data and recovery

Understand which data your project uses and which recovery point you are about
to apply. Code, Postgres, and files are distinct parts of the application.

## Contents

- Choose the right store
- Name a database or a bucket
- Read usage at the right scope
- Review recovery points
- Restore with an exact target
- Connect to Postgres from outside
- Export and download

## Choose the right store

Code-running templates receive Postgres connection settings. Static sites do
not get a database. Follow the
[Postgres recipe](https://docs.xhostd.com/guides/recipes-postgres) for schema
migrations and database access.

Use S3-compatible object storage for uploads and durable app files. Follow the
[file upload recipe](https://docs.xhostd.com/guides/recipes-blob). Do not treat a
container's writable layer as a backup of your data.

## Name a database or a bucket

Each environment's database and bucket carry a label, which names it in
listings. A new one takes `<project>.<environment>`, and keeps that label
when the project or the environment is renamed. A label is unique in your
account for its kind: when your account already holds the label, the platform
adds a number, such as `shop-2.prod`, and mails the account's owner.

The project's owner can rename a label on the project's Database or Storage
page, with the `rename_database` and `rename_bucket` tools, or with
`xhostctl database rename` and `xhostctl bucket rename`. A label is 1 to 60
lowercase letters, digits, hyphens, or underscores. No connection string,
variable, endpoint, or credential uses a label, so a rename changes nothing
that runs.

## Read usage at the right scope

The console's Usage area shows account resource measurements. Database usage
has a soft allowance; file storage has an enforced limit. Measurements can lag
recent writes. A member of a shared project cannot read the owner's account-wide
resource totals. An unavailable measurement is not zero.

## Review recovery points

Open the project's Data & recovery section. Check the environment and
timestamp, whether code was recorded, and whether the file checkpoint is aligned
with the database checkpoint. A checkpoint without an aligned file marker does
not represent an atomic restore of the whole environment.

Nightly snapshot retention differs by plan. Pre-deploy recovery points use a
separate count policy. Read the current values from `get_stats(view="overview")` and the
[backup policy](https://xhostd.com/faq#backups) before relying on a particular
recovery window.

## Restore with an exact target

A database restore runs in the background. A restore can take up to an hour;
for databases under 10 GB it typically takes minutes. Follow it on the
project's Database page, or with `get_restore_status`.

Choose what your app does while the restore runs:

- **Read-only**, the default: your app stays online and reads its data, and
  every database write fails until the restore ends.
- **Maintenance**: your app's addresses show a maintenance page, and every
  database write fails until the restore ends. xhostd's own page answers with
  HTTP 503, so an uptime monitor reports your app as down during the restore.
- **Live**: your app keeps writing, and the restore discards those writes when
  it switches to the restored database.

In every mode, a write your app makes while the restore still waits to start
is discarded at that switch.

To show your own maintenance page, with its own pages, images, and styles,
deploy a static site first. Then choose it as the page in the console, or pass
its project and environment to `restore_snapshot` as `maintenance_project` and
`maintenance_environment` with `during_restore="maintenance"`. Your site answers
with its own status codes: 200 for its pages, and 404 for a path it lacks.
Don't redeploy your page's environment while a restore runs: for up to a minute
after the redeploy, requests to your app's addresses fail.

A file restore also runs after the call answers. The platform runs one file
restore at a time, so a restore can wait for its turn. Follow it on the
project's Storage page, or read `restore` from
`get_stats(view="object_storage")`: its `status` is `running` until the
restore ends, then `succeeded` or `failed`. A deploy that is queued before the
restore runs fails it. Nothing retries a failed restore: `restore.error` says
why, and you start the restore again to continue.

Database and file restores retain their own confirmation and permission rules.
Review the project, environment, source checkpoint, and impact on current data.
Copying a restore command is not approval to execute it.

After a restore, verify the application's behavior and its data. Deploying old
code alone does not restore the database. See
[Deployments](https://docs.xhostd.com/guides/deployments).

## Connect to Postgres from outside

When external database access is on in the console, your `xh_` token from the
`XHOSTD_TOKEN` environment variable is your Postgres password:

```sh
PGPASSWORD="$XHOSTD_TOKEN" psql "postgresql://<username>@db.xhostd.com:5432/<db>?sslmode=require"
```

`<db>` is the project name for the `prod` environment, and
`<environment>-<project>` for any other environment. A scoped, short-lived
token with the `db:*` scope works the same way; the
[git guide](https://docs.xhostd.com/guides/git#mint-credentials) shows how to
mint one.

## Export and download

Use the project's Exports page from Data & recovery for supported takeout flows.
Checkpoint downloads and exports can have different availability and size
restrictions. A disabled feature, unavailable archive, or incomplete export must
not be treated as a successful backup.

Two checkpoint downloads stop waiting after 45 seconds. A code download whose
archive does not start in that time answers 503 `code_archive_slow`, and a
retry starts again; clone the repository with git for a large project. A file
download whose list of files takes longer answers 409
`blob_snapshot_listing_slow`; copy the files with an S3 client.

Send your token when you fetch a download link that a tool returns, such as
the `download_url` of `get_snapshot_download_link` or `get_export_status`.
curl reads the `Authorization: Bearer` header from its standard input, so the
token stays off the command line:

```sh
printf 'Authorization: Bearer %s\n' "$XHOSTD_TOKEN" | curl -sS --fail-with-body --header @- -o <file> <url>
```

Read the [export reference](https://docs.xhostd.com/mcp-tools#exports) for the
operation's scope, status, and result. Keep downloaded data and credentials out
of public bug reports.
