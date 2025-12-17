# Troubleshooting Guide

Common issues and their solutions.

---

## Table of Contents
- [Workflow Won't Execute](#workflow-wont-execute)
- [Google Sheets Issues](#google-sheets-issues)
- [OpenAI API Errors](#openai-api-errors)
- [Slack Message Problems](#slack-message-problems)
- [Schedule Not Triggering](#schedule-not-triggering)
- [Data/Output Issues](#dataoutput-issues)

---

## Workflow Won't Execute

### Issue: "Execute workflow" button does nothing

**Symptoms:**
- Click Execute button
- Nothing happens
- No nodes turn green/red

**Solutions:**

1. **Check browser console:**
   - Press F12 → Console tab
   - Look for JavaScript errors
   - Try different browser

2. **Refresh the page:**
   - Save workflow first
   - Reload browser
   - Try again

3. **Check n8n service:**
   - If self-hosted: Restart n8n
   - If cloud: Check status.n8n.io

### Issue: All nodes fail immediately

**Symptoms:**
- Click Execute
- All nodes turn red/orange at once
- Error: "Workflow execution failed"

**Solutions:**

1. **Check credentials:**
   - Each node has credential selected?
   - Credentials saved successfully?
   - Try re-saving credentials

2. **Test nodes individually:**
   - Click each node
   - Click "Execute node"
   - Identify which one actually fails

---

## Google Sheets Issues

### Issue: "403 Forbidden" Error

**Error message:**
```
The caller does not have permission to access the resource
```

**Cause:** Service account can't access the sheet

**Solutions:**

1. **Share sheet with service account:**
   - Open Google Sheet
   - Click Share
   - Add service account email
   - Set to Editor
   - Uncheck "Notify people"

2. **Verify service account email:**
   - Should end with `.iam.gserviceaccount.com`
   - Check for typos
   - Case-sensitive

### Issue: "404 Not Found" Error

**Cause:** Wrong Sheet ID or sheet doesn't exist

**Solutions:**

1. **Verify Sheet ID:**
   - Check URL of your Google Sheet
   - Copy the ID portion correctly
   - Should be ~40 characters

2. **Sheet still exists?**
   - Open sheet in browser
   - Make sure it wasn't deleted
   - Check if you have access

### Issue: No data returned

**Symptoms:**
- Node executes successfully
- Output shows 0 items
- Or shows empty array

**Solutions:**

1. **Check sheet name:**
   - Default is "Sheet1"
   - Case-sensitive
   - Check for spaces

2. **Verify data exists:**
   - Open Google Sheet
   - Confirm rows 2+ have data
   - Headers in row 1

3. **Check range (if specified):**
   - Try removing range filter
   - Use "Get All Rows" option

### Issue: Credentials not working

**Symptoms:**
- "Invalid credentials" error
- "Authentication failed"

**Solutions:**

1. **Re-download JSON key:**
   - Google Cloud Console → Service Account
   - Keys tab → Add Key → Create new key
   - Download fresh JSON

2. **Copy entire JSON:**
   - Open JSON in text editor
   - Select all (Ctrl+A)
   - Copy → Paste in n8n
   - Don't edit manually

3. **Check API enabled:**
   - Google Cloud Console → APIs & Services
   - Verify "Google Sheets API" is enabled

---

## OpenAI API Errors

### Issue: "401 Unauthorized"

**Error message:**
```
Incorrect API key provided
```

**Solutions:**

1. **Verify API key:**
   - Should start with `sk-`
   - Check for extra spaces
   - Re-copy from OpenAI dashboard

2. **Create new key:**
   - OpenAI Platform → API Keys
   - Create new secret key
   - Update in n8n

3. **Check account status:**
   - Login to OpenAI
   - Verify account active
   - Check billing enabled

### Issue: "429 Rate Limit Exceeded"

**Error message:**
```
Rate limit reached for requests
```

**Cause:** Too many API calls in short time

**Solutions:**

1. **Wait 60 seconds:**
   - Rate limits reset
   - Try again

2. **Check usage:**
   - OpenAI Dashboard → Usage
   - See if hitting tier limits
   - Upgrade plan if needed

3. **Add delays:**
   - If running in loop
   - Add "Wait" node between iterations

### Issue: "Insufficient Quota"

**Error message:**
```
You exceeded your current quota
```

**Solutions:**

1. **Add billing method:**
   - OpenAI → Billing
   - Add payment method
   - Set usage limit

2. **Check balance:**
   - View current balance
   - Add credits if needed

### Issue: AI response is empty or gibberish

**Solutions:**

1. **Check prompt:**
   - Is data being passed correctly?
   - Use `{{ $json }}` to pass data
   - View node input to verify

2. **Verify model:**
   - Use gpt-4o or gpt-4-turbo
   - Not outdated models

3. **Test prompt separately:**
   - Copy your data
   - Test in OpenAI Playground
   - Refine prompt wording

---

## Slack Message Problems

### Issue: "Channel not found"

**Solutions:**

1. **Re-authorize Slack:**
   - Delete credential
   - Create new
   - Re-connect account

2. **Check channel exists:**
   - Open Slack
   - Verify channel name
   - Case-sensitive

3. **For private channels:**
   - Add n8n bot to channel
   - Channel settings → Integrations

### Issue: Message formatting broken

**Symptoms:**
- Text runs together
- No line breaks
- Emoji not rendering

**Solutions:**

1. **Use explicit line breaks:**
   ```
   Line 1\n\nLine 2  ← Double \n for paragraph break
   ```

2. **Check Slack markdown:**
   - Use `*bold*` not `**bold**`
   - Use `_italic_` not `*italic*`

3. **Test emoji codes:**
   - Use `:chart_with_upwards_trend:` format
   - Or copy-paste actual emoji

### Issue: Variables not rendering

**Symptoms:**
- See `{{ $json.text }}` in message
- Variables not replaced with data

**Solutions:**

1. **Check expression syntax:**
   - Must be `{{ }}` format
   - Case-sensitive field names
   - Use correct node reference

2. **Verify data exists:**
   - Click previous node
   - Check output panel
   - Confirm field name matches

---

## Schedule Not Triggering

### Issue: Workflow never runs automatically

**Solutions:**

1. **Check workflow is Active:**
   - Toggle at top right
   - Should show "Active" in green/blue
   - Not "Inactive"

2. **Verify schedule settings:**
   - Click Schedule Trigger node
   - Confirm interval (Days: 30)
   - Check hour/minute settings

3. **Check timezone:**
   - Schedule uses timezone specified
   - Verify it's your local timezone
   - Or set to UTC if preferred

4. **Look at executions history:**
   - Go to Executions tab
   - Check if past runs exist
   - Review any error logs

### Issue: Schedule runs but fails

**Solutions:**

1. **Check execution logs:**
   - Executions tab
   - Click failed execution
   - Review error messages

2. **Test manually first:**
   - Use "Execute workflow" button
   - Fix any issues
   - Then re-activate schedule

---

## Data/Output Issues

### Issue: Duplicate messages in Slack

**Cause:** No Aggregate node, each row triggers separate message

**Solution:**

1. **Add Aggregate node:**
   - Between Google Sheets and AI
   - Set to "Aggregate Into Single Item"

2. **Verify connection:**
   - Sheets → Aggregate → AI → Slack
   - All connected in sequence

### Issue: AI ignores some data fields

**Solutions:**

1. **Make prompt more specific:**
   ```
   Analyze ALL fields including: Revenue, COGS, Operating_Expenses,
   Net_Income, Cash_Balance, and AR_Balance
   ```

2. **Format data better:**
   - Add Code node to restructure
   - Create summary object
   - Pass to AI

### Issue: Numbers formatted incorrectly

**Solutions:**

1. **Format in Code node:**
   ```javascript
   const formatted = {
     Revenue: '$' + $json.Revenue.toLocaleString(),
     Cash: '$' + $json.Cash_Balance.toLocaleString()
   };
   return [{ json: formatted }];
   ```

2. **Ask AI to format:**
   - Add to prompt: "Format all numbers as currency"

---

## General Debugging Tips

### Step-by-Step Debugging

1. **Isolate the problem:**
   - Execute each node individually
   - Find where it breaks
   - Focus on that node

2. **Check node input:**
   - Click node → Input tab
   - Verify data is what you expect
   - Check data structure

3. **Check node output:**
   - Output tab
   - Look for errors
   - Verify data passed correctly

4. **Compare with working version:**
   - If you have backup JSON
   - Import and compare settings

### Common Patterns

**If Google Sheets fails → Check permissions**
**If OpenAI fails → Check API key and quota**
**If Slack fails → Re-authorize connection**
**If Schedule fails → Verify workflow is Active**

### Getting Help

**Before asking for help:**

1. **Export current workflow:**
   - Settings → Download
   - Attach to support request

2. **Take screenshots:**
   - Failed node (showing error)
   - Node configuration
   - Output panel

3. **Describe:**
   - What you expected
   - What actually happened
   - Steps to reproduce

4. **Check logs:**
   - n8n logs (if self-hosted)
   - Browser console (F12)

**Where to get help:**
- GitHub Issues (this repo)
- n8n Community Forum
- n8n Documentation
- Stack Overflow (tag: n8n)

---

## Still Stuck?

**Create a GitHub Issue with:**
- Detailed description
- Error screenshots (sanitize sensitive data)
- Exported workflow JSON (credentials are excluded)
- Steps you've already tried

**Emergency workaround:**
- Import the original JSON from repo
- Reconfigure credentials
- Test if original works
- Compare with your version
