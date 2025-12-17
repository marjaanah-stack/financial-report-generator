# Customization Guide

Adapt this workflow to your specific needs and scale it across multiple clients.

---

## Table of Contents
- [Changing the Schedule](#changing-the-schedule)
- [Expanding Financial Metrics](#expanding-financial-metrics)
- [Customizing AI Analysis](#customizing-ai-analysis)
- [Multi-Client Deployment](#multi-client-deployment)
- [Output Formatting](#output-formatting)
- [Adding More Integrations](#adding-more-integrations)

---

## Changing the Schedule

### Weekly Reports

**Schedule Trigger configuration:**
```
Trigger Interval: Days
Days Between Triggers: 7
Trigger at Hour: 9
Trigger at Minute: 0
```

### Quarterly Reports

**Schedule Trigger configuration:**
```
Trigger Interval: Days
Days Between Triggers: 90
Trigger at Hour: 9
Trigger at Minute: 0
```

### Custom Schedule (e.g., 1st of each month)

**Use Cron expression:**
```
Trigger Interval: Custom (Cron)
Cron Expression: 0 9 1 * *
  ↑ ↑ ↑ ↑ ↑
  │ │ │ │ └─ Day of week (any)
  │ │ │ └─── Month (any)
  │ │ └───── Day of month (1st)
  │ └─────── Hour (9 AM)
  └───────── Minute (0)
```

---

## Expanding Financial Metrics

### Adding New Data Columns

**Step 1: Update Google Sheet**

Add columns to your sheet, e.g.:
- **Column H**: `Customer_Count`
- **Column I**: `MRR` (Monthly Recurring Revenue)
- **Column J**: `Churn_Rate`

**Step 2: Update AI Prompt**

Modify the Basic LLM Chain prompt to analyze new metrics:

```
You are a financial analyst. Analyze the following monthly financial data 
and provide a brief executive summary.

The company data includes:
- Revenue, COGS, Operating Expenses, Net Income
- Cash Balance, AR Balance
- Customer Count, MRR, Churn Rate

Based on the input data, provide:
1. Revenue and MRR trend analysis
2. Profitability metrics
3. Customer growth and retention analysis
4. Cash position review
5. Key takeaways (3 bullet points)

Keep total response under 300 words.
```

**Step 3: Test**

Execute the workflow and verify the AI mentions your new metrics.

### Adding Calculated Fields

**Option 1: Add to Google Sheet**

Use formulas in your sheet:
```
Column K (Gross_Margin): =(B2-C2)/B2
Column L (Customer_CAC): =D2/H2
```

**Option 2: Add Code Node**

Insert a Code node between Aggregate and Basic LLM Chain:

```javascript
// Calculate additional metrics
const data = $input.all();

data.forEach(item => {
  const json = item.json;
  
  // Gross Margin %
  json.Gross_Margin_Pct = ((json.Revenue - json.COGS) / json.Revenue * 100).toFixed(2);
  
  // Operating Margin %
  json.Operating_Margin = ((json.Net_Income / json.Revenue) * 100).toFixed(2);
  
  // Current Ratio
  json.Current_Ratio = ((json.Cash_Balance + json.AR_Balance) / json.Operating_Expenses).toFixed(2);
});

return data;
```

---

## Customizing AI Analysis

### Focused Analysis

**Example: Cash Flow Focus**

```
Analyze the cash position and working capital trends from this financial data:

{{ $json }}

Specifically address:
1. Cash runway (months of operating expenses covered)
2. AR collection trends
3. Working capital changes
4. Cash flow health indicators

Provide 2-3 actionable recommendations. Keep under 200 words.
```

### Industry-Specific Analysis

**Example: SaaS Metrics**

```
Analyze this SaaS company's financial performance:

{{ $json }}

Focus on:
1. MRR growth rate and momentum
2. Customer acquisition efficiency (CAC payback)
3. Churn impact on revenue
4. Rule of 40 compliance (Growth Rate + Profit Margin)
5. Cash burn vs. ARR growth

Provide strategic recommendations for the executive team.
```

### Comparative Analysis

Add a second Google Sheets node for industry benchmarks:

```
Compare this company's performance to industry benchmarks:

Company Data:
{{ $('Aggregate').item.json }}

Industry Benchmarks:
{{ $('Industry Benchmarks').item.json }}

Highlight:
1. Areas where company outperforms peers
2. Areas needing improvement
3. Strategic positioning recommendations
```

---

## Multi-Client Deployment

### Strategy A: Duplicate Workflows

**Best for:** < 10 clients

1. Duplicate the entire workflow for each client
2. Rename: "Financial Report - [Client Name]"
3. Update each to use client-specific:
   - Google Sheet ID
   - Slack channel
   - Schedule timing

**Pros:** Simple, isolated, easy to customize per client
**Cons:** Updates require changing multiple workflows

### Strategy B: Single Workflow with Loops

**Best for:** 10+ clients

Add a loop to process multiple clients:

**Step 1: Create Client Config Sheet**

New Google Sheet with columns:
| Client_Name | Sheet_ID | Slack_Channel |
|-------------|----------|---------------|
| Client A    | abc123   | #client-a     |
| Client B    | def456   | #client-b     |

**Step 2: Add Loop Logic**

```
Schedule Trigger
  → Get Client List (Google Sheets)
    → Loop Over Clients
      → Get Client Financial Data
        → Aggregate
          → AI Analysis
            → Send to Client-Specific Slack Channel
```

**Step 3: Use Variables**

In each iteration, reference:
- `{{ $json.Sheet_ID }}`
- `{{ $json.Slack_Channel }}`
- `{{ $json.Client_Name }}`

### Strategy C: Sub-Workflows

**Best for:** Complex client-specific logic

Create:
1. **Main Workflow**: Loops through clients
2. **Sub-Workflow**: Processes one client's data

Use the "Execute Workflow" node to call sub-workflow for each client.

---

## Output Formatting

### Enhanced Slack Message

**Add Emoji and Formatting:**

```
📊 *Monthly Financial Report*
🏢 *Company:* Acme Corp
📅 *Period:* {{ $('Get row(s) in sheet').item.json.Month }}

{{ $('Basic LLM Chain').item.json.text }}

───────────────────────
📈 *Quick Stats:*
• Revenue: ${{ $('Aggregate').item.json.Revenue }}
• Net Income: ${{ $('Aggregate').item.json.Net_Income }}
• Cash Balance: ${{ $('Aggregate').item.json.Cash_Balance }}

───────────────────────
🤖 _AI-Generated | Next report: {{ new Date($now).toLocaleDateString() }}_
```

### Add Visualizations

**Option 1: Generate Chart URL**

Use QuickChart API in a Code node:

```javascript
const data = $input.all()[0].json;

const chartUrl = `https://quickchart.io/chart?c={
  type:'line',
  data:{
    labels:['Jan','Feb','Mar','Apr','May','Jun'],
    datasets:[{
      label:'Revenue',
      data:[${data.map(d => d.Revenue).join(',')}]
    }]
  }
}`;

return [{
  json: {
    chartUrl: encodeURIComponent(chartUrl)
  }
}];
```

Then add to Slack message: `![Revenue Chart]({{ $json.chartUrl }})`

### HTML Email Version

Replace Slack with Email node, using HTML template:

```html
<!DOCTYPE html>
<html>
<head>
  <style>
    body { font-family: Arial; max-width: 600px; margin: 0 auto; }
    .header { background: #4A90E2; color: white; padding: 20px; }
    .content { padding: 20px; line-height: 1.6; }
    .footer { background: #f5f5f5; padding: 15px; text-align: center; }
  </style>
</head>
<body>
  <div class="header">
    <h1>📊 Monthly Financial Report</h1>
  </div>
  <div class="content">
    {{ $('Basic LLM Chain').item.json.text }}
  </div>
  <div class="footer">
    <p>Generated by AI Finance Automation</p>
  </div>
</body>
</html>
```

---

## Adding More Integrations

### Send to Email

**After Slack node, add:**
1. Gmail / SMTP node
2. Configure recipient
3. Use same message content

### Save to Database

**After AI analysis, add:**
1. Postgres / MySQL node
2. Insert report into `financial_reports` table
3. Track history of all generated reports

### Post to Dashboard

**Create API endpoint:**
1. Add Webhook node
2. Receive report data
3. Display in custom dashboard

### Archive to Google Drive

**After report generation:**
1. Add "Convert to PDF" node (use HTML template)
2. Add "Google Drive" node
3. Upload PDF to Drive folder
4. Share link in Slack message

---

## Advanced Customizations

### Conditional Logic

**Example: Alert if cash < 3 months runway**

Add IF node after Aggregate:

```javascript
// Check cash runway
const cash = $json.Cash_Balance;
const monthlyBurn = $json.Operating_Expenses;
const runway = cash / monthlyBurn;

if (runway < 3) {
  // Route to urgent alert channel
  return [
    { json: {...$json, alert: 'URGENT: Low cash runway'} }
  ];
} else {
  // Normal flow
  return [
    { json: $json }
  ];
}
```

### Multi-Language Reports

**Add translation:**
1. After AI analysis, add another LLM node
2. Prompt: "Translate this report to Spanish: {{ $json.text }}"
3. Send both versions to Slack

### Anomaly Detection

**Enhance prompt:**

```
Analyze this data and flag any anomalies:

{{ $json }}

Specifically check for:
- Revenue drops >10% month-over-month
- Margin compression >5 percentage points
- Cash decrease >20%
- Unusual expense spikes

If anomalies found, provide immediate action items.
```

---

## Testing Customizations

**Best Practice Workflow:**

1. **Duplicate** the working workflow
2. Rename to "[Feature Name] - Test"
3. Make changes in test version
4. **Execute manually** to verify
5. Once working → apply to production version
6. **Export backup** before going live

**Safety Tips:**
- Always test with `Execute workflow` before activating schedule
- Start with conservative schedule (e.g., weekly) before going monthly
- Monitor first 2-3 automated runs closely
- Keep backup JSONs of working versions

---

## Need Ideas?

**Community Customizations:**
- Check GitHub Discussions for user-shared modifications
- Share your customizations to help others
- Request features via GitHub Issues

**Inspiration Sources:**
- n8n workflow templates
- Financial automation blogs
- CFO communities
- FinOps best practices
