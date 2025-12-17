# Screenshots Placeholder

This directory should contain the following screenshots. See [docs/SCREENSHOT-GUIDE.md](../docs/SCREENSHOT-GUIDE.md) for detailed instructions.

## Required Files

1. `workflow-overview.png` - Full n8n workflow canvas showing all nodes
2. `google-sheets-data.png` - Google Sheet with sample financial data
3. `slack-output.png` - AI-generated report in Slack

## Sub-directory: n8n-nodes/

Node configuration screenshots:
- `schedule-config.png` - Schedule Trigger settings
- `sheets-config.png` - Google Sheets node configuration
- `aggregate-config.png` - Aggregate node settings
- `ai-config.png` - Basic LLM Chain prompt configuration
- `slack-config.png` - Slack message configuration

## Taking Screenshots

Follow the comprehensive guide in `docs/SCREENSHOT-GUIDE.md` for:
- Exact steps for each screenshot
- What to include/exclude
- Quality requirements
- How to sanitize sensitive data

## Quick Checklist

Before pushing to GitHub, verify you have:

- [ ] `workflow-overview.png`
- [ ] `google-sheets-data.png`
- [ ] `slack-output.png`
- [ ] `n8n-nodes/schedule-config.png`
- [ ] `n8n-nodes/sheets-config.png`
- [ ] `n8n-nodes/aggregate-config.png`
- [ ] `n8n-nodes/ai-config.png`
- [ ] `n8n-nodes/slack-config.png`

## Adding Screenshots

Place all screenshot files in this directory, then:

```bash
git add screenshots/
git commit -m "Add workflow screenshots"
git push origin main
```

## Note

Until screenshots are added, the README.md will show broken image links. This is normal - add the screenshots to fix.
