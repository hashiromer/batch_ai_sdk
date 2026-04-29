# MVP Brief: Simple OpenAI Batch Job Runner

## 1. Overview

ChatGPT is commonly used as an interactive product. A person opens the ChatGPT website or app, types a message, and receives an answer. This works well when a human wants to ask one question, write one document, summarize one article, or analyze one piece of text.

The same underlying capability can also be used from software. Instead of a person typing into a chat window, a program can send text to OpenAI and receive a model-generated response. This is useful when the same task needs to be repeated many times across a large dataset.

For example, a company may want to:

* Summarize customer reviews.
* Classify support tickets.
* Extract fields from documents.
* Rewrite product descriptions.
* Generate embeddings for search.

These tasks are not naturally one-time chat interactions. They are data-processing jobs. If there are 1 million customer reviews, then the company needs to run the same type of model request 1 million times.

OpenAI exposes this capability through an API. An API is a web interface that lets software communicate with OpenAI directly. A developer can write code that sends a request to OpenAI and receives a response without opening the ChatGPT app manually.

## 2. A Tiny Runnable Example Using the OpenAI SDK

The easiest way for a developer to make one OpenAI request is to use OpenAI’s SDK.

An SDK is a helper library for a programming language. The SDK calls the API behind the scenes, but it gives the developer a cleaner and simpler interface.

Here is a small Python example.

First install the SDK:

```bash
pip install openai
```

Then set the API key:

```bash
export OPENAI_API_KEY="your_api_key_here"
```

Then create a file called `single_request.py`:

```python
from openai import OpenAI

client = OpenAI()

response = client.responses.create(
    model="gpt-4.1-mini",
    input="Summarize this customer review in one sentence: The product was great, but shipping was slow."
)

print(response.output_text)
```

Run it:

```bash
python single_request.py
```

This script sends one request to OpenAI and prints one response.

Conceptually, the flow is:

```text
Python script → OpenAI → model response
```

This is a good approach when the program needs an immediate answer for one request or a small number of requests.

## 3. API vs SDK

There are two related concepts: the API and the SDK.

The API is the actual OpenAI web service. It is made of HTTP endpoints such as:

```text
POST https://api.openai.com/v1/responses
POST https://api.openai.com/v1/files
POST https://api.openai.com/v1/batches
```

A raw API request has a URL, headers, and a JSON body.

The SDK is a convenience layer on top of the API. In Python, instead of manually creating an HTTP request to `POST /v1/responses`, the developer can write:

```python
client.responses.create(...)
```

The SDK still uses the OpenAI API internally. It simply makes the developer experience easier.

So the difference is:

```text
API = the actual HTTP service exposed by OpenAI
SDK = a language-specific helper library that calls the API
```

For normal single requests, using the SDK is usually the simplest approach.

For very large offline workloads, OpenAI provides the Batch API.

## 4. Why Large Jobs Need Batch Processing

A normal SDK request is immediate. The program sends one request and waits for one response.

That pattern becomes inconvenient when the workload is very large.

For example, if there are 1 million customer reviews to summarize, sending 1 million immediate requests one by one creates several problems:

* The script has to run for a long time.
* The developer has to handle rate limits.
* The developer has to track which rows succeeded and which rows failed.
* The developer has to retry failed requests.
* The developer has to store intermediate results safely.
* The overall process can be more expensive than necessary.

The Batch API is designed for large asynchronous jobs. Instead of sending requests one by one and waiting for immediate responses, the developer prepares a JSONL file containing many requests, uploads that file to OpenAI, creates a batch job, and later downloads the output file.

JSONL means “JSON Lines.” Each line is a separate JSON object. This format works well for large jobs because a file can be processed line by line.

A batch input file contains raw API request descriptions. Each line tells OpenAI what request to run later.

Example batch JSONL line:

```json
{"custom_id":"request-001","method":"POST","url":"/v1/responses","body":{"model":"gpt-4.1-mini","input":"Summarize this customer review in one sentence: The product was great, but shipping was slow."}}
```

This line means:

```text
Run a POST request to /v1/responses using this JSON body, and label the result with custom_id request-001.
```

This is different from the SDK example. The SDK example is executable Python code. The batch JSONL line is a raw API request description stored as data.

The SDK can still be used to upload the JSONL file, create a batch job, check batch status, and download results. However, the content inside the batch input file is not SDK code. It is a list of raw API request objects.

The basic batch flow is:

```text
Many raw API request objects → JSONL file → OpenAI Batch API → output JSONL file
```

Batch processing is useful because it is designed for large offline workloads that do not need instant responses.

That sounds simple, but there is a practical problem.

