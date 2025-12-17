# Google Sheets Data Template

This document describes the required structure for your financial data Google Sheet.

---

## Sheet Structure

### Sheet Name
**Name your sheet:** `Finance AI - Company Data`

(Or any name you prefer - just update the reference in the n8n workflow)

---

## Required Columns

### Header Row (Row 1)

| Column | Header Name | Data Type | Description |
|--------|-------------|-----------|-------------|
| A | `Month` | Text | Month identifier (e.g., "Jan-2024") |
| B | `Revenue` | Number | Total revenue for the month |
| C | `COGS` | Number | Cost of Goods Sold |
| D | `Operating_Expenses` | Number | Operating expenses (excluding COGS) |
| E | `Net_Income` | Number | Net profit/income |
| F | `Cash_Balance` | Number | End-of-month cash balance |
| G | `AR_Balance` | Number | Accounts Receivable balance |

### Data Rows (Row 2+)

Add one row per month of financial data.

---

## Example Data

```
Month       Revenue  COGS    Operating_Expenses  Net_Income  Cash_Balance  AR_Balance
Jan-2024    450000   180000  120000              150000      850000        125000
Feb-2024    480000   192000  125000              163000      920000        135000
Mar-2024    520000   208000  130000              182000      995000        142000
Apr-2024    495000   198000  135000              162000      1050000       138000
May-2024    510000   204000  128000              178000      1115000       145000
Jun-2024    535000   214000  132000              189000      1185000       151000
```

---

## Data Entry Guidelines

### Format Requirements

1. **Month Column:**
   - Format: `MMM-YYYY` (e.g., "Jan-2024")
   - Or: `MM/YYYY` (e.g., "01/2024")
   - Or: `Month Year` (e.g., "January 2024")
   - Be consistent across rows

2. **Number Columns:**
   - Numbers only (no currency symbols)
   - No commas in numbers
   - Example: `450000` not `$450,000`
   - Decimals okay: `450000.50`

3. **No Empty Cells:**
   - Fill all cells with data
   - Use `0` if no value (not blank)

### Data Validation

**Before importing to n8n:**

✅ Headers exactly match (case-sensitive)
✅ No blank rows in data
✅ All numbers formatted consistently
✅ At least 2 months of data (minimum)
✅ Sheet shared with service account email

---

## Common Data Issues

### Issue: AI analysis seems off

**Possible causes:**
- Numbers formatted as text (has apostrophe prefix `'450000`)
- Commas in numbers break parsing
- Mix of positive/negative without clear signs

**Solution:**
- Format all number columns as "Number" in Google Sheets
- Remove any text formatting
- Use consistent decimal places

### Issue: Some rows not included

**Possible causes:**
- Empty row in middle of data
- Row has any empty cells
- Data starts in wrong row

**Solution:**
- Data must start in Row 2
- Fill all cells (use 0 for missing)
- Delete empty rows

---

## Expanding the Template

### Adding More Columns

You can add additional metrics after column G:

**Examples:**
- Column H: `Customer_Count`
- Column I: `MRR` (Monthly Recurring Revenue)
- Column J: `Churn_Rate`
- Column K: `Marketing_Spend`

**After adding columns:**
1. Update column headers in Row 1
2. Fill data in all rows
3. Update AI prompt to analyze new metrics (see CUSTOMIZATION.md)

### Adding Calculated Columns

Use Google Sheets formulas:

**Examples:**
```
Column H - Gross Margin %:
=((B2-C2)/B2)*100

Column I - Operating Margin %:
=((E2/B2)*100)

Column J - Cash Runway (months):
=(F2/D2)
```

These calculations happen automatically in Google Sheets before n8n reads the data.

---

## Multiple Sheets Strategy

### Option 1: Multiple Tabs in One Sheet

```
Tab 1: Revenue Data
Tab 2: Expense Breakdown
Tab 3: Customer Metrics
```

In n8n, use separate Google Sheets nodes for each tab.

### Option 2: Separate Sheets per Department

```
Sheet 1: Sales Financial Data
Sheet 2: Operations Financial Data
Sheet 3: Marketing Financial Data
```

Use multiple Google Sheets nodes, then merge with Merge node.

---

## Data Sources

### Manual Entry
- Type directly into Google Sheets
- Update monthly
- Simple for small datasets

### Import from Accounting Software
- Export CSV from QuickBooks/Xero/NetSuite
- Import to Google Sheets
- Map columns to template

### Automated Sync (Advanced)
- Use Zapier/Make to sync from accounting system
- Or n8n sub-workflow to fetch from API
- Keep Google Sheet always current

---

## Sample Data for Testing

Use this realistic sample data for initial testing:

### Tech Startup (Growing)

```csv
Month,Revenue,COGS,Operating_Expenses,Net_Income,Cash_Balance,AR_Balance
Jan-2024,250000,75000,150000,25000,500000,80000
Feb-2024,275000,82500,155000,37500,525000,85000
Mar-2024,310000,93000,160000,57000,570000,95000
Apr-2024,340000,102000,165000,73000,630000,100000
May-2024,380000,114000,170000,96000,710000,110000
Jun-2024,420000,126000,175000,119000,810000,125000
```

### Established Company (Stable)

```csv
Month,Revenue,COGS,Operating_Expenses,Net_Income,Cash_Balance,AR_Balance
Jan-2024,1200000,480000,350000,370000,2500000,400000
Feb-2024,1180000,472000,355000,353000,2600000,390000
Mar-2024,1220000,488000,360000,372000,2700000,410000
Apr-2024,1240000,496000,365000,379000,2800000,420000
May-2024,1230000,492000,370000,368000,2850000,405000
Jun-2024,1260000,504000,375000,381000,2950000,430000
```

### Seasonal Business

```csv
Month,Revenue,COGS,Operating_Expenses,Net_Income,Cash_Balance,AR_Balance
Jan-2024,150000,60000,80000,10000,200000,50000
Feb-2024,140000,56000,75000,9000,195000,45000
Mar-2024,180000,72000,85000,23000,210000,60000
Apr-2024,220000,88000,90000,42000,240000,75000
May-2024,280000,112000,95000,73000,300000,95000
Jun-2024,320000,128000,100000,92000,380000,110000
```

---

## Data Privacy

### Sensitive Data Handling

**For demo/testing:**
- Use anonymized/synthetic data
- Don't use real company financials
- Sanitize before sharing screenshots

**For production:**
- Limit access to sheet (share with service account only)
- Use private Slack channels
- Consider data encryption at rest

### Compliance Considerations

If handling regulated financial data:
- Check data residency requirements
- Review n8n's security documentation
- Consider self-hosted n8n for sensitive data
- Implement access controls

---

## Template Checklist

Before importing to n8n:

- [ ] Sheet named consistently
- [ ] Headers in Row 1 exactly match template
- [ ] At least 2 rows of data
- [ ] All number columns formatted as numbers
- [ ] No blank cells in data range
- [ ] Month format consistent
- [ ] Sheet shared with service account email (as Editor)
- [ ] Sheet ID copied correctly

---

## Download Template

**Option 1:** Manual Setup
- Create new Google Sheet
- Copy structure from this document

**Option 2:** Template File
- Use the `sample-data.csv` in this repo
- Import to Google Sheets
- File → Import → Upload CSV

**Option 3:** Copy Existing
- File → Make a copy
- Modify data for your company
