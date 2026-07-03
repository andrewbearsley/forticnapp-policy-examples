# S3 MFA Delete: lifecycle-aware variant

This policy flags S3 buckets where MFA Delete is disabled AND the bucket has no enabled lifecycle rule with an `Expiration` action. Buckets whose object retention is already governed by an active lifecycle rule are excluded.

## What's in this folder

- [`query.yaml`](./query.yaml): the LQL query
- [`policy.yaml`](./policy.yaml): the policy definition (CLI users)

## How it works

The query joins each S3 bucket with its versioning configuration (to check MFA Delete) and uses a sub-query against `LW_CFG_AWS_S3_GET_BUCKET_LIFECYCLE_CONFIGURATION` to identify buckets with at least one rule where `Status = 'Enabled'` and an `Expiration` block is present. Buckets in that set are excluded from the result.

---

## Console walkthrough

### 1. Create the query

1. Sign in to your FortiCNAPP console.
2. Navigate to **Settings** (gear icon) > **Configuration** > **Policies**.
3. Click **Add Policy** in the top-right. The Add Policy dialog opens with a Query Builder section.
4. In the Query Builder, switch to **Manual entry** (or **Code editor**) and paste the contents of [`query.yaml`](./query.yaml)'s `queryText` block: the multi-line LQL starting with `{` and ending with `}`.
5. Set the **Query ID** to `Custom_AWS_S3_MFADeleteOff_NoLifecycle`.
6. Click **Validate / Preview Results** to confirm the query parses and returns rows. If it doesn't return anything, increase the time range to 24 hours.

### 2. Fill in the policy details

In the same Add Policy dialog:

| Field | Value |
|---|---|
| Title | `S3 MFA Delete disabled and no active lifecycle rule` |
| Policy Type | `Violation` |
| Severity | `Medium` |
| Enabled | Off (leave disabled until validated) |
| Alert Enabled | Off |
| Description | See `description` in [`policy.yaml`](./policy.yaml) |
| Remediation | See `remediation` in [`policy.yaml`](./policy.yaml) |

Click **Save**. The new policy gets a generated ID of the form `<account-name>-default-<n>`.

### 3. Add the policy to your compliance framework

1. Navigate to **Settings** > **Configuration** > **Frameworks**.
2. Open the framework you want to extend, or create a new custom framework.
3. Use **Add Policy** or the equivalent control inside the framework editor and select the new policy.
4. Map the policy to whichever section / control of the framework is appropriate.
5. Save the framework.

Reference: <a href="https://docs.fortinet.com/document/forticnapp/latest/administration-guide/348624/managing-policy-frameworks" target="_blank">FortiCNAPP: Managing Policy Frameworks</a>.

### 4. Validate, then enable

1. Back in **Settings** > **Configuration** > **Policies**, search for your new policy and open it.
2. Click **Preview Results** (or run the underlying query) and review the flagged buckets. Confirm they are the buckets you expect.
3. When satisfied, toggle **Enabled** on. Optionally enable alerts.

---

## CLI alternative

If you'd rather provision this via the `lacework` CLI:

```bash
lacework query create  -f query.yaml
lacework policy create -f policy.yaml

# After review:
lacework policy enable <generated-policy-id>
```

Reference: <a href="https://docs.fortinet.com/document/forticnapp/latest/cli-reference" target="_blank">FortiCNAPP: CLI Reference</a>.