OpenAI does not let us put unlimited requests into one batch file. A batch has limits. For example, one batch can only contain up to a certain number of requests, such as 50,000 requests. There are also file-size limits.

So if we have 1 million requests, we cannot simply submit one giant file and be done.

We have to split the file into many smaller files.

For 1 million requests, that might mean:

```text
1,000,000 requests ÷ 50,000 requests per batch = 20 batch files
```

Then for each of those 20 files, someone has to:

1. Create a valid smaller JSONL file.
2. Upload it to OpenAI.
3. Create a batch job.
4. Store the OpenAI file ID.
5. Store the OpenAI batch ID.
6. Check whether the batch is running, completed, failed, or expired.
7. Download the output file when it finishes.
8. Download the error file if something failed.
9. Retry the failed requests if they can be retried.
10. Merge the results back together.
11. Save the final output somewhere useful.

That is the problem we are solving.

We want a simple self-hosted tool that hides all of this complexity.

The user should only need to give:

```text
Input bucket file:  s3://my-input-bucket/job/input.jsonl
Output bucket path: s3://my-output-bucket/job-results/
```

Then our tool should do the rest.

The final experience should feel like this:

```text
I have a huge JSONL file in a bucket.
I give the tool the input bucket path and output bucket path.
The tool splits the file, creates all OpenAI batch jobs, tracks them, retries failures, downloads results, merges everything, and writes the final result back to the output bucket.
```

The user should not have to care about 20 different OpenAI batch IDs.

The user should not have to manually split files.

The user should not have to manually retry failed rows.

The user should not have to manually merge output files.

That is the MVP.

## 5. The Simple Product Description

Build a self-hosted command-line or small API-based tool that takes one large JSONL file from an S3-compatible bucket, processes it through OpenAI’s Batch API in smaller chunks, and writes the final combined results back to an output bucket.

The tool should be simple. It does not need a dashboard, user accounts, billing, email notifications, Kubernetes, budget limits, or advanced features.

It should do one job well:

```text
Bucket input → OpenAI batch processing → bucket output
```

## 6. What the User Provides

For the first version, the user provides:

```json
{
  "input_uri": "s3://my-input-bucket/jobs/input.jsonl",
  "output_uri": "s3://my-output-bucket/jobs/output-folder/",
  "endpoint": "/v1/responses"
}
```

The input file is a JSONL file.

JSONL means “JSON Lines.” Each line is one separate JSON object. This format is commonly used for batch processing because it lets us stream very large files line by line without loading the whole file into memory.

Example input file:

```jsonl
{"custom_id":"row-1","method":"POST","url":"/v1/responses","body":{"model":"gpt-4.1-mini","input":"Summarize: The product was great but shipping was slow."}}
{"custom_id":"row-2","method":"POST","url":"/v1/responses","body":{"model":"gpt-4.1-mini","input":"Summarize: I loved the design but the battery life was poor."}}
{"custom_id":"row-3","method":"POST","url":"/v1/responses","body":{"model":"gpt-4.1-mini","input":"Summarize: Customer support solved my issue quickly."}}
```

Each line is one OpenAI API request.

The `custom_id` is important because it lets us match each output response back to the original input row.

## 7. What the Tool Should Do

The tool should perform the full pipeline automatically.

### Step 1: Read the input file from the bucket

The tool reads the JSONL file from the given S3-compatible bucket path.

It should support large files and should stream the file line by line instead of loading everything into memory.

### Step 2: Validate the file

Before sending anything to OpenAI, the tool should check the input file.

It should verify:

* Each line is valid JSON.
* Each line has a `custom_id`.
* Each line has a `method`.
* Each line has a `url`.
* Each line has a `body`.
* The `custom_id` values are unique.
* The `url` matches the endpoint we are using.

For the MVP, if the file has invalid rows, the simplest behavior is to stop and write a validation error file to the output bucket.

This is easier than trying to partially process good rows while skipping bad rows.

### Step 3: Estimate token usage and cost before running

Before submitting the job to OpenAI, the tool should estimate how much the job is likely to cost.

This is very important because large batch jobs can contain hundreds of thousands or millions of requests. A user should not start a large job blindly without knowing whether it will cost a few dollars, hundreds of dollars, or more.

The tool should use the tokenizer for the selected OpenAI model to estimate token usage from the input file.

For each row, the tool should estimate:

* Input tokens.
* Expected or configured output tokens.
* Estimated total tokens.
* Estimated cost.

The total estimate should be shown before the job starts.

Example:

