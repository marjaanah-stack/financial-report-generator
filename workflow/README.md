# Workflow File Placeholder

Place your exported n8n workflow JSON file here.

## How to Export from n8n

1. Open your "Financial Report v2" workflow in n8n
2. Click the three dots menu (⋮) or Settings icon (top right)
3. Click **"Download"**
4. Save the file as: `financial-report-FINAL-AUTOMATED.json`
5. Move or copy it to this `workflow/` directory

## Important Notes

- **Credentials are NOT included** in exported workflows (this is by design for security)
- The JSON file contains your workflow structure, node configurations, and connections
- Anyone importing this file will need to configure their own credentials
- File size should be around 20-50 KB

## Verifying Your Export

Open the JSON file in a text editor and verify:
- ✅ Contains `"nodes":` section with 5 nodes
- ✅ Contains `"connections":` section
- ✅ No credential values (should see credential IDs only)
- ✅ Workflow name matches

## Ready to Push to GitHub?

Once you've placed the JSON file here:

```bash
git add workflow/financial-report-FINAL-AUTOMATED.json
git commit -m "Add n8n workflow file"
git push origin main
```
