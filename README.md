# Salesforce Flow Review LLM (Prompt Pack)

An open, **instructions-only** prompt for reviewing Salesforce Flows for **quality**, **performance**, **security**, and **governance**.

## Quick Start

1. Install the Google Chrome extension **Salesforce Flow Metadata Downloader**:
   - https://chromewebstore.google.com/detail/salesforce-flow-metadata/bdonpnepbmgmhgciooglhfdnoepfnpkp
2. In **Salesforce Setup → Flows**, open the Flow you want to review and use the extension to **export/copy the Flow metadata (XML)**.
3. Open your preferred **LLM / Custom GPT builder**.
4. Copy the contents of **`PROMPT.md`** into the model’s **System / Instructions** field.
5. Start a chat with a starter prompt like the one below and paste the Flow XML when asked.

### Starter Prompt (copy/paste)

> Review this Salesforce Flow using the rubric in your system instructions. Input will be Flow Metadata API XML. Produce the required Markdown report (scope summary, context table, results table, prioritized fix plan). I will paste the Flow XML next.

## Repo Contents

- **`PROMPT.md`** — the system instructions (copy/paste into your LLM).
- **`LICENSE`** — MIT License.

## License

MIT — see **`LICENSE`**.
