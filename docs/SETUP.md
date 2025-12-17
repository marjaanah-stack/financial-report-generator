# Setup Instructions

Complete step-by-step guide to deploy the Financial Report Generator.

## Table of Contents
- [Prerequisites](#prerequisites)
- [Google Cloud Setup](#google-cloud-setup)
- [Google Sheets Setup](#google-sheets-setup)
- [OpenAI Setup](#openai-setup)
- [Slack Setup](#slack-setup)
- [n8n Workflow Import](#n8n-workflow-import)
- [Testing](#testing)
- [Activation](#activation)

---

## Prerequisites

Before starting, ensure you have:

- [ ] n8n account (cloud at app.n8n.cloud or self-hosted)
- [ ] Google Cloud Platform account
- [ ] OpenAI account with API access
- [ ] Slack workspace admin access
- [ ] Basic understanding of APIs and credentials

**Estimated setup time:** 30-45 minutes

---

## Google Cloud Setup

### Step 1: Create Service Account

1. Go to [Google Cloud Console](https://console.cloud.google.com)
2. Create a new project (or select existing)
3. Navigate to **IAM & Admin** → **Service Accounts**
4. Click **Create Service Account**
5. Name it: `n8n-finance-automation`
6. Click **Create and Continue**
7. Skip role assignment (click Continue)
8. Click **Done**

### Step 2: Generate JSON Key

1. Click on your newly created service account
2. Go to **Keys** tab
3. Click **Add Key** → **Create new key**
4. Select **JSON** format
5. Click **Create**
6. Save the downloaded JSON file securely (you'll need this for n8n)

### Step 3: Enable APIs

1. Go to **APIs & Services** → **Library**
2. Search for and enable:
   - Google Sheets API
   - Google Drive API

---

## Google Sheets Setup

### Step 1: Create Financial Data Sheet

1. Go to [Google Sheets](https://sheets.google.com)
2. Create a new blank spreadsheet
3. Name it: **"Finance AI - Company Data"**

### Step 2: Add Data Structure

**In Row 1 (Headers), add these columns:**

| A | B | C | D | E | F | G |
|---|---|---|---|---|---|---|
| Month | Revenue | COGS | Operating_Expenses | Net_Income | Cash_Balance | AR_Balance |

**Starting in Row 2, add your financial data.** Example:

```
Jan-2024  450000  180000  120000  150000  850000  125000
Feb-2024  480000  192000  125000  163000  920000  135000
Mar-2024  520000  208000  130000  182000  995000  142000
Apr-2024  495000  198000  135000  162000  1050000 138000
May-2024  510000  204000  128000  178000  1115000 145000
Jun-2024  535000  214000  132000  189000  1185000 151000
```

### Step 3: Share with Service Account

1. Click **Share** button (top right)
2. Paste your service account email:
   - Format: `n8n-finance-automation@your-project.iam.gserviceaccount.com`
3. Set permission to **Editor**
4. **Uncheck** "Notify people"
5. Click **Share**

### Step 4: Note the Sheet ID

From your browser URL:
```
https://docs.google.com/spreadsheets/d/COPY-THIS-PART/edit
                                        ↑
                                   Sheet ID
```

Save this ID - you'll need it for n8n configuration.

---

## OpenAI Setup

### Step 1: Create API Key

1. Go to [OpenAI Platform](https://platform.openai.com/api-keys)
2. Log in to your account
3. Click **Create new secret key**
4. Name it: `n8n-financial-reports`
5. **Copy the key immediately** (starts with `sk-...`)
6. Save it securely (it won't be shown again)

### Step 2: Add Billing (if needed)

1. Go to [Billing](https://platform.openai.com/account/billing)
2. Add payment method
3. Set usage limits to control costs

**Expected monthly cost:** ~$2-5 for monthly reports (depending on usage)

---

## Slack Setup

### Step 1: Create Report Channel

1. Open your Slack workspace
2. Create a new channel: `#finance-reports` (or use existing)
3. Note the channel name

### Step 2: Get Workspace Ready

You'll authorize Slack connection directly in n8n (OAuth2), so no additional setup needed here.

---

## n8n Workflow Import

### Step 1: Import Workflow File

1. Open your n8n instance
2. Go to **Workflows** page
3. Click **Import from File**
4. Select `workflow/financial-report-FINAL-AUTOMATED.json` from this repo
5. The workflow will open in the editor

### Step 2: Configure Google Sheets Credential

1. Click on **Get row(s) in sheet** node
2. Under **Credential to connect with**, click the dropdown
3. Click **Create New Credential**
4. Select **Service Account**
5. Paste your entire JSON key file contents
6. Click **Save**

### Step 3: Configure Google Sheets Node

1. **Document**: Select your Google Sheet by name or paste Sheet ID
2. **Sheet**: Select `Sheet1` (or your sheet name)
3. Click **Execute node** to test - you should see your data

### Step 4: Configure OpenAI Credential

1. Click on **OpenAI Chat Model** node (the sub-node under Basic LLM Chain)
2. Click **Credential to connect with**
3. Click **Create New Credential**
4. Paste your OpenAI API key
5. Click **Save**

### Step 5: Configure Basic LLM Chain

1. Click on **Basic LLM Chain** node
2. Verify **Source for Prompt** is set to **Define below**
3. Verify the prompt is present (should be already configured)
4. Model should show your OpenAI credential

### Step 6: Configure Slack Credential

1. Click on **Send a message** node
2. Click **Credential to connect with**
3. Click **Create New Credential**
4. Select **Slack OAuth2**
5. Click **Connect my account**
6. Authorize n8n to access your Slack workspace
7. Click **Save**

### Step 7: Configure Slack Node

1. **Send Message To**: Select your `#finance-reports` channel
2. **Message Type**: Keep as **Simple Text Message**
3. The message template should already be configured

---

## Testing

### Test the Complete Flow

1. Make sure all nodes are configured and credentials saved
2. Click **Execute workflow** button (bottom of screen)
3. Watch all nodes turn green with checkmarks
4. Check your Slack channel - you should see the AI-generated report!

**If any node fails:**
- Click on the failed node (shows in red/orange)
- Read the error message in the output panel
- See [TROUBLESHOOTING.md](./TROUBLESHOOTING.md) for common issues

---

## Activation

### Enable Automatic Scheduling

1. Look at the top right of the workflow editor
2. Find the **Inactive** toggle
3. Click it to turn **Active**
4. The workflow will now run automatically every 30 days at 9 AM

### Verify Schedule Settings

Click on **Schedule Trigger** node to confirm:
- **Trigger Interval**: Days
- **Days Between Triggers**: 30
- **Trigger at Hour**: 9
- **Trigger at Minute**: 0
- **Timezone**: Your local timezone

---

## Next Steps

✅ **Setup complete!** Your workflow is now running automatically.

**Recommended actions:**

1. **Export a backup:**
   - Click three dots (⋮) → Download
   - Save the JSON file somewhere safe

2. **Monitor first run:**
   - Check Slack in 30 days (or trigger manually to test)
   - Review the AI analysis quality

3. **Customize for your needs:**
   - See [CUSTOMIZATION.md](./CUSTOMIZATION.md) for ideas
   - Adjust schedule frequency if needed
   - Enhance AI prompts for deeper analysis

---

## Support

**Issues during setup?**
- Check [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)
- Open a GitHub issue with details
- Share error screenshots for faster help

**Setup successful?**
- ⭐ Star the repo
- Share your customizations
- Help others in GitHub discussions