```text
Input file: s3://my-input-bucket/jobs/input.jsonl
Total rows: 1,000,000
Estimated input tokens: 320,000,000
Estimated output tokens: 80,000,000
Estimated total tokens: 400,000,000
Estimated batch cost: $___
```

The exact cost calculation should use a configurable pricing table. Pricing should not be hardcoded permanently because model prices can change.

For the MVP, the tool can support either:

1. A local pricing configuration file, or
2. Environment variables for model input and output token prices.

Example pricing config:

```json
{
  "gpt-4.1-mini": {
    "batch_input_price_per_1m_tokens": 0.00,
    "batch_output_price_per_1m_tokens": 0.00
  }
}
```

The developer should replace the placeholder values with the current OpenAI Batch API prices for the selected model.

The tool should clearly label the result as an estimate, not a guaranteed final charge.

Why it is only an estimate:

* The tokenizer estimate may not perfectly match final billed tokens.
* Output length can vary from request to request.
* Failed and retried requests may change the final cost.
* Model pricing may change if the pricing config is outdated.

For output tokens, the tool should use a practical estimate. The first version can support a simple option such as:

```bash
--estimated-output-tokens-per-row 200
```

or read `max_output_tokens` / `max_tokens` from each request body if available.

Before starting the actual OpenAI batch submission, the tool should print the estimate and ask for confirmation if running interactively.

Example:

```text
Estimated batch cost: $123.45
Continue? [y/N]
```

For non-interactive usage, the tool can support:

```bash
--yes
```

This lets automated jobs run without a manual prompt.

### Step 4: Split the big file into smaller batch files

### Step 4: Split the big file into smaller batch files

The tool splits the large input JSONL file into smaller JSONL files.

For example, if the input has 1 million rows and each batch can contain 50,000 rows, the tool creates 20 smaller files.

Example:

```text
input.jsonl
  → shard-000001.jsonl
  → shard-000002.jsonl
  → shard-000003.jsonl
  → ...
  → shard-000020.jsonl
```

Each shard must respect OpenAI Batch API limits.

For the MVP, use safe defaults:

```text
Maximum rows per shard: 50,000
Maximum file size per shard: use a safe configurable limit
```

### Step 5: Upload each shard to OpenAI

For each shard file, the tool uploads it to OpenAI’s Files API with the purpose set to `batch`.

OpenAI returns a file ID.

The tool stores this file ID locally in a simple database or state file.

### Step 6: Create one OpenAI batch job per shard

For each uploaded file, the tool creates an OpenAI batch job.

OpenAI returns a batch ID.

The tool stores the batch ID.

This is important because later we need to check each batch status and download the result.

### Step 7: Track progress from the user's point of view

The tool checks each OpenAI batch job until it reaches a final state.

Internally, OpenAI reports progress and status per batch. However, the user should not have to think in terms of shards, internal files, or individual OpenAI batch IDs.

From the user's point of view, there is only one large input file.

Therefore, progress should be shown in terms of the original file:

```text
Total rows: 1,000,000
Processed rows: 625,000
Remaining rows: 375,000
Failed rows pending retry: 1,200
Progress: 62.5%
```

The tool can still store shard-level information internally, but it should hide that complexity from the main user-facing progress display.

A batch may internally be:

```text
validating
in_progress
finalizing
completed
failed
expired
cancelled
```

But the main user-facing status should be simpler:

```text
Status: running
Total rows: 1,000,000
Processed rows: 625,000
Remaining rows: 375,000
Progress: 62.5%
Estimated cost before run: $123.45
Current known completed rows: 625,000
```

If exact row-level progress is available from OpenAI batch status, the tool should use it.

If exact row-level progress is not available, the tool should provide a rough estimate based on completed batches and known shard sizes.

For example, if a shard has 50,000 rows and OpenAI only tells us whether the whole shard has completed, then the tool can estimate progress as:

```text
processed_rows = sum(rows in completed shards)
remaining_rows = total_rows - processed_rows
```

If OpenAI provides request counts for completed, failed, or in-progress work, the tool should use those counts to produce a better estimate.

The important requirement is that the user sees progress in terms of original input rows, not internal batch files.

For debugging, an advanced log can still show shard-level details, but the normal progress output should stay simple.

### Step 8: Download output files

When a batch completes, OpenAI provides an output file.

The tool downloads the output file for each completed batch.

Each downloaded output should be saved to the output bucket.

Example:

```text
s3://my-output-bucket/jobs/output-folder/shards/output/shard-000001.output.jsonl
s3://my-output-bucket/jobs/output-folder/shards/output/shard-000002.output.jsonl
```

### Step 9: Download and inspect error files

Some requests may fail.

OpenAI may provide an error file for failed rows.

The tool downloads error files and saves them to the output bucket.

