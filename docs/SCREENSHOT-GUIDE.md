# Screenshot Guide

Detailed instructions for capturing all required screenshots for the GitHub repository.

---

## Why Screenshots Matter

Screenshots help others:
- Understand the workflow visually
- Verify their setup matches yours
- Troubleshoot configuration issues
- See expected outputs

---

## Required Screenshots

### 1. Workflow Overview
**File:** `screenshots/workflow-overview.png`

**What to capture:**
- Full n8n workflow canvas
- All 5 nodes visible and connected:
  1. Schedule Trigger
  2. Get row(s) in sheet
  3. Aggregate
  4. Basic LLM Chain (with OpenAI Chat Model sub-node)
  5. Send a message (Slack)

**How to capture:**
1. Open your workflow in n8n editor
2. Zoom out (Ctrl + Scroll or View menu) until all nodes fit
3. Make sure node names are readable
4. Take screenshot (Windows: Win+Shift+S, Mac: Cmd+Shift+4)
5. Crop to show just the workflow canvas
6. Save as `workflow-overview.png`

**Quality checklist:**
- [ ] All 5 nodes visible
- [ ] Connection lines clearly shown
- [ ] Node labels readable
- [ ] Green checkmarks visible (showing successful execution)
- [ ] No sensitive data visible

---

### 2. Google Sheets Data
**File:** `screenshots/google-sheets-data.png`

**What to capture:**
- Your Google Sheet with financial data
- Headers (Row 1) clearly visible
- At least 6 rows of sample data
- Columns A through G visible

**How to capture:**
1. Open your "Finance AI - Company Data" Google Sheet
2. Click on cell A1 to highlight it
3. Scroll to show rows 1-7 and columns A-G
4. Take screenshot of the sheet area (not browser chrome)
5. Save as `google-sheets-data.png`

**Quality checklist:**
- [ ] Headers clearly visible
- [ ] All 7 columns (A-G) shown
- [ ] At least 6 data rows visible
- [ ] Numbers clearly readable
- [ ] Sheet name visible at bottom tab

---

### 3. Slack Output
**File:** `screenshots/slack-output.png`

**What to capture:**
- The actual AI-generated financial report in Slack
- Full message including header and footer
- Slack channel name visible

**How to capture:**
1. Open your Slack workspace
2. Navigate to the channel where reports are posted
3. Scroll to the most recent report message
4. Take screenshot showing:
   - Channel name at top
   - Full message content
   - Timestamp
5. Save as `slack-output.png`

**Quality checklist:**
- [ ] Full message visible (including emoji header)
- [ ] AI analysis text readable
- [ ] Footer showing "AI-Generated" visible
- [ ] Channel name shown
- [ ] No other sensitive messages in view

---

## Node Configuration Screenshots

**Directory:** `screenshots/n8n-nodes/`

For each of these, click the node in n8n to open its settings panel, then screenshot the settings:

### 4. Schedule Trigger Configuration
**File:** `screenshots/n8n-nodes/schedule-config.png`

**What to capture:**
1. Click Schedule Trigger node
2. Settings panel opens on right
3. Capture showing:
   - Trigger Interval: Days
   - Days Between Triggers: 30
   - Trigger at Hour: 9
   - Trigger at Minute: 0
   - Timezone setting

**Quality checklist:**
- [ ] All schedule settings visible
- [ ] Values clearly readable
- [ ] Node name visible at top

---

### 5. Google Sheets Configuration
**File:** `screenshots/n8n-nodes/sheets-config.png`

**What to capture:**
1. Click "Get row(s) in sheet" node
2. Settings panel opens
3. Capture showing:
   - Credential connected (dropdown showing credential name)
   - Document selection showing your sheet
   - Sheet name (Sheet1)
   - Operation type

**Quality checklist:**
- [ ] Credential name visible
- [ ] Document/Sheet name visible
- [ ] All dropdowns shown with selections
- [ ] No sensitive credential details visible

---

### 6. Aggregate Configuration
**File:** `screenshots/n8n-nodes/aggregate-config.png`

**What to capture:**
1. Click "Aggregate" node
2. Settings panel opens
3. Capture showing:
   - Aggregate setting: "Aggregate Into Single Item"
   - Full parameters section

**Quality checklist:**
- [ ] Aggregate type clearly visible
- [ ] Parameters section shown
- [ ] Node title visible

---

### 7. Basic LLM Chain Configuration
**File:** `screenshots/n8n-nodes/ai-config.png`

