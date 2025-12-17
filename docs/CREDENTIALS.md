# Credentials Configuration Guide

Detailed reference for each credential type used in the workflow.

---

## Google Service Account

### What It Does
Allows n8n to read data from your Google Sheets without requiring manual OAuth login each time.

### Required Scopes
- `https://www.googleapis.com/auth/spreadsheets` (Read/Write Sheets)
- `https://www.googleapis.com/auth/drive.readonly` (Read Drive files)

### Configuration in n8n

**Credential Type:** `Google Service Account API`

**Fields:**
- **Service Account Email**: Auto-populated from JSON
- **Private Key**: The full private key from your JSON file (including `-----BEGIN PRIVATE KEY-----` and `-----END PRIVATE KEY-----`)

**JSON File Structure:**
```json
{
  "type": "service_account",
  "project_id": "your-project-id",
  "private_key_id": "key-id",
  "private_key": "-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n",
  "client_email": "n8n-finance-automation@project.iam.gserviceaccount.com",
  "client_id": "123456789",
  "auth_uri": "https://accounts.google.com/o/oauth2/auth",
  "token_uri": "https://oauth2.googleapis.com/token",
  "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
  "client_x509_cert_url": "https://www.googleapis.com/robot/v1/metadata/x509/...",
  "universe_domain": "googleapis.com"
}
```

### Testing
After adding credential:
1. Go to Google Sheets node
2. Try selecting your sheet from the dropdown
3. If sheets appear → credential works ✅

### Common Issues
- **403 Forbidden**: Sheet not shared with service account email
- **404 Not Found**: Wrong Sheet ID
- **Invalid Key**: Private key not copied completely (check for line breaks)

---

## OpenAI API

### What It Does
Enables the AI analysis capabilities using GPT-4.

### Required Access
- OpenAI account with billing enabled
- API key with permissions for chat completions

### Configuration in n8n

**Credential Type:** `OpenAI API`

**Fields:**
- **API Key**: Your OpenAI secret key (starts with `sk-...`)
- **Organization ID**: (Optional - leave blank unless you have specific org)

### Cost Estimation

**Per report (typical):**
- Input tokens: ~1,500 tokens ($0.0045 with GPT-4)
- Output tokens: ~500 tokens ($0.015 with GPT-4)
- **Total per report: ~$0.02**

**Monthly cost (30-day schedule):**
- ~$0.02 per execution
- **Total: Less than $1/month**

### Model Selection
- **gpt-4o**: Latest, fastest, cheapest
- **gpt-4-turbo**: Balanced performance
- **gpt-4**: Original, most expensive

**Recommendation:** Use `gpt-4o` for best value

### Testing
After adding credential:
1. Execute the Basic LLM Chain node
2. Check output for AI-generated text
3. If you see analysis → credential works ✅

### Common Issues
- **401 Unauthorized**: Invalid API key
- **429 Rate Limit**: Too many requests (add delays between tests)
- **Insufficient Quota**: Add billing method or top up balance

### Security Best Practices
- Never commit API keys to Git
- Rotate keys every 90 days
- Set usage limits in OpenAI dashboard
- Monitor usage regularly

---

## Slack OAuth2

### What It Does
Allows n8n to post messages to your Slack channels automatically.

### Required Permissions
When authorizing, n8n requests:
- `chat:write` - Post messages
- `channels:read` - List public channels
- `groups:read` - List private channels

### Configuration in n8n

**Credential Type:** `Slack OAuth2`

**Setup:**
1. Click "Create New Credential"
2. Select "Slack OAuth2"
3. Click "Connect my account"
4. Browser opens → Sign in to Slack
5. Authorize n8n to access workspace
6. Credential is saved automatically

### OAuth Flow
```
User clicks "Connect" 
  → Redirects to Slack
    → User authorizes
      → Slack redirects back to n8n
        → n8n saves access token
          → Ready to use!
```

### Testing
After authorization:
1. Select a channel in Slack node dropdown
2. Execute the workflow
3. Check Slack channel for message
4. If message appears → credential works ✅

### Common Issues
- **Channel not appearing**: Bot not added to private channels
- **403 Forbidden**: Missing permissions (re-authorize)
- **Invalid Token**: Token expired (re-connect account)

### Adding Bot to Private Channels
If using private channel:
1. Go to Slack channel
2. Click channel name → Settings → Integrations
3. Add the n8n app/bot

### Security Notes
- Tokens stored encrypted in n8n
- Revoke access via Slack admin panel if needed
- Re-authorize if you change workspaces

---

## Credential Management Best Practices

### Storage
- **n8n Cloud**: Credentials encrypted at rest
- **Self-hosted**: Use environment variables for sensitive data
- **Never**: Store credentials in workflow JSON (they're excluded on export)

### Backup Strategy
- Export workflow JSON (credentials automatically excluded)
- Store credential values separately in password manager
- Document which credentials are needed

### Rotation Schedule
| Credential Type | Recommended Rotation |
|----------------|---------------------|
| Google Service Account | Annually |
| OpenAI API Key | Every 90 days |
| Slack OAuth Token | Re-authorize if issues arise |

### Sharing Workflows
When sharing workflow JSON:
1. Credentials are **NOT** included in export ✅
2. Recipients must configure their own credentials
3. Document required credential types in README

### Troubleshooting Credentials

**General debug steps:**
1. Check credential is selected in node
2. Try re-saving credential
3. Test with simple operation first
4. Check service provider's status page
5. Review error logs in n8n

**Credential test checklist:**
- [ ] Credential created in n8n
- [ ] Correct credential type selected
- [ ] All required fields filled
- [ ] Service account/API has proper permissions
- [ ] Saved successfully
- [ ] Selected in node dropdown
- [ ] Test execution successful

---

## Need Help?

**Credential issues?**
- Check [TROUBLESHOOTING.md](./TROUBLESHOOTING.md)
- Review service provider documentation
- Open GitHub issue with (sanitized) error message
