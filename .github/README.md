<!-- Generated from README.md by AceDataCloud/Index plans/plugin-readme-audit/render_channel_readmes.py. -->

# Midjourney for Dify

Generate images with Midjourney, edit or describe existing images, and retrieve the resulting files.

[Simplified Chinese](README_zh_Hans.md) · [Service and pricing](https://platform.acedata.cloud/services/d87e5e99-b797-4ade-9e73-b896896b0461?utm_source=github&utm_medium=referral&utm_campaign=evergreen)

> **Generate your first image.** Install the plugin and configure your Ace API key. [Import the example workflow](https://raw.githubusercontent.com/AceDataCloud/MidjourneyDify/v0.1.2/docs/quickstart.dify.yml) in Studio, select your credential, and choose **Test Run**. Open the image link in `media_urls`. If the task is pending, look up the original `task_id`.

## 1. Install

### Install from Dify Marketplace

Open [Midjourney](https://marketplace.dify.ai/plugin/acedatacloud/midjourney) in Dify Marketplace, select **Install**, and choose your workspace.

### Install a local package

If your workspace allows local packages, download the `.difypkg` from [GitHub Releases](https://github.com/AceDataCloud/MidjourneyDify/releases/latest). In Dify, choose **Plugins → Install Plugins → Local Package** and upload the file.

The plugin needs outbound HTTPS access to `api.acedata.cloud`.

![Installed plugin in Dify](https://raw.githubusercontent.com/AceDataCloud/MidjourneyDify/69ee2ae3ebc005adad09872690b9808df3609505/_assets/tutorial/01-installed.png)

## 2. Get an API key with the correct access

1. Sign in at [Ace Data Cloud → Applications](https://platform.acedata.cloud/console/applications?utm_source=github&utm_medium=referral&utm_campaign=evergreen).
2. Find **General Application**. If it is missing, choose **Initialize General Application**. Its API key can access multiple services your account is entitled to use. A service-specific key is limited to that service. Before the first run, check **Midjourney** access and current pricing and balance. **Midjourney** access is restricted; this integration requires an application that already has access.
3. If the **General Application** card shows no key, select **Create API Key** first. Then click the copy icon marked **1** below to reuse the selected key. To create a separate Dify key, click **Manage Keys** marked **2**, then **Create**.

![Copy an existing API key or open Manage Keys](https://raw.githubusercontent.com/AceDataCloud/MidjourneyDify/69ee2ae3ebc005adad09872690b9808df3609505/_assets/tutorial/get-api-key-en.png)

4. For a separate key created through **Manage Keys**, give it a name, such as `Dify`. Set expiration and usage/API restrictions only as needed, then click **Create**. Return to the key list or application card and copy the key. If **Allowed APIs** is enabled, include both the generation and task-query APIs used here: `/midjourney/imagine`, `/midjourney/tasks`.

Copy only the token string. Do not add `Bearer `, quotation marks, or the screenshot's redacted characters. A platform management token (for example, a `platform-...` token) is not the generation API key this plugin expects. Confirm service access and a sufficient balance before the first run.

## 3. Authorize Midjourney in Dify

1. Open **Integrations → Tools → Tool Plugin → Midjourney**.
2. Click **API Key Authorization Configuration**. If an authorization already exists, click **1 Authorization** first, then the configuration button.
3. Enter an **Authorization Name**, such as `Ace Data Cloud`, and paste the copied token into **Ace Data Cloud Bearer Token**.
4. Choose who may use the credential and click **Save**. Never put a key in a prompt or workflow export.

![Dify tool authorization dialog](https://raw.githubusercontent.com/AceDataCloud/MidjourneyDify/69ee2ae3ebc005adad09872690b9808df3609505/_assets/tutorial/02-authorize.png)

## 4. Build your first Workflow

Open **Studio → Create → Create from Blank → Workflow**, name it, and create this path by dragging from each node's right connector to the next node:

**Start → Midjourney Imagine → Midjourney Retrieve Task → Output**.

Use the **+** button to add a **Tool**, select this plugin, and choose the exact action above. Rename the generation node **Midjourney** and the query node **Retrieve completed task** to match the screenshots. Leave Start inputs empty for this fixed first example. Keep **Retry on Failure** off on the generation node.

![Workflow connections](https://raw.githubusercontent.com/AceDataCloud/MidjourneyDify/69ee2ae3ebc005adad09872690b9808df3609505/_assets/tutorial/03-workflow.png)

Select **Midjourney Imagine** and set these fields. Leave unmentioned optional fields empty.

| Dify field | First-run value |
|---|---|
| Version (`version`) | `8.2` |
| Action (`action`) | `generate` |
| Mode (`mode`) | `fast` |

**Prompt** (`prompt`):

```text
A teal ceramic cube on a cream background, studio product photograph --ar 1:1
```

This example uses the default **Version** `8.2`. For V9, select `9` in **Midjourney Imagine** and choose `fast` or `relax`. You can enable **Thinking** or **Draft**. Leave **Quality** empty and use **HD** for a higher-resolution generation. Version, mode and options affect the price. [Service pricing](https://platform.acedata.cloud/services/d87e5e99-b797-4ade-9e73-b896896b0461?utm_source=github&utm_medium=referral&utm_campaign=evergreen)

Upscales and variations use the image ID from an earlier result and are billed separately.

![Fill the generation or search parameters](https://raw.githubusercontent.com/AceDataCloud/MidjourneyDify/69ee2ae3ebc005adad09872690b9808df3609505/_assets/tutorial/03-configure.png)

## 5. Wait for the same task and map the result

Select **Midjourney Retrieve Task**. In **Task ID**, click the variable picker (or type `/`) and choose **Midjourney → task_id**. It must be the output variable from the generation node, not its name typed as plain text. Set **Wait up to seconds** to `240`; leave Trace ID empty for this example.

![Task ID variable binding](https://raw.githubusercontent.com/AceDataCloud/MidjourneyDify/69ee2ae3ebc005adad09872690b9808df3609505/_assets/tutorial/04-task-id.png)

Select **Output**, click **+** to add output fields, and choose the variables below from **Retrieve completed task**:

| Output name | Select from query node | Type |
|---|---|---|
| status | status | String |
| success | success | Boolean |
| task_id | task_id | String |
| media_urls | media_urls | Array[String] |
| result | result | Object |

![Map the query outputs](https://raw.githubusercontent.com/AceDataCloud/MidjourneyDify/69ee2ae3ebc005adad09872690b9808df3609505/_assets/tutorial/05-output.png)

Click **Test Run → Start Run**. Generation may finish before the bounded wait expires; otherwise `status=pending` is normal. **Do not rerun the whole workflow while it is pending**, because that submits a new generation. Copy its task ID and create a separate **Start → Midjourney Retrieve Task → Output** workflow with that ID and a wait of 0 or 240. Query the same ID until `status=succeeded` and `success=true`; then open the links in `media_urls`. A green Dify workflow alone is not proof that the service task finished.

## 6. Check the expected output

A completed result has this shape (the URL below illustrates the field; use your own returned URL):

```json
{
  "status": "succeeded",
  "success": true,
  "media_urls": [
    "https://.../result.png"
  ]
}
```

![Actual completed Dify result](https://raw.githubusercontent.com/AceDataCloud/MidjourneyDify/69ee2ae3ebc005adad09872690b9808df3609505/_assets/tutorial/06-result.png)

Actual run example; your task ID and media URL will differ.

## Troubleshooting

| What you see | What to do |
|---|---|
| Authorization fails / 401 or 403 | Copy the full API token, remove `Bearer `, check service access, balance, expiration and Allowed APIs. |
| Invalid parameter / 400 | Choose Generate with a prompt and a supported version and mode. Supply an existing task or image only for the matching edit or variation. |
| `pending` or an empty media list | Query the same task ID again. Never regenerate just to poll. |
| HTTP 429 | Wait, reduce concurrency and check service limits; do not enable automatic paid retries. |
| Timeout / 5xx / failed task | Inspect the original task or request history before resubmitting. Contact support with task/trace ID, never your key. |
| Media link will not load | Check the task is terminal and the returned link is accessible from the Dify server/browser. |

## Privacy, cost and support

The free plugin sends your chosen inputs and token to `api.acedata.cloud`; API calls follow current service pricing. Keys stay in Dify credential storage. See [Privacy](https://github.com/AceDataCloud/MidjourneyDify/blob/main/PRIVACY.md). Only submit content you have permission to process.

[Source](https://github.com/AceDataCloud/MidjourneyDify) · [Report a problem](https://github.com/AceDataCloud/MidjourneyDify/issues) · dev@acedata.cloud · [Advanced capabilities](https://github.com/AceDataCloud/MidjourneyDify/blob/main/CAPABILITIES.md). Development and test evidence live in the source repository, separate from this first-run guide.