Example:

```text
s3://my-output-bucket/jobs/output-folder/shards/error/shard-000001.error.jsonl
```

### Step 10: Retry failed requests

The tool should automatically retry failed requests when it makes sense.

For the MVP, keep retry logic simple.

Retry errors that look temporary, such as:

* Timeout.
* Rate limit.
* Server error.
* Temporary OpenAI failure.
* Network failure during upload or download.

Do not retry errors that are clearly permanent, such as:

* Invalid JSON.
* Missing required fields.
* Invalid model.
* Invalid API parameter.
* Request too large.

The tool should create a new retry JSONL file containing only retryable failed requests.

Example:

```text
retry-001.jsonl
```

Then it should submit that retry file as another OpenAI batch job.

For the MVP:

```text
Maximum retry attempts: 3
```

After 3 attempts, if a row still fails, it should be written to a final failed requests file.

### Step 11: Merge final successful outputs

After all original batches and retry batches are finished, the tool should merge all successful output files into one final output file.

Example:

```text
s3://my-output-bucket/jobs/output-folder/final_output.jsonl
```

For the MVP, the final output does not need to preserve the original input order.

It is enough that every result contains the original `custom_id`, because that lets us match the result back to the original row.

### Step 12: Write final failed requests file

If some requests still failed after retries, write them to:

```text
s3://my-output-bucket/jobs/output-folder/failed_requests.jsonl
```

Each failed row should include:

* `custom_id`
* original request
* final error message
* number of attempts

### Step 13: Write a manifest file

At the end, the tool should write a simple `manifest.json` file.

This file tells us what happened.

Example:

```json
{
  "status": "completed_with_errors",
  "input_uri": "s3://my-input-bucket/jobs/input.jsonl",
  "output_uri": "s3://my-output-bucket/jobs/output-folder/",
  "total_requests": 1000000,
  "successful_requests": 999850,
  "failed_requests": 150,
  "total_shards": 20,
  "retry_attempts_used": 3,
  "final_output_uri": "s3://my-output-bucket/jobs/output-folder/final_output.jsonl",
  "failed_requests_uri": "s3://my-output-bucket/jobs/output-folder/failed_requests.jsonl"
}
```

## 8. What We Are Not Building in Version 1

Do not build these in the first version:

* Web dashboard.
* User accounts.
* Email notifications.
* Slack notifications.
* Budget controls.
* Complex analytics.
* Kubernetes deployment.
* Multi-tenant SaaS features.
* Advanced prompt management.
* Billing system.
* Human review UI.
* Support for many different cloud providers.

The first version should stay boring and reliable.

## 9. MVP Interface

There are two acceptable options for the MVP.

### Option A: Command-line tool

Example:

```bash
batch-runner run \
  --input-uri s3://my-input-bucket/jobs/input.jsonl \
  --output-uri s3://my-output-bucket/jobs/output-folder/ \
  --endpoint /v1/responses
```

Then the terminal prints progress:

```text
Validating input file...
Found 1,000,000 valid requests.
Estimating token usage and cost...
Estimated input tokens: 320,000,000
Estimated output tokens: 80,000,000
Estimated batch cost: $123.45
Continue? [y/N]
Created internal batch files.
Submitted job to OpenAI Batch API.
Status: running
Total rows: 1,000,000
Processed rows: 250,000
Remaining rows: 750,000
Progress: 25%
Status: running
Total rows: 1,000,000
Processed rows: 625,000
Remaining rows: 375,000
Progress: 62.5%
Retrying 4,200 failed requests.
Retry pass 1 completed.
Merging outputs.
Done.
Final output: s3://my-output-bucket/jobs/output-folder/final_output.jsonl
```

### Option B: Simple HTTP API

Example:

```http
POST /jobs
```

Request:

```json
{
  "input_uri": "s3://my-input-bucket/jobs/input.jsonl",
  "output_uri": "s3://my-output-bucket/jobs/output-folder/",
  "endpoint": "/v1/responses"
}
```

Response:

```json
{
  "job_id": "job_abc123",
  "status": "running"
}
```

Then the user can check:

```http
GET /jobs/job_abc123
```

Response:

```json
{
  "job_id": "job_abc123",
  "status": "running",
  "total_rows": 1000000,
  "processed_rows": 625000,
  "remaining_rows": 375000,
  "failed_rows_pending_retry": 1200,
  "progress_percent": 62.5,
  "estimated_cost_usd": 123.45
}
```

For the fastest first version, the command-line tool is probably easier.

The HTTP API can be added after the core pipeline works.

## 10. State Storage

The tool needs to remember what it has done.

