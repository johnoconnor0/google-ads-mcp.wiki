# Prompts & Templates

Ready-to-use prompts and templates for common Google Ads management tasks. Simply copy, customize, and use with Claude Desktop.

**[Home](./Home.md)** | **[Tools Reference](./Tools.md)**

---

## Table of Contents

1. [Quick Prompts](#quick-prompts) - Single-tool operations
2. [Copy-Paste Templates](#copy-paste-templates) - Multi-step workflows with placeholders
3. [Common Workflows](#common-workflows) - Complete processes
4. [Tips for Effective Prompts](#tips-for-effective-prompts)
5. [Troubleshooting](#troubleshooting)

---

## Quick Prompts

These are simple, single-tool prompts you can use immediately. Just replace `[YOUR_ID]` with your actual customer ID.

### Account & Campaign Overview

**View all campaigns**
```
Show me all campaigns for customer ID [YOUR_ID]
```

**Campaign performance (last 30 days)**
```
Show me the performance of all campaigns for customer ID [YOUR_ID] for the last 30 days
```

**Campaign performance (custom date range)**
```
Show me campaign performance for customer ID [YOUR_ID] from 2025-01-01 to 2025-01-31
```

**Get account summary**
```
Give me an account performance overview for customer ID [YOUR_ID] for the last 7 days
```

---

### Keyword Analysis

**View keywords in an ad group**
```
Show me all keywords in ad group [AD_GROUP_ID] for customer ID [YOUR_ID]
```

**Analyze keyword performance**
```
Show me keyword performance for campaign [CAMPAIGN_ID], customer ID [YOUR_ID], last 30 days
```

**Find search terms**
```
Show me search terms for campaign [CAMPAIGN_ID], customer ID [YOUR_ID], last 14 days
```

**Check quality scores**
```
Show me quality scores for all keywords in ad group [AD_GROUP_ID], customer ID [YOUR_ID]
```

**Identify negative keyword opportunities**
```
Analyze search terms for customer ID [YOUR_ID] and suggest negative keywords
```

---

### Performance & Insights

**Get Google's recommendations**
```
Show me Google's top recommendations for customer ID [YOUR_ID]
```

**Identify wasted spend**
```
Analyze wasted spend for customer ID [YOUR_ID] for the last 30 days
```

**Check budget pacing**
```
Show me budget pacing for all campaigns, customer ID [YOUR_ID]
```

**Get performance insights**
```
Give me AI-powered performance insights for customer ID [YOUR_ID], last 30 days
```

**Detect anomalies**
```
Check for performance anomalies in customer ID [YOUR_ID] over the last 7 days
```

---

### Ad Performance

**View ads in an ad group**
```
Show me all ads in ad group [AD_GROUP_ID] for customer ID [YOUR_ID]
```

**Compare ad performance**
```
Compare performance of ads in ad group [AD_GROUP_ID], customer ID [YOUR_ID], last 30 days
```

**Check ad approval status**
```
Show me ad approval status for campaign [CAMPAIGN_ID], customer ID [YOUR_ID]
```

---

### Geographic & Device Analysis

**Geographic performance**
```
Show me geographic performance by country for customer ID [YOUR_ID], last 30 days
```

**Device performance**
```
Show me device performance (mobile, desktop, tablet) for customer ID [YOUR_ID], last 30 days
```

**Time-based performance**
```
Show me performance by hour of day for customer ID [YOUR_ID], last 7 days
```

---

### Bidding & Optimization

**List bidding strategies**
```
Show me all bidding strategies for customer ID [YOUR_ID]
```

**Get bid recommendations**
```
Give me AI bid recommendations for campaign [CAMPAIGN_ID], customer ID [YOUR_ID]
```

**View bid adjustments**
```
Show me all bid adjustments for campaign [CAMPAIGN_ID], customer ID [YOUR_ID]
```

---

### Audience & Conversion

**List audiences**
```
Show me all remarketing lists for customer ID [YOUR_ID]
```

**View conversion actions**
```
Show me all conversion actions for customer ID [YOUR_ID]
```

**Conversion performance**
```
Show me conversion performance for customer ID [YOUR_ID], last 30 days
```

---

## Copy-Paste Templates

These templates include all necessary details with [PLACEHOLDERS] for you to fill in. Copy the entire template and replace placeholders with your values.

### Campaign Creation

#### Template: Create a Search Campaign

**Prompt**:
```
Create a new search campaign with the following details:
- Customer ID: [YOUR_CUSTOMER_ID]
- Campaign name: [CAMPAIGN_NAME]
- Campaign type: SEARCH
- Daily budget: $[AMOUNT]
- Bidding strategy: [MANUAL_CPC|MAXIMIZE_CONVERSIONS|TARGET_CPA|TARGET_ROAS]
- Target CPA (if applicable): $[TARGET_CPA]
- Target ROAS (if applicable): [ROAS_VALUE]
- Target search network: yes
- Target search partners: [yes|no]
- Target display network: [yes|no]
- Start date: [YYYY-MM-DD] (optional)
- End date: [YYYY-MM-DD] (optional)
- Status: PAUSED
```

**Example**:
```
Create a new search campaign with the following details:
- Customer ID: 1234567890
- Campaign name: Summer Sale 2025 - Running Shoes
- Campaign type: SEARCH
- Daily budget: $75
- Bidding strategy: MAXIMIZE_CONVERSIONS
- Target search network: yes
- Target search partners: no
- Target display network: no
- Status: PAUSED
```

---

#### Template: Create Shopping Campaign

**Prompt**:
```
Create a shopping campaign:
- Customer ID: [YOUR_CUSTOMER_ID]
- Campaign name: [CAMPAIGN_NAME]
- Daily budget: $[AMOUNT]
- Bidding strategy: [MANUAL_CPC|MAXIMIZE_CLICKS|TARGET_ROAS]
- Merchant center ID: [MERCHANT_ID]
- Country: [COUNTRY_CODE]
- Status: PAUSED
```

---

#### Template: Create Performance Max Campaign

**Prompt**:
```
Create a Performance Max campaign:
- Customer ID: [YOUR_CUSTOMER_ID]
- Campaign name: [CAMPAIGN_NAME]
- Daily budget: $[AMOUNT]
- Target ROAS: [ROAS_VALUE] (e.g., 4.0 for 400%)
- Status: PAUSED
```

---

### Ad Group Management

#### Template: Create Ad Group

**Prompt**:
```
Create an ad group:
- Customer ID: [YOUR_CUSTOMER_ID]
- Campaign ID: [CAMPAIGN_ID]
- Ad group name: [AD_GROUP_NAME]
- CPC bid: $[BID_AMOUNT]
- Status: ENABLED
```

**Example**:
```
Create an ad group:
- Customer ID: 1234567890
- Campaign ID: 987654321
- Ad group name: Nike Running Shoes - Exact Match
- CPC bid: $2.50
- Status: ENABLED
```

---

### Keyword Management

#### Template: Add Keywords to Ad Group

**Prompt**:
```
Add these keywords to ad group [AD_GROUP_ID] for customer ID [YOUR_CUSTOMER_ID]:

1. "[KEYWORD_1]" - [EXACT|PHRASE|BROAD] match
2. "[KEYWORD_2]" - [EXACT|PHRASE|BROAD] match
3. "[KEYWORD_3]" - [EXACT|PHRASE|BROAD] match

Set default CPC bid to $[BID_AMOUNT]
```

**Example**:
```
Add these keywords to ad group 123456789 for customer ID 1234567890:

1. "running shoes" - PHRASE match
2. "nike running shoes" - EXACT match
3. "athletic shoes" - BROAD match
4. "jogging sneakers" - PHRASE match
5. "marathon shoes" - EXACT match

Set default CPC bid to $1.75
```

---

#### Template: Add Negative Keywords

**Prompt**:
```
Add these negative keywords to ad group [AD_GROUP_ID] for customer ID [YOUR_CUSTOMER_ID]:

1. "[NEGATIVE_KEYWORD_1]" - [EXACT|PHRASE|BROAD] match
2. "[NEGATIVE_KEYWORD_2]" - [EXACT|PHRASE|BROAD] match
3. "[NEGATIVE_KEYWORD_3]" - [EXACT|PHRASE|BROAD] match
```

**Example**:
```
Add these negative keywords to ad group 123456789 for customer ID 1234567890:

1. "cheap" - BROAD match
2. "free" - BROAD match
3. "used" - BROAD match
4. "repair" - PHRASE match
```

---

#### Template: Batch Update Keyword Bids

**Prompt**:
```
Update keyword bids for customer ID [YOUR_CUSTOMER_ID]:

Keyword ID [KEYWORD_ID_1]: Set bid to $[NEW_BID_1]
Keyword ID [KEYWORD_ID_2]: Set bid to $[NEW_BID_2]
Keyword ID [KEYWORD_ID_3]: Set bid to $[NEW_BID_3]
```

---

### Ad Creation

#### Template: Create Responsive Search Ad

**Prompt**:
```
Create a responsive search ad for ad group [AD_GROUP_ID], customer ID [YOUR_CUSTOMER_ID]:

Headlines (provide 3-15):
1. [HEADLINE_1] (max 30 characters)
2. [HEADLINE_2]
3. [HEADLINE_3]
4. [HEADLINE_4] (optional)
5. [HEADLINE_5] (optional)

Descriptions (provide 2-4):
1. [DESCRIPTION_1] (max 90 characters)
2. [DESCRIPTION_2]
3. [DESCRIPTION_3] (optional)

Final URL: [LANDING_PAGE_URL]
Display path 1: [PATH_1] (optional, e.g., "shoes")
Display path 2: [PATH_2] (optional, e.g., "running")
```

**Example**:
```
Create a responsive search ad for ad group 123456789, customer ID 1234567890:

Headlines:
1. Premium Running Shoes On Sale
2. Nike & Adidas - Up to 40% Off
3. Free Shipping Over $50
4. Shop Top Brands Today
5. Running Shoe Sale Ends Soon

Descriptions:
1. Discover our wide selection of running shoes from top brands. Free shipping on orders over $50.
2. Get the perfect fit with our expert guidance. Shop Nike, Adidas, Brooks, and more. Sale ends soon!

Final URL: https://example.com/running-shoes-sale
Display path 1: shoes
Display path 2: running
```

---

### Bidding Strategies

#### Template: Create Portfolio Bidding Strategy

**Prompt**:
```
Create a portfolio bidding strategy for customer ID [YOUR_CUSTOMER_ID]:
- Strategy name: [STRATEGY_NAME]
- Strategy type: [TARGET_CPA|TARGET_ROAS|MAXIMIZE_CONVERSIONS|MAXIMIZE_CONVERSION_VALUE|TARGET_IMPRESSION_SHARE]
- Target CPA (if applicable): $[TARGET_CPA]
- Target ROAS (if applicable): [ROAS_VALUE]
- Target impression share (if applicable): [PERCENTAGE] (e.g., 0.75 for 75%)
- Impression share location (if applicable): [ANYWHERE_ON_PAGE|TOP_OF_PAGE|ABSOLUTE_TOP_OF_PAGE]
```

**Example**:
```
Create a portfolio bidding strategy for customer ID 1234567890:
- Strategy name: High Value Customers - Target CPA $25
- Strategy type: TARGET_CPA
- Target CPA: $25.00
```

---

#### Template: Set Device Bid Adjustments

**Prompt**:
```
Set device bid adjustments for campaign [CAMPAIGN_ID], customer ID [YOUR_CUSTOMER_ID]:
- Mobile: [PERCENTAGE]% (e.g., +20 for 20% increase, -30 for 30% decrease)
- Desktop: [PERCENTAGE]%
- Tablet: [PERCENTAGE]%
```

**Example**:
```
Set device bid adjustments for campaign 987654321, customer ID 1234567890:
- Mobile: +25%
- Desktop: 0%
- Tablet: -15%
```

---

#### Template: Set Location Bid Adjustments

**Prompt**:
```
Set location bid adjustments for campaign [CAMPAIGN_ID], customer ID [YOUR_CUSTOMER_ID]:
- Location: [LOCATION_1] ([COUNTRY/STATE/CITY]) - Adjustment: [PERCENTAGE]%
- Location: [LOCATION_2] - Adjustment: [PERCENTAGE]%
```

**Example**:
```
Set location bid adjustments for campaign 987654321, customer ID 1234567890:
- Location: California (state) - Adjustment: +30%
- Location: New York (state) - Adjustment: +25%
- Location: Texas (state) - Adjustment: +15%
```

---

### Audience Management

#### Template: Create Customer Match Audience

**Prompt**:
```
Create a customer match audience for customer ID [YOUR_CUSTOMER_ID]:
- Audience name: [AUDIENCE_NAME]
- Upload type: [EMAIL|PHONE|ADDRESS]

Data (provide list):
[EMAIL_1]
[EMAIL_2]
[EMAIL_3]
... (or path to CSV file)
```

**Example**:
```
Create a customer match audience for customer ID 1234567890:
- Audience name: High Value Customers Q4 2025
- Upload type: EMAIL

Data:
customer1@example.com
customer2@example.com
customer3@example.com
```

---

#### Template: Create Remarketing List

**Prompt**:
```
Create a remarketing list for customer ID [YOUR_CUSTOMER_ID]:
- List name: [LIST_NAME]
- Description: [DESCRIPTION]
- Membership duration: [DAYS] days
- Rule: Users who visited [URL_PATTERN]
```

**Example**:
```
Create a remarketing list for customer ID 1234567890:
- List name: Abandoned Cart - Last 30 Days
- Description: Users who added items to cart but didn't complete purchase
- Membership duration: 30 days
- Rule: Users who visited https://example.com/cart/* but not https://example.com/thankyou
```

---

### Conversion Tracking

#### Template: Create Conversion Action

**Prompt**:
```
Create a conversion action for customer ID [YOUR_CUSTOMER_ID]:
- Conversion name: [CONVERSION_NAME]
- Category: [PURCHASE|SIGNUP|LEAD|DOWNLOAD|PAGEVIEW|OTHER]
- Value: $[VALUE] (or "Variable" if value varies)
- Count: [ONE|EVERY] (count one or every conversion per click)
- Click-through window: [DAYS] days
- View-through window: [DAYS] days
```

**Example**:
```
Create a conversion action for customer ID 1234567890:
- Conversion name: Purchase - Running Shoes
- Category: PURCHASE
- Value: Variable
- Count: EVERY
- Click-through window: 30 days
- View-through window: 1 day
```

---

#### Template: Import Offline Conversions

**Prompt**:
```
Import offline conversions for customer ID [YOUR_CUSTOMER_ID]:
- Conversion action: [CONVERSION_NAME]

Data (provide list):
1. GCLID: [GCLID_1], Date: [YYYY-MM-DD HH:MM:SS], Value: $[VALUE_1]
2. GCLID: [GCLID_2], Date: [YYYY-MM-DD HH:MM:SS], Value: $[VALUE_2]
... (or path to CSV file)
```

---

### Reporting

#### Template: Period Comparison Report

**Prompt**:
```
Compare performance for customer ID [YOUR_CUSTOMER_ID]:
- Current period: [START_DATE] to [END_DATE]
- Previous period: [START_DATE] to [END_DATE]
- Metrics: clicks, impressions, CTR, conversions, cost, CPA, ROAS
- Group by: [CAMPAIGN|AD_GROUP|KEYWORD]
```

**Example**:
```
Compare performance for customer ID 1234567890:
- Current period: 2025-01-01 to 2025-01-31
- Previous period: 2024-12-01 to 2024-12-31
- Metrics: clicks, impressions, CTR, conversions, cost, CPA, ROAS
- Group by: CAMPAIGN
```

---

#### Template: Custom Performance Report

**Prompt**:
```
Create a custom report for customer ID [YOUR_CUSTOMER_ID]:
- Date range: [START_DATE] to [END_DATE]
- Resource type: [CAMPAIGN|AD_GROUP|KEYWORD|AD]
- Metrics: [LIST_METRICS] (e.g., clicks, impressions, cost, conversions)
- Filters: [OPTIONAL_FILTERS] (e.g., "status = ENABLED", "cost > 100")
- Sort by: [METRIC] [ASC|DESC]
- Limit: [NUMBER] results
```

---

### Batch Operations

#### Template: Batch Create Campaigns

**Prompt**:
```
Batch create campaigns for customer ID [YOUR_CUSTOMER_ID]:

Campaign 1:
- Name: [CAMPAIGN_NAME_1]
- Type: [SEARCH|DISPLAY|SHOPPING]
- Budget: $[AMOUNT_1]
- Bidding: [STRATEGY_1]

Campaign 2:
- Name: [CAMPAIGN_NAME_2]
- Type: [SEARCH|DISPLAY|SHOPPING]
- Budget: $[AMOUNT_2]
- Bidding: [STRATEGY_2]

[Continue for additional campaigns]
```

---

#### Template: Batch Update Keywords

**Prompt**:
```
Batch update keywords for customer ID [YOUR_CUSTOMER_ID]:

Update operations:
1. Keyword ID [ID_1]: [STATUS|BID|URL] = [NEW_VALUE]
2. Keyword ID [ID_2]: [STATUS|BID|URL] = [NEW_VALUE]
3. Keyword ID [ID_3]: [STATUS|BID|URL] = [NEW_VALUE]
```

---

## Common Workflows

These are complete, multi-step processes you can follow conversationally with Claude.

### Workflow 1: Complete Campaign Launch

**Step-by-step conversation**:

```
1. "Create a new search campaign for customer ID 1234567890:
   - Name: Spring Promotion 2025
   - Budget: $100/day
   - Bidding: MAXIMIZE_CONVERSIONS
   - Status: PAUSED"

2. "Create an ad group in campaign [CAMPAIGN_ID] (from step 1):
   - Name: Running Shoes - Exact Match
   - CPC bid: $2.00"

3. "Add these keywords to ad group [AD_GROUP_ID]:
   - 'nike running shoes' - EXACT
   - 'adidas running shoes' - EXACT
   - 'running shoes for men' - PHRASE
   - 'best running shoes' - PHRASE"

4. "Add negative keywords to ad group [AD_GROUP_ID]:
   - 'cheap' - BROAD
   - 'free' - BROAD
   - 'used' - BROAD"

5. "Create a responsive search ad in ad group [AD_GROUP_ID]:
   [Include 5 headlines and 3 descriptions]
   Final URL: https://example.com/running-shoes"

6. "Enable campaign [CAMPAIGN_ID]"

7. "Show me campaign performance for [CAMPAIGN_ID] tomorrow"
```

---

### Workflow 2: Weekly Optimization Routine

**Step-by-step conversation**:

```
1. "Show me Google's recommendations for customer ID 1234567890"

2. "Apply recommendation [RECOMMENDATION_ID] (from high-priority recommendations)"

3. "Check budget pacing for all campaigns, customer ID 1234567890"

4. "Identify wasted spend for customer ID 1234567890, last 7 days"

5. "Show me search terms with high impressions but low conversions for customer ID 1234567890"

6. "Add these as negative keywords: [LIST FROM STEP 5]"

7. "Get performance insights for customer ID 1234567890, last 7 days"

8. "Check for performance anomalies in customer ID 1234567890"
```

---

### Workflow 3: Keyword Research & Expansion

**Step-by-step conversation**:

```
1. "Show me top-performing keywords for campaign [CAMPAIGN_ID], customer ID 1234567890, last 30 days"

2. "Show me search terms for campaign [CAMPAIGN_ID], last 30 days"

3. "Analyze these search terms and suggest new keywords to add"

4. "Add these keywords to ad group [AD_GROUP_ID]:
   [KEYWORDS SUGGESTED IN STEP 3]"

5. "Show me keywords with quality score below 5 in campaign [CAMPAIGN_ID]"

6. "For keywords with low quality score, suggest ad copy improvements"

7. "Check for keyword conflicts or redundancies in campaign [CAMPAIGN_ID]"
```

---

### Workflow 4: Performance Troubleshooting

**Step-by-step conversation**:

```
1. "Show me campaigns with declining performance for customer ID 1234567890, last 30 days vs previous 30 days"

2. "For campaign [UNDERPERFORMING_CAMPAIGN], show me:
   - Device performance
   - Geographic performance
   - Time of day performance"

3. "Check quality scores for keywords in campaign [CAMPAIGN_ID]"

4. "Show me ad approval status for campaign [CAMPAIGN_ID]"

5. "Get AI insights for campaign [CAMPAIGN_ID]"

6. "Based on insights, adjust bids:
   - Device: Mobile +[X]%
   - Location: [LOCATION] +[X]%"

7. "Create new ad variations for ad group [AD_GROUP_ID] to improve performance"
```

---

### Workflow 5: Budget Optimization

**Step-by-step conversation**:

```
1. "Show me budget pacing for all campaigns, customer ID 1234567890"

2. "Identify campaigns overspending or underspending budget"

3. "Get budget reallocation recommendations for customer ID 1234567890"

4. "Show me conversion performance by campaign for last 30 days"

5. "Update budget for campaign [HIGH_PERFORMING_CAMPAIGN]:
   - New daily budget: $[INCREASED_AMOUNT]"

6. "Update budget for campaign [LOW_PERFORMING_CAMPAIGN]:
   - New daily budget: $[DECREASED_AMOUNT]"

7. "Set up budget velocity tracking for all campaigns"
```

---

### Workflow 6: Audience Targeting Setup

**Step-by-step conversation**:

```
1. "Create a customer match audience for customer ID 1234567890:
   - Name: Previous Customers 2024
   - Type: EMAIL
   - Data: [CUSTOMER_EMAILS]"

2. "Create a remarketing list for customer ID 1234567890:
   - Name: Product Page Visitors - 30 Days
   - Duration: 30 days
   - Rule: Visited /products/*"

3. "Add audience [AUDIENCE_ID] to campaign [CAMPAIGN_ID]:
   - Targeting type: TARGETING
   - Bid modifier: +20%"

4. "Search for Google in-market audiences related to 'running shoes'"

5. "Add in-market audience '[AUDIENCE_NAME]' to campaign [CAMPAIGN_ID]"

6. "Show me audience performance for campaign [CAMPAIGN_ID], last 30 days"
```

---

### Workflow 7: Conversion Tracking Setup

**Step-by-step conversation**:

```
1. "Create a conversion action for customer ID 1234567890:
   - Name: Purchase
   - Category: PURCHASE
   - Value: Variable
   - Count: EVERY"

2. "Create a conversion action:
   - Name: Add to Cart
   - Category: OTHER
   - Value: $0
   - Count: ONE"

3. "Show me conversion tracking tag for conversion action [CONVERSION_NAME]"

4. "Verify conversion tracking is working for customer ID 1234567890"

5. "Show me conversion performance for last 30 days"

6. "Set up attribution modeling:
   - Model: DATA_DRIVEN
   - Click-through window: 30 days
   - View-through window: 1 day"
```

---

## Tips for Effective Prompts

### Be Specific
✅ **Good**: "Show me campaign performance for campaign 987654321, customer ID 1234567890, last 30 days"
❌ **Bad**: "Show me some campaign data"

### Include All Required Information
✅ **Good**: "Create a campaign named 'Summer Sale' with $50 daily budget for customer ID 1234567890"
❌ **Bad**: "Create a campaign named 'Summer Sale'" (missing customer ID and budget)

### Use Exact Match Types
✅ **Good**: "Add keyword 'running shoes' with EXACT match type"
❌ **Bad**: "Add keyword running shoes" (match type unclear)

### Specify Date Ranges
✅ **Good**: "Show me performance from 2025-01-01 to 2025-01-31"
❌ **Bad**: "Show me recent performance"

### Break Complex Tasks into Steps
✅ **Good**: Step 1: Create campaign, Step 2: Create ad group, Step 3: Add keywords
❌ **Bad**: Single massive prompt with everything at once

### Use the Tool Names When Needed
✅ **Good**: "Use google_ads_create_campaign to create a new search campaign"
✅ **Also Good**: "Create a new search campaign" (Claude will select the right tool)

### Confirm IDs After Creation
✅ **Good**: "Create a campaign... [Note the campaign ID] ... Now create an ad group in campaign [CAMPAIGN_ID]"

---

## Troubleshooting

### Common Issues & Solutions

#### Issue: "Customer ID not found"
**Solution**: Ensure customer ID is 10 digits without hyphens (e.g., "1234567890" not "123-456-7890")

#### Issue: "Insufficient permissions"
**Solution**: Verify your Google Ads account has proper access levels and the developer token is approved

#### Issue: "Campaign creation failed - invalid bidding strategy"
**Solution**: Ensure bidding strategy is valid for campaign type (e.g., TARGET_CPA requires conversion tracking)

#### Issue: "Keyword already exists"
**Solution**: Keywords must be unique within an ad group. Check if keyword/match type combination already exists

#### Issue: "Ad disapproved"
**Solution**: Use `google_ads_get_ad_approval_status` to see disapproval reasons and fix policy violations

#### Issue: "Conversion tracking not working"
**Solution**:
1. Verify conversion tag is installed correctly
2. Check conversion action is enabled
3. Use `google_ads_verify_conversion_tracking` tool

#### Issue: "Budget changes not reflecting"
**Solution**: Budget changes may take 15-30 minutes to propagate. Check campaign status is ENABLED.

#### Issue: "Cannot access MCC account"
**Solution**: Set GOOGLE_ADS_LOGIN_CUSTOMER_ID environment variable to your MCC ID

---

### Getting More Help

1. **Check [Tools Reference](./Tools.md)** for detailed tool documentation
2. **Review [Home](./Home.md)** for setup instructions
3. **Consult Google Ads API docs** at https://developers.google.com/google-ads/api
4. **Use the error handler** - error messages include suggested actions

---

**[Back to Top](#prompts--templates)** | **[Home](./Home.md)** | **[Tools Reference](./Tools.md)**

*Last Updated: December 17, 2025*