**What to capture:**
1. Click "Basic LLM Chain" node
2. Settings panel opens
3. Capture showing:
   - Source for Prompt: "Define below"
   - First few lines of prompt text (don't need full prompt)
   - Model configuration at bottom

**Quality checklist:**
- [ ] Source setting visible
- [ ] Prompt preview visible
- [ ] Model reference shown
- [ ] Settings button/area visible

---

### 8. Slack Configuration
**File:** `screenshots/n8n-nodes/slack-config.png`

**What to capture:**
1. Click "Send a message" node
2. Settings panel opens
3. Capture showing:
   - Credential connected
   - Channel selection
   - Message type
   - First few lines of message template

**Quality checklist:**
- [ ] Credential connected (name visible)
- [ ] Channel name visible
- [ ] Message template preview visible
- [ ] All main settings shown

---

## Optional: Execution View Screenshot

**File:** `screenshots/execution-view.png` (optional but helpful)

**What to capture:**
- The Executions tab showing successful workflow run
- Timing information
- All nodes showing green success status

**How to capture:**
1. After executing workflow, click "Executions" tab
2. Click on the most recent successful execution
3. View shows workflow with execution data
4. Take screenshot showing the full execution flow

---

## Screenshot Best Practices

### General Guidelines

**DO:**
✅ Use high resolution (at least 1920x1080)
✅ Crop to relevant area only
✅ Ensure text is readable (zoom if needed)
✅ Show successful states (green checkmarks)
✅ Use PNG format for clarity

**DON'T:**
❌ Include browser tabs/bookmarks
❌ Show personal information
❌ Include other workflows in view
❌ Use overly compressed JPEGs
❌ Show credential details (API keys, emails, etc.)

### Sanitizing Sensitive Data

If screenshots contain sensitive info:

1. **Use image editor** (Paint, Preview, Photoshop)
2. **Blur or black out:**
   - API keys
   - Email addresses
   - Real company names (if needed)
   - Actual financial figures (if using real data)
3. **Keep visible:**
   - Node connections
   - Setting names
   - Structure and flow
   - UI elements

### File Organization

```
screenshots/
├── workflow-overview.png           ← Full workflow
├── google-sheets-data.png          ← Sheet data
├── slack-output.png                ← Final output
└── n8n-nodes/                      ← Node configs
    ├── schedule-config.png
    ├── sheets-config.png
    ├── aggregate-config.png
    ├── ai-config.png
    └── slack-config.png
```

---

## Quick Screenshot Checklist

Use this checklist when taking screenshots:

- [ ] `workflow-overview.png` - All 5 nodes connected
- [ ] `google-sheets-data.png` - Sheet with 6+ rows
- [ ] `slack-output.png` - AI report in Slack
- [ ] `n8n-nodes/schedule-config.png` - Schedule settings
- [ ] `n8n-nodes/sheets-config.png` - Sheets node config
- [ ] `n8n-nodes/aggregate-config.png` - Aggregate settings
- [ ] `n8n-nodes/ai-config.png` - AI prompt config
- [ ] `n8n-nodes/slack-config.png` - Slack message config

---

## Adding Screenshots to GitHub

### Method 1: Direct Upload

1. Go to your GitHub repository
2. Navigate to `screenshots/` folder
3. Click "Upload files"
4. Drag and drop all screenshots
5. Commit changes

### Method 2: Via Git Command Line

```bash
# Navigate to your local repo
cd financial-report-generator

# Add screenshots
git add screenshots/

# Commit
git commit -m "Add workflow screenshots"

# Push to GitHub
git push origin main
```

### Method 3: GitHub Web Editor

1. Click on screenshot placeholder in README
2. Click "Edit" (pencil icon)
3. Drag screenshot into editor
4. GitHub auto-uploads and inserts

---

## Verifying Screenshot Links

After uploading, verify all images display:

1. View your README.md on GitHub
2. Scroll through and check each image loads
3. Click images to view full size
4. Fix any broken links

**Common issues:**
- Wrong file path in markdown
- File not uploaded
- File name doesn't match reference
- Case sensitivity (Linux servers)

---

## Updating Screenshots

**When to update:**
- Workflow changes significantly
- UI elements change
- Better quality screenshot available
- Fixing sanitization issues

**How to update:**
1. Take new screenshot
2. Use same filename
3. Upload (overwrites old)
4. Verify in GitHub

---

## Need Help?

**Screenshot tools:**
- Windows: Snipping Tool, Snip & Sketch
- Mac: Cmd+Shift+4
- Linux: Screenshot/Shutter
- Browser: Built-in developer tools

**Image editing:**
- Windows: Paint, Paint.NET
- Mac: Preview
- Cross-platform: GIMP, Photoshop
- Online: Photopea.com

**Issues?**
- Open GitHub issue
- Describe what you need
- Community can help