For the MVP, use SQLite or a local state file.

It should store:

* Main job ID.
* Input URI.
* Output URI.
* Total row count.
* Estimated input tokens.
* Estimated output tokens.
* Estimated cost.
* Processed row count.
* Remaining row count.
* Shard file paths.
* OpenAI file IDs.
* OpenAI batch IDs.
* Batch statuses.
* Retry attempts.
* Output file paths.
* Error file paths.

This matters because batch jobs can take hours. If the server restarts, the tool should be able to continue instead of starting from zero.

A simple SQLite database is good enough for the first version.

## 11. Output Folder Structure

The output bucket should contain everything needed to inspect the job later.

Example:

```text
s3://my-output-bucket/jobs/output-folder/
  manifest.json
  final_output.jsonl
  failed_requests.jsonl
  validation_errors.jsonl
  shards/
    input/
      shard-000001.jsonl
      shard-000002.jsonl
    output/
      shard-000001.output.jsonl
      shard-000002.output.jsonl
    error/
      shard-000001.error.jsonl
      shard-000002.error.jsonl
  retries/
    retry-001.input.jsonl
    retry-001.output.jsonl
    retry-001.error.jsonl
```

The output folder should be predictable and easy to inspect manually.

## 12. Important Engineering Requirements

### Stream large files

Do not load the full input file into memory.

A file with 1 million requests can be large. The tool should process it line by line.

### Be restart-safe

If the process crashes or the server restarts, we should not lose everything.

The tool should save state after each important step.

For example:

* After creating a shard.
* After uploading a shard to OpenAI.
* After creating a batch.
* After downloading an output file.
* After creating a retry file.

### Avoid duplicate submissions

If a shard has already been submitted to OpenAI, the tool should not submit it again after restart.

This is why we store OpenAI file IDs and batch IDs.

### Keep logs simple

The tool should print useful progress logs.

Example:

```text
[2026-04-29 10:00] Validating input
[2026-04-29 10:05] Created shard 1 with 50,000 rows
[2026-04-29 10:12] Created OpenAI batch batch_abc123 for shard 1
[2026-04-29 18:30] Shard 1 completed
[2026-04-29 18:31] Downloaded output for shard 1
```

Do not log full request bodies unless needed for debugging.

## 13. Configuration

The MVP can use environment variables.

Example:

```text
OPENAI_API_KEY=...
S3_ENDPOINT_URL=...
S3_REGION=...
S3_ACCESS_KEY_ID=...
S3_SECRET_ACCESS_KEY=...
MAX_REQUESTS_PER_SHARD=50000
MAX_RETRY_ATTEMPTS=3
SQLITE_DB_PATH=./batch_runner_state.db
PRICING_CONFIG_PATH=./pricing.json
DEFAULT_ESTIMATED_OUTPUT_TOKENS_PER_ROW=200
```

## 14. Suggested Simple Tech Stack

The simplest implementation is probably Python.

Recommended:

* Python
* OpenAI Python SDK
* Boto3 for S3-compatible buckets
* SQLite for local state
* Click or Typer for command-line interface
* `tiktoken` or the appropriate tokenizer for estimating token usage

No Kubernetes is needed.

No complex deployment is needed.

It can run on one server as a normal Python process.

Optional later:

* FastAPI if we want an HTTP API.
* Postgres if SQLite becomes too limited.
* Redis or a queue if we need multiple workers.

But these are not required for the first version.

## 15. First Version Acceptance Test

The first version is successful when this works:

1. Put a large JSONL file in an S3 bucket.
2. Run one command with input and output bucket paths.
3. The tool validates the file.
4. The tool estimates input tokens, output tokens, and total cost before running.
5. The user can review the estimated cost before submitting the job.
6. The tool splits the file into multiple shards internally.
7. The tool submits all shards to OpenAI Batch API.
8. The tool tracks progress in terms of total original input rows, processed rows, and remaining rows.
9. The tool downloads outputs and errors.
10. The tool retries failed requests up to 3 times.
11. The tool writes one final output JSONL file to the output bucket.
12. The tool writes one failed requests file if anything still failed.
13. The tool writes one manifest file.
14. The user never has to manually manage OpenAI batch IDs or internal shard files.

## 16. The Core Promise

The final tool should let us say:

```text
Give me a huge JSONL file in a bucket.
Give me an output bucket path.
I will handle the OpenAI Batch API mess for you.
```

That is the whole product.

It is not a big platform.

It is not a dashboard.

It is not a workflow engine.

It is just a reliable self-hosted batch runner that turns one large bucket file into one final bucket output file, while hiding the annoying parts of OpenAI batch processing.

