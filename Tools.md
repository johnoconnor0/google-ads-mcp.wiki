# Tools Reference

Complete reference for all 132 Google Ads MCP Server tools. Tools are listed alphabetically for easy lookup.

**[Home](./Home.md)** | **[Prompts & Templates](./Prompts.md)**

---

## Quick Navigation

**Jump to Letter**: [A](#a) | [B](#b) | [C](#c) | [D](#d) | [E](#e) | [G](#g) | [I](#i) | [L](#l) | [O](#o) | [P](#p) | [S](#s) | [T](#t) | [U](#u) | [W](#w)

**Total Tools**: 132

---

## Tool Categories

| Category | Tools | Description |
|----------|-------|-------------|
| 🎯 Campaign Management | 15 | Create, update, and manage campaigns |
| 📁 Ad Group Management | 10 | Organize and configure ad groups |
| 🔑 Keyword Management | 10 | Add, update, and optimize keywords |
| 📝 Ad Management | 8 | Create and manage ad creative |
| 💰 Bidding & Optimization | 8 | Configure bidding strategies and adjustments |
| 🤖 Automation | 10 | AI recommendations and automated rules |
| 👥 Audience Management | 12 | Create and target custom audiences |
| 📊 Conversion Tracking | 10 | Track and attribute conversions |
| 📈 Reporting & Analytics | 7 | Performance reports and insights |
| 💡 AI Insights | 8 | AI-powered performance insights |
| ⚡ Batch Operations | 11 | Bulk updates and operations |
| 🔗 Ad Extensions | 8 | Sitelinks, callouts, and other extensions |
| 🛍️ Shopping Campaigns | 4 | Google Shopping campaign management |
| ⭐ Performance Max | 5 | Performance Max campaign tools |
| 📍 Local Campaigns | 3 | Local advertising campaigns |
| 📱 App Campaigns | 3 | Mobile app promotion campaigns |

---

## All Tools (A-Z)

---

### A

#### google_ads_account_performance
**Category**: 📈 Reporting & Analytics

**What it does**: Get a comprehensive overview of account-level performance with impression share metrics.

**When to use**:
- Daily or weekly account health monitoring
- Executive performance reporting
- Identifying overall account trends

**Required**:
- `customer_id` (Google Ads customer ID - 10 digits, no hyphens)

**Optional**:
- `date_range` (Date range for analysis, default: "LAST_30_DAYS")

**Returns**: Account metrics including impressions, clicks, CTR, cost, conversions, ROAS, and impression share.

**Example Values**:
- customer_id: "1234567890"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_campaign_comparison, google_ads_search_impression_share, google_ads_performance_insights

---

#### google_ads_add_audience_to_campaign
**Category**: 👥 Audience Management

**What it does**: Target a specific audience (custom, remarketing, or Google audience) for a campaign.

**When to use**:
- Narrow targeting to specific user segments
- Add remarketing audiences to campaigns
- Target lookalike or in-market audiences

**Required**:
- `customer_id` (Customer ID without hyphens)
- `campaign_id` (Campaign to target)
- `audience_id` (Audience resource ID)

**Optional**:
- `targeting_type` (TARGETING or OBSERVATION, default: TARGETING)
- `bid_modifier` (Bid adjustment multiplier, e.g., 1.20 for +20%)

**Returns**: Confirmation of audience targeting with bid modifier details.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "987654321"
- audience_id: "customers/1234567890/userLists/123456"
- targeting_type: "TARGETING"
- bid_modifier: 1.15

**Related Tools**: google_ads_create_customer_match_audience, google_ads_create_remarketing_list, google_ads_get_audience_performance

---

#### google_ads_add_keyword
**Category**: 🔑 Keyword Management

**What it does**: Add a single keyword to an ad group with specified match type and bid.

**When to use**:
- Adding individual high-priority keywords
- Testing new keyword opportunities
- Quick keyword additions

**Required**:
- `customer_id` (Customer ID)
- `ad_group_id` (Ad group to add keyword to)
- `keyword_text` (Keyword phrase)
- `match_type` (EXACT, PHRASE, or BROAD)

**Optional**:
- `cpc_bid` (Max CPC bid for keyword)
- `final_url` (Specific landing page URL)

**Returns**: Created keyword ID and confirmation.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"
- keyword_text: "running shoes"
- match_type: "EXACT"
- cpc_bid: 2.50

**Related Tools**: google_ads_batch_add_keywords, google_ads_remove_keyword, google_ads_update_keyword_bid

---

#### google_ads_add_negative_keyword
**Category**: 🔑 Keyword Management

**What it does**: Add a negative keyword to prevent ads from showing for specific searches.

**When to use**:
- Filtering out irrelevant traffic
- Reducing wasted spend
- Improving campaign targeting

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` or `ad_group_id` (Where to add negative keyword)
- `keyword_text` (Negative keyword phrase)
- `match_type` (EXACT, PHRASE, or BROAD)

**Optional**: None

**Returns**: Created negative keyword ID and confirmation.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- keyword_text: "free"
- match_type: "BROAD"

**Related Tools**: google_ads_create_negative_keyword_list, google_ads_search_terms, google_ads_wasted_spend_analysis

---

#### google_ads_add_pmax_asset
**Category**: ⭐ Performance Max

**What it does**: Add creative assets (images, videos, text) to a Performance Max asset group.

**When to use**:
- Adding new creative assets
- Testing new ad variations
- Refreshing creative in Performance Max campaigns

**Required**:
- `customer_id` (Customer ID)
- `asset_group_id` (Asset group resource ID)
- `asset_type` (IMAGE, VIDEO, TEXT, etc.)
- `asset_data` (Asset content or URL)

**Optional**:
- `field_type` (Specific field like HEADLINE, DESCRIPTION, etc.)

**Returns**: Created asset ID and asset group linkage confirmation.

**Example Values**:
- customer_id: "1234567890"
- asset_group_id: "customers/1234567890/assetGroups/123456"
- asset_type: "IMAGE"
- asset_data: "https://example.com/image.jpg"

**Related Tools**: google_ads_create_pmax_asset_group, google_ads_create_performance_max_campaign, google_ads_get_pmax_performance

---

#### google_ads_ad_group_performance
**Category**: 📁 Ad Group Management

**What it does**: Get performance metrics for ad groups with filtering options.

**When to use**:
- Ad group-level optimization
- Identifying high and low performers
- Detailed performance analysis

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `ad_group_id` (Filter to specific ad group)
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Ad group metrics including impressions, clicks, conversions, and quality score.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_7_DAYS"

**Related Tools**: google_ads_campaign_performance, google_ads_keyword_performance, google_ads_create_ad_group

---

#### google_ads_ad_performance
**Category**: 📝 Ad Management

**What it does**: Analyze performance of individual ads with detailed metrics.

**When to use**:
- A/B testing ad copy
- Identifying top-performing ads
- Optimizing ad creative

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `ad_group_id` (Filter to specific ad group)
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Ad performance metrics with headlines, descriptions, and CTR.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_create_responsive_search_ad, google_ads_update_ad_status, google_ads_list_ads

---

#### google_ads_apply_recommendation
**Category**: 🤖 Automation & Optimization

**What it does**: Apply a single optimization recommendation from Google's AI.

**When to use**:
- After reviewing individual recommendations
- Implementing specific Google-suggested optimizations
- Testing the impact of a single recommendation

**Required**:
- `customer_id` (Customer ID)
- `recommendation_resource_name` (Resource name from get_recommendations)

**Optional**: None

**Returns**: Success confirmation with implementation details.

**Example Values**:
- customer_id: "1234567890"
- recommendation_resource_name: "customers/1234567890/recommendations/12345"

**Related Tools**: google_ads_get_recommendations, google_ads_bulk_apply_recommendations, google_ads_dismiss_recommendation

---

#### google_ads_apply_recommendations_by_type
**Category**: 🤖 Automation & Optimization

**What it does**: Apply all recommendations of a specific type in bulk.

**When to use**:
- Bulk-apply all keyword recommendations
- Apply all budget recommendations at once
- Category-specific optimization initiatives

**Required**:
- `customer_id` (Customer ID)
- `recommendation_type` (Type: KEYWORD, CAMPAIGN_BUDGET, etc.)

**Optional**:
- `max_to_apply` (Maximum number to apply, prevents over-application)

**Returns**: Count of applied recommendations by type with details.

**Example Values**:
- customer_id: "1234567890"
- recommendation_type: "KEYWORD"
- max_to_apply: 10

**Related Tools**: google_ads_get_recommendations, google_ads_bulk_apply_recommendations, google_ads_get_recommendation_insights

---

#### google_ads_auction_insights
**Category**: 💡 AI Insights

**What it does**: Get competitive auction intelligence and impression share metrics.

**When to use**:
- Understanding competitive positioning
- Bid strategy optimization
- Identifying whether budget or ad rank is limiting performance

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Campaign ID)

**Optional**:
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Impression share metrics with primary constraints (BUDGET vs AD_RANK).

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_search_impression_share, google_ads_budget_recommendations, google_ads_performance_insights

---

#### google_ads_auto_apply_safe_recommendations
**Category**: 🤖 Automation & Optimization

**What it does**: Automatically apply low-risk, high-impact recommendations without manual review.

**When to use**:
- Regular automated optimization schedules
- Applying safe optimizations at scale
- Testing recommendation impact with dry run

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `dry_run` (Preview without applying, default: True)

**Returns**: List of applied or to-be-applied recommendations with impact estimates.

**Example Values**:
- customer_id: "1234567890"
- dry_run: false

**Related Tools**: google_ads_get_recommendations, google_ads_apply_recommendation, google_ads_get_optimization_score

---

---

### B

#### google_ads_batch_add_keywords
**Category**: ⚡ Batch Operations

**What it does**: Add multiple keywords to ad groups in a single batch operation.

**When to use**:
- Populating new ad groups with keyword lists
- Importing keywords from research tools
- Bulk keyword expansion campaigns

**Required**:
- `customer_id` (Customer ID)
- `keywords_json` (JSON array of keyword configurations with match types)

**Optional**: None

**Returns**: Table showing successfully added keywords with their IDs.

**Example Values**:
- customer_id: "1234567890"
- keywords_json: `[{"ad_group_id": "12345678", "text": "running shoes", "match_type": "EXACT", "cpc_bid": 1.50}]`

**Related Tools**: google_ads_batch_create_ad_groups, google_ads_batch_update_bids, google_ads_keyword_performance

---

#### google_ads_batch_create_ad_groups
**Category**: ⚡ Batch Operations

**What it does**: Create multiple ad groups across campaigns in a single operation.

**When to use**:
- Setting up new campaign structure
- Expanding existing campaigns with new ad groups
- Migrating account structure from another platform

**Required**:
- `customer_id` (Customer ID)
- `ad_groups_json` (JSON array of ad group configurations)

**Optional**: None

**Returns**: Batch operation result with success/failure details for each ad group.

**Example Values**:
- customer_id: "1234567890"
- ad_groups_json: `[{"name": "Ad Group 1", "campaign_id": "12345678", "cpc_bid": 2.50}]`

**Related Tools**: google_ads_batch_create_campaigns, google_ads_batch_add_keywords, google_ads_ad_group_performance

---

#### google_ads_batch_create_ads
**Category**: ⚡ Batch Operations

**What it does**: Create multiple responsive search ads in batch across ad groups.

**When to use**:
- Launching campaigns with multiple ad variations
- A/B testing different ad copy combinations
- Scaling ad creative across ad groups

**Required**:
- `customer_id` (Customer ID)
- `ads_json` (JSON array with headlines (3-15), descriptions (2-4), final_urls)

**Optional**: None

**Returns**: List of created ad IDs with status.

**Example Values**:
- customer_id: "1234567890"
- ads_json: `[{"ad_group_id": "12345678", "headlines": ["Best Running Shoes", "Free Shipping", "Shop Now"], "descriptions": ["Premium quality shoes", "Order today"], "final_urls": ["https://example.com"]}]`

**Related Tools**: google_ads_batch_create_ad_groups, google_ads_ad_performance, google_ads_create_responsive_search_ad

---

#### google_ads_batch_create_campaigns
**Category**: ⚡ Batch Operations

**What it does**: Create multiple campaigns simultaneously with support for partial failure handling.

**When to use**:
- Launching multiple campaigns at once
- Migrating from another advertising platform
- Setting up seasonal campaign portfolios

**Required**:
- `customer_id` (Google Ads customer ID - 10 digits, no hyphens)
- `campaigns_json` (JSON array of campaign configurations)

**Optional**: None

**Returns**: Formatted markdown report showing succeeded/failed campaigns with details.

**Example Values**:
- customer_id: "1234567890"
- campaigns_json: `[{"name": "Holiday Campaign", "budget_amount": 50.00, "type": "SEARCH"}]`

**Related Tools**: google_ads_batch_create_ad_groups, google_ads_campaign_performance, google_ads_update_campaign_budget

---

#### google_ads_batch_enable_campaigns
**Category**: ⚡ Batch Operations

**What it does**: Enable multiple paused campaigns in one operation.

**When to use**:
- Resuming campaigns after seasonal pauses
- Re-activating campaigns after budget approval
- Enabling campaigns after testing period

**Required**:
- `customer_id` (Customer ID)
- `campaign_ids` (Comma-separated campaign IDs)

**Optional**: None

**Returns**: List of enabled campaign IDs with confirmation.

**Example Values**:
- customer_id: "1234567890"
- campaign_ids: "12345678,87654321,11111111"

**Related Tools**: google_ads_batch_pause_campaigns, google_ads_batch_status_change, google_ads_update_campaign_status

---

#### google_ads_batch_pause_campaigns
**Category**: ⚡ Batch Operations

**What it does**: Pause multiple campaigns simultaneously.

**When to use**:
- Holiday pauses for seasonal businesses
- Budget constraints requiring temporary suspension
- Testing impact of specific campaigns

**Required**:
- `customer_id` (Customer ID)
- `campaign_ids` (Comma-separated campaign IDs)

**Optional**: None

**Returns**: List of paused campaign IDs.

**Example Values**:
- customer_id: "1234567890"
- campaign_ids: "12345678,87654321,11111111"

**Related Tools**: google_ads_batch_enable_campaigns, google_ads_batch_status_change, google_ads_update_campaign_status

---

#### google_ads_batch_status_change
**Category**: ⚡ Batch Operations

**What it does**: Change status for multiple entities (campaigns, ad groups, keywords, ads) in bulk.

**When to use**:
- Managing status across multiple entity types
- Seasonal activation/deactivation
- Cleaning up underperforming entities

**Required**:
- `customer_id` (Customer ID)
- `entity_type` (campaign, ad_group, keyword, or ad)
- `status_updates_json` (JSON array with entity_id and status)

**Optional**: None

**Returns**: Table showing updated status for each entity with confirmation.

**Example Values**:
- customer_id: "1234567890"
- entity_type: "campaign"
- status_updates_json: `[{"entity_id": "12345678", "status": "ENABLED"}]`

**Related Tools**: google_ads_batch_pause_campaigns, google_ads_batch_enable_campaigns, google_ads_update_campaign_status

---

#### google_ads_batch_update_bids
**Category**: ⚡ Batch Operations

**What it does**: Update CPC bids for multiple keywords or ad groups simultaneously.

**When to use**:
- Performance-based bid optimization
- Competitive adjustments across keywords
- Seasonal bid increases/decreases

**Required**:
- `customer_id` (Customer ID)
- `entity_type` ("keyword" or "ad_group")
- `bid_updates_json` (JSON array with entity IDs and new bids)

**Optional**: None

**Returns**: Table showing updated bids for each entity.

**Example Values**:
- customer_id: "1234567890"
- entity_type: "keyword"
- bid_updates_json: `[{"ad_group_id": "12345678", "criterion_id": "87654321", "cpc_bid": 2.50}]`

**Related Tools**: google_ads_batch_add_keywords, google_ads_keyword_performance, google_ads_set_portfolio_bid_strategy

---

#### google_ads_batch_update_budgets
**Category**: ⚡ Batch Operations

**What it does**: Update daily budgets for multiple campaigns at once.

**When to use**:
- Seasonal budget adjustments
- Portfolio rebalancing
- Responding to performance changes

**Required**:
- `customer_id` (Customer ID)
- `budget_updates_json` (JSON array with campaign_id and budget_amount)

**Optional**: None

**Returns**: Table of updated budgets with confirmation.

**Example Values**:
- customer_id: "1234567890"
- budget_updates_json: `[{"campaign_id": "12345678", "budget_amount": 75.00}]`

**Related Tools**: google_ads_update_campaign_budget, google_ads_budget_recommendations, google_ads_budget_pacing

---

#### google_ads_bid_simulation
**Category**: 💰 Bidding & Optimization

**What it does**: Simulate the impact of bid changes on performance metrics.

**When to use**:
- Testing bid change scenarios
- Understanding bid impact before changes
- Optimizing bid levels

**Required**:
- `customer_id` (Customer ID)
- `criterion_id` (Keyword or ad group criterion ID)
- `simulation_type` (CPC_BID, TARGET_CPA, TARGET_ROAS)

**Optional**:
- `bid_range_min` (Minimum bid to simulate)
- `bid_range_max` (Maximum bid to simulate)

**Returns**: Simulation results showing projected impressions, clicks, and conversions at different bid levels.

**Example Values**:
- customer_id: "1234567890"
- criterion_id: "87654321"
- simulation_type: "CPC_BID"
- bid_range_min: 1.00
- bid_range_max: 5.00

**Related Tools**: google_ads_batch_update_bids, google_ads_update_keyword_bid, google_ads_set_portfolio_bid_strategy

---

#### google_ads_budget_pacing
**Category**: 💡 AI Insights

**What it does**: Analyze budget pacing and spending velocity to ensure even spend throughout the month.

**When to use**:
- Mid-month budget reviews
- Identifying overpacing or underpacing campaigns
- Adjusting budgets to meet monthly targets

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Campaign ID to analyze)

**Optional**: None

**Returns**: Pacing status (OVERPACING, UNDERPACING, ON TRACK) with spend velocity and recommendations.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"

**Related Tools**: google_ads_budget_recommendations, google_ads_update_campaign_budget, google_ads_campaign_performance

---

#### google_ads_budget_recommendations
**Category**: 💡 AI Insights

**What it does**: Get AI-powered budget reallocation recommendations based on performance.

**When to use**:
- Monthly budget planning
- Rebalancing budgets across campaigns
- Identifying budget-constrained campaigns

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Prioritized recommendations with expected impact and suggested budget changes.

**Example Values**:
- customer_id: "1234567890"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_budget_pacing, google_ads_batch_update_budgets, google_ads_auction_insights

---

#### google_ads_bulk_apply_recommendations
**Category**: 🤖 Automation & Optimization

**What it does**: Apply multiple optimization recommendations at once.

**When to use**:
- After reviewing and approving multiple recommendations
- Efficient bulk implementation of optimizations
- Applying recommendations across campaigns

**Required**:
- `customer_id` (Customer ID)
- `recommendation_resource_names` (List of resource names from get_recommendations)

**Optional**: None

**Returns**: Count of applied recommendations with success details.

**Example Values**:
- customer_id: "1234567890"
- recommendation_resource_names: `["customers/1234567890/recommendations/12345", "customers/1234567890/recommendations/12346"]`

**Related Tools**: google_ads_apply_recommendation, google_ads_get_recommendations, google_ads_bulk_dismiss_recommendations

---

#### google_ads_bulk_dismiss_recommendations
**Category**: 🤖 Automation & Optimization

**What it does**: Dismiss multiple recommendations at once without applying them.

**When to use**:
- Cleaning up recommendation list
- Removing non-applicable recommendations
- Dismissing low-priority suggestions

**Required**:
- `customer_id` (Customer ID)
- `recommendation_resource_names` (List of resource names to dismiss)

**Optional**: None

**Returns**: Count of dismissed recommendations.

**Example Values**:
- customer_id: "1234567890"
- recommendation_resource_names: `["customers/1234567890/recommendations/12345", "customers/1234567890/recommendations/12346"]`

**Related Tools**: google_ads_dismiss_recommendation, google_ads_get_recommendations, google_ads_bulk_apply_recommendations

---

---

### C

#### google_ads_campaign_comparison
**Category**: 📈 Reporting & Analytics

**What it does**: Compare performance across multiple campaigns side-by-side with rankings.

**When to use**:
- Portfolio optimization
- A/B test analysis between campaigns
- Identifying top and bottom performers

**Required**:
- `customer_id` (Customer ID)
- `campaign_ids` (Comma-separated campaign IDs, 2-10 campaigns)

**Optional**:
- `date_range` (default: "LAST_30_DAYS")
- `response_format` (default: "markdown", options: "markdown" or "json")

**Returns**: Comparative table with rankings, share metrics, and optimization recommendations.

**Example Values**:
- customer_id: "1234567890"
- campaign_ids: "111111,222222,333333"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_account_performance, google_ads_campaign_performance, google_ads_budget_recommendations

---

#### google_ads_campaign_performance
**Category**: 📈 Reporting & Analytics

**What it does**: Get detailed performance metrics for campaigns with filtering options.

**When to use**:
- Daily campaign monitoring
- Campaign-level optimization
- Performance reporting

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Campaign metrics including impressions, clicks, CTR, cost, conversions, and ROAS.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_7_DAYS"

**Related Tools**: google_ads_account_performance, google_ads_campaign_comparison, google_ads_ad_group_performance

---

#### google_ads_compare_periods
**Category**: 📈 Reporting & Analytics

**What it does**: Compare performance metrics between two custom time periods.

**When to use**:
- Month-over-month analysis
- Year-over-year comparisons
- Before/after campaign change analysis

**Required**:
- `customer_id` (Customer ID)
- `current_start` (Current period start date, YYYY-MM-DD)
- `current_end` (Current period end date, YYYY-MM-DD)
- `previous_start` (Previous period start date, YYYY-MM-DD)
- `previous_end` (Previous period end date, YYYY-MM-DD)

**Optional**: None

**Returns**: Comparison table with absolute and percentage changes for all key metrics.

**Example Values**:
- customer_id: "1234567890"
- current_start: "2025-12-01"
- current_end: "2025-12-15"
- previous_start: "2025-11-01"
- previous_end: "2025-11-15"

**Related Tools**: google_ads_trend_analysis, google_ads_account_performance, google_ads_campaign_comparison

---

#### google_ads_create_ad_group
**Category**: 📁 Ad Group Management

**What it does**: Create a new ad group within a campaign.

**When to use**:
- Organizing campaign structure
- Grouping related keywords and ads
- Creating thematic ad groups

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Parent campaign ID)
- `ad_group_name` (Name for the ad group)

**Optional**:
- `cpc_bid` (Max CPC bid for ad group)
- `status` (ENABLED or PAUSED, default: ENABLED)

**Returns**: Created ad group ID and configuration details.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- ad_group_name: "Running Shoes - Men"
- cpc_bid: 2.50

**Related Tools**: google_ads_batch_create_ad_groups, google_ads_update_ad_group, google_ads_delete_ad_group

---

#### google_ads_create_app_campaign
**Category**: 📱 App Campaigns

**What it does**: Create a campaign specifically for mobile app promotion.

**When to use**:
- Promoting mobile app installs
- Driving app engagement
- App-specific advertising goals

**Required**:
- `customer_id` (Customer ID)
- `campaign_name` (Name for the app campaign)
- `budget_amount` (Daily budget in account currency)
- `app_id` (Mobile app ID or package name)
- `app_store` (App store platform: GOOGLE_PLAY or APPLE_APP_STORE)

**Optional**:
- `target_cpa` (Target cost per acquisition)
- `start_date` (Campaign start date, YYYY-MM-DD)
- `end_date` (Campaign end date, YYYY-MM-DD)

**Returns**: Created campaign ID and configuration details.

**Example Values**:
- customer_id: "1234567890"
- campaign_name: "Mobile App Install Campaign"
- budget_amount: 100.00
- app_id: "com.example.myapp"
- app_store: "GOOGLE_PLAY"
- target_cpa: 5.00

**Related Tools**: google_ads_update_app_campaign, google_ads_get_app_campaign_performance, google_ads_create_campaign

---

#### google_ads_create_call_extension
**Category**: 🔗 Ad Extensions

**What it does**: Add a call extension to show phone numbers in ads.

**When to use**:
- Driving phone call conversions
- Local business advertising
- Service-based businesses

**Required**:
- `customer_id` (Customer ID)
- `phone_number` (Phone number with country code)

**Optional**:
- `country_code` (2-letter country code, default: "US")
- `call_tracking_enabled` (Enable call tracking, default: true)

**Returns**: Created call extension ID and preview.

**Example Values**:
- customer_id: "1234567890"
- phone_number: "+1-555-123-4567"
- country_code: "US"
- call_tracking_enabled: true

**Related Tools**: google_ads_create_sitelink_extension, google_ads_create_callout_extension, google_ads_list_extensions

---

#### google_ads_create_callout_extension
**Category**: 🔗 Ad Extensions

**What it does**: Add callout extensions to highlight key benefits or features.

**When to use**:
- Showcasing unique selling points
- Adding extra text to ads
- Highlighting offers or features

**Required**:
- `customer_id` (Customer ID)
- `callout_text` (Callout text, up to 25 characters)

**Optional**:
- `campaign_id` (Apply to specific campaign)
- `ad_group_id` (Apply to specific ad group)

**Returns**: Created callout extension ID.

**Example Values**:
- customer_id: "1234567890"
- callout_text: "Free Shipping"
- campaign_id: "12345678"

**Related Tools**: google_ads_create_sitelink_extension, google_ads_create_structured_snippet, google_ads_list_extensions

---

#### google_ads_create_campaign
**Category**: 🎯 Campaign Management

**What it does**: Create a new campaign with basic configuration.

**When to use**:
- Starting a new advertising initiative
- Creating test campaigns
- Setting up campaign structure

**Required**:
- `customer_id` (Customer ID)
- `campaign_name` (Campaign name)
- `budget_amount` (Daily budget)
- `campaign_type` (SEARCH, DISPLAY, VIDEO, etc.)

**Optional**:
- `target_cpa` (Target cost per acquisition)
- `target_roas` (Target return on ad spend)
- `start_date` (YYYY-MM-DD)
- `end_date` (YYYY-MM-DD)

**Returns**: Created campaign ID and settings.

**Example Values**:
- customer_id: "1234567890"
- campaign_name: "Search Campaign - Shoes"
- budget_amount: 50.00
- campaign_type: "SEARCH"

**Related Tools**: google_ads_batch_create_campaigns, google_ads_update_campaign_budget, google_ads_update_campaign_status

---

#### google_ads_create_campaign_experiment
**Category**: 🎯 Campaign Management

**What it does**: Create a campaign experiment (A/B test) to test changes.

**When to use**:
- Testing bid strategy changes
- A/B testing campaign settings
- Validating optimization hypotheses

**Required**:
- `customer_id` (Customer ID)
- `base_campaign_id` (Original campaign to test against)
- `experiment_name` (Name for the experiment)
- `traffic_split_percent` (Percentage for experiment arm, 10-90)

**Optional**:
- `start_date` (Experiment start, YYYY-MM-DD)
- `end_date` (Experiment end, YYYY-MM-DD)

**Returns**: Created experiment ID and configuration.

**Example Values**:
- customer_id: "1234567890"
- base_campaign_id: "12345678"
- experiment_name: "Bid Strategy Test"
- traffic_split_percent: 50

**Related Tools**: google_ads_create_campaign, google_ads_campaign_comparison, google_ads_campaign_performance

---

#### google_ads_create_conversion_action
**Category**: 📊 Conversion Tracking

**What it does**: Create a new conversion action for tracking important user actions.

**When to use**:
- Setting up conversion tracking
- Tracking new conversion types
- Creating custom conversion events

**Required**:
- `customer_id` (Customer ID)
- `conversion_name` (Name for the conversion)
- `conversion_category` (PURCHASE, LEAD, SIGNUP, etc.)

**Optional**:
- `value` (Default conversion value)
- `counting_type` (ONE or EVERY, default: ONE)
- `click_through_lookback_days` (default: 30)

**Returns**: Created conversion action ID and tracking tag.

**Example Values**:
- customer_id: "1234567890"
- conversion_name: "Purchase"
- conversion_category: "PURCHASE"
- value: 50.00
- counting_type: "ONE"

**Related Tools**: google_ads_get_conversion_tag, google_ads_list_conversion_actions, google_ads_update_conversion_action

---

#### google_ads_create_customer_match_audience
**Category**: 👥 Audience Management

**What it does**: Create a customer match audience using your customer data (emails, phone numbers, addresses).

**When to use**:
- Targeting existing customers
- Creating lookalike audiences
- CRM data integration

**Required**:
- `customer_id` (Customer ID)
- `list_name` (Name for the customer match list)

**Optional**:
- `description` (List description)
- `membership_duration_days` (How long users stay in list, default: 540)

**Returns**: Created audience ID and upload instructions.

**Example Values**:
- customer_id: "1234567890"
- list_name: "VIP Customers"
- description: "High-value customers from CRM"
- membership_duration_days: 365

**Related Tools**: google_ads_upload_customer_match_data, google_ads_add_audience_to_campaign, google_ads_get_audience_performance

---

#### google_ads_create_display_ad
**Category**: 📝 Ad Management

**What it does**: Create a display ad with images and text.

**When to use**:
- Creating visual ads for Display Network
- Banner advertising
- Retargeting campaigns

**Required**:
- `customer_id` (Customer ID)
- `ad_group_id` (Ad group to add display ad to)
- `final_url` (Landing page URL)
- `marketing_image_url` (Image URL for ad)

**Optional**:
- `short_headline` (Short headline, up to 30 characters)
- `long_headline` (Long headline, up to 90 characters)
- `description` (Description text)
- `business_name` (Business name to display)

**Returns**: Created display ad ID.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"
- final_url: "https://example.com"
- marketing_image_url: "https://example.com/ad-image.jpg"
- short_headline: "Shop Now"
- long_headline: "Best Running Shoes - Free Shipping Today"

**Related Tools**: google_ads_create_responsive_search_ad, google_ads_ad_performance, google_ads_list_ads

---

#### google_ads_create_display_campaign
**Category**: 🎯 Campaign Management

**What it does**: Create a campaign optimized for the Google Display Network.

**When to use**:
- Brand awareness campaigns
- Retargeting campaigns
- Visual advertising initiatives

**Required**:
- `customer_id` (Customer ID)
- `campaign_name` (Campaign name)
- `budget_amount` (Daily budget)

**Optional**:
- `target_cpa` (Target cost per acquisition)
- `targeting_options` (Audience, placement, topic targeting)

**Returns**: Created display campaign ID.

**Example Values**:
- customer_id: "1234567890"
- campaign_name: "Display Campaign - Brand Awareness"
- budget_amount: 75.00
- target_cpa: 10.00

**Related Tools**: google_ads_create_campaign, google_ads_create_display_ad, google_ads_campaign_performance

---

#### google_ads_create_local_campaign
**Category**: 📍 Local Campaigns

**What it does**: Create a campaign optimized for driving local store visits and actions.

**When to use**:
- Promoting physical store locations
- Driving foot traffic to retail locations
- Local business advertising

**Required**:
- `customer_id` (Customer ID)
- `campaign_name` (Name for the local campaign)
- `budget_amount` (Daily budget)
- `location_ids` (Google My Business location IDs)

**Optional**:
- `target_cpa` (Target cost per acquisition)
- `optimization_goal` (STORE_VISITS or STORE_SALES)
- `radius_targets` (Geo-targeting radius around locations)

**Returns**: Created campaign ID with location targeting confirmation.

**Example Values**:
- customer_id: "1234567890"
- campaign_name: "Store Visit Campaign - Downtown"
- budget_amount: 75.00
- location_ids: `["12345", "67890"]`
- optimization_goal: "STORE_VISITS"

**Related Tools**: google_ads_update_local_campaign, google_ads_get_local_campaign_performance, google_ads_create_campaign

---

#### google_ads_create_negative_keyword_list
**Category**: 🔑 Keyword Management

**What it does**: Create a shared negative keyword list that can be applied to multiple campaigns.

**When to use**:
- Managing negative keywords at scale
- Applying consistent exclusions across campaigns
- Organizing negative keyword strategy

**Required**:
- `customer_id` (Customer ID)
- `list_name` (Name for the negative keyword list)

**Optional**:
- `keywords` (Initial list of negative keywords to add)

**Returns**: Created negative keyword list ID.

**Example Values**:
- customer_id: "1234567890"
- list_name: "Brand Exclusions"
- keywords: `["free", "cheap", "discount"]`

**Related Tools**: google_ads_add_negative_keyword, google_ads_search_terms, google_ads_wasted_spend_analysis

---

#### google_ads_create_performance_max_campaign
**Category**: ⭐ Performance Max

**What it does**: Create a Performance Max campaign that runs across all Google channels.

**When to use**:
- Running omnichannel campaigns
- Maximizing conversions across Google properties
- Automated campaign optimization

**Required**:
- `customer_id` (Customer ID)
- `campaign_name` (Campaign name)
- `budget_amount` (Daily budget)
- `conversion_goals` (List of conversion action IDs)

**Optional**:
- `target_roas` (Target return on ad spend)
- `target_cpa` (Target cost per acquisition)
- `final_urls` (Landing page URLs)

**Returns**: Created campaign ID and asset group setup instructions.

**Example Values**:
- customer_id: "1234567890"
- campaign_name: "Performance Max - Holiday"
- budget_amount: 200.00
- conversion_goals: `["123456", "789012"]`
- target_roas: 4.0

**Related Tools**: google_ads_create_pmax_asset_group, google_ads_update_pmax_campaign, google_ads_get_pmax_performance

---

#### google_ads_create_pmax_asset_group
**Category**: ⭐ Performance Max

**What it does**: Create an asset group within a Performance Max campaign.

**When to use**:
- Organizing creative assets by theme
- Setting up Performance Max campaigns
- Creating audience-specific asset groups

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Performance Max campaign ID)
- `asset_group_name` (Name for asset group)
- `final_urls` (Landing page URLs)

**Optional**:
- `path1` (URL path 1, up to 15 characters)
- `path2` (URL path 2, up to 15 characters)

**Returns**: Created asset group ID and asset upload instructions.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- asset_group_name: "Holiday Products"
- final_urls: `["https://example.com/holiday"]`

**Related Tools**: google_ads_add_pmax_asset, google_ads_create_performance_max_campaign, google_ads_get_pmax_performance

---

#### google_ads_create_price_extension
**Category**: 🔗 Ad Extensions

**What it does**: Add price extensions to showcase products/services with prices.

**When to use**:
- E-commerce advertising
- Service pricing transparency
- Highlighting product options

**Required**:
- `customer_id` (Customer ID)
- `price_qualifier` (FROM, UP_TO, AVERAGE, etc.)
- `items` (List of price items with header, description, price, url)

**Optional**:
- `language_code` (default: "en")
- `campaign_id` (Apply to specific campaign)

**Returns**: Created price extension ID.

**Example Values**:
- customer_id: "1234567890"
- price_qualifier: "FROM"
- items: `[{"header": "Running Shoes", "description": "Men's", "price": 89.99, "url": "https://example.com/shoes"}]`

**Related Tools**: google_ads_create_sitelink_extension, google_ads_create_promotion_extension, google_ads_list_extensions

---

#### google_ads_create_product_group
**Category**: 🛍️ Shopping Campaigns

**What it does**: Create a product group for Shopping campaign bid management.

**When to use**:
- Organizing Shopping campaign structure
- Bidding on specific product categories
- Segmenting product inventory

**Required**:
- `customer_id` (Customer ID)
- `ad_group_id` (Shopping ad group ID)
- `product_dimension` (BRAND, CATEGORY, ITEM_ID, etc.)

**Optional**:
- `dimension_value` (Specific value for the dimension)
- `cpc_bid` (Bid for this product group)

**Returns**: Created product group ID and configuration.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"
- product_dimension: "CATEGORY"
- dimension_value: "Electronics"
- cpc_bid: 1.50

**Related Tools**: google_ads_create_shopping_campaign, google_ads_update_product_bid, google_ads_get_shopping_performance

---

#### google_ads_create_promotion_extension
**Category**: 🔗 Ad Extensions

**What it does**: Add promotion extensions to highlight sales and special offers.

**When to use**:
- Seasonal promotions
- Limited-time offers
- Special sales events

**Required**:
- `customer_id` (Customer ID)
- `promotion_target` (What's on promotion)
- `discount_modifier` (UP_TO, PERCENT_OFF, etc.)

**Optional**:
- `percent_off` (Percentage discount)
- `money_amount_off` (Fixed amount discount)
- `promotion_code` (Promo code to display)
- `orders_over_amount` (Minimum order threshold)

**Returns**: Created promotion extension ID.

**Example Values**:
- customer_id: "1234567890"
- promotion_target: "Running Shoes"
- discount_modifier: "PERCENT_OFF"
- percent_off: 20

**Related Tools**: google_ads_create_price_extension, google_ads_create_callout_extension, google_ads_list_extensions

---

#### google_ads_create_remarketing_list
**Category**: 👥 Audience Management

**What it does**: Create a remarketing audience based on website visitors or app users.

**When to use**:
- Retargeting website visitors
- Building custom audiences from user behavior
- Creating conversion-based audiences

**Required**:
- `customer_id` (Customer ID)
- `list_name` (Remarketing list name)
- `rule_type` (Visitor behavior rule type)

**Optional**:
- `membership_duration_days` (default: 540)
- `prepopulation_status` (REQUESTED or NONE)

**Returns**: Created remarketing list ID and tracking tag instructions.

**Example Values**:
- customer_id: "1234567890"
- list_name: "Cart Abandoners"
- rule_type: "PAGE_VISIT"
- membership_duration_days: 90

**Related Tools**: google_ads_add_audience_to_campaign, google_ads_get_audience_performance, google_ads_create_customer_match_audience

---

#### google_ads_create_responsive_search_ad
**Category**: 📝 Ad Management

**What it does**: Create a responsive search ad with multiple headlines and descriptions.

**When to use**:
- Creating flexible ad copy
- Testing multiple headline/description combinations
- Optimizing ad relevance

**Required**:
- `customer_id` (Customer ID)
- `ad_group_id` (Ad group to add ad to)
- `headlines` (3-15 headline options)
- `descriptions` (2-4 description options)
- `final_urls` (Landing page URLs)

**Optional**:
- `path1` (URL path 1, up to 15 characters)
- `path2` (URL path 2, up to 15 characters)

**Returns**: Created ad ID and ad preview.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"
- headlines: `["Best Running Shoes", "Free Shipping", "Shop Now", "Premium Quality"]`
- descriptions: `["Get the best running shoes today", "Order now for free shipping"]`
- final_urls: `["https://example.com"]`

**Related Tools**: google_ads_batch_create_ads, google_ads_ad_performance, google_ads_create_display_ad

---

#### google_ads_create_search_campaign
**Category**: 🎯 Campaign Management

**What it does**: Create a campaign optimized for Google Search.

**When to use**:
- Search advertising campaigns
- Keyword-based targeting
- Intent-driven advertising

**Required**:
- `customer_id` (Customer ID)
- `campaign_name` (Campaign name)
- `budget_amount` (Daily budget)

**Optional**:
- `target_cpa` (Target cost per acquisition)
- `network_settings` (Search partners, display network)

**Returns**: Created search campaign ID.

**Example Values**:
- customer_id: "1234567890"
- campaign_name: "Search Campaign - Shoes"
- budget_amount: 50.00
- target_cpa: 15.00

**Related Tools**: google_ads_create_campaign, google_ads_create_ad_group, google_ads_add_keyword

---

#### google_ads_create_shopping_campaign
**Category**: 🛍️ Shopping Campaigns

**What it does**: Create a Google Shopping campaign for product listings.

**When to use**:
- Promoting e-commerce products
- Google Shopping Ads
- Product feed advertising

**Required**:
- `customer_id` (Customer ID)
- `campaign_name` (Shopping campaign name)
- `budget_amount` (Daily budget)
- `merchant_id` (Google Merchant Center account ID)
- `country_code` (Target country code, e.g., "US")

**Optional**:
- `priority` (Campaign priority: LOW, MEDIUM, HIGH)
- `enable_local` (Enable local inventory ads)
- `bidding_strategy_type` (MANUAL_CPC, TARGET_ROAS, MAXIMIZE_CLICKS)

**Returns**: Created shopping campaign ID and product group setup instructions.

**Example Values**:
- customer_id: "1234567890"
- campaign_name: "Shopping - Electronics"
- budget_amount: 150.00
- merchant_id: "123456789"
- country_code: "US"
- priority: "MEDIUM"

**Related Tools**: google_ads_update_shopping_campaign, google_ads_get_shopping_performance, google_ads_create_product_group

---

#### google_ads_create_sitelink_extension
**Category**: 🔗 Ad Extensions

**What it does**: Add sitelink extensions to provide additional links in ads.

**When to use**:
- Showcasing multiple landing pages
- Highlighting different product categories
- Improving ad real estate

**Required**:
- `customer_id` (Customer ID)
- `link_text` (Text for the sitelink, up to 25 characters)
- `final_urls` (Destination URL for the sitelink)

**Optional**:
- `description1` (First description line, up to 35 characters)
- `description2` (Second description line, up to 35 characters)
- `campaign_id` (Apply to specific campaign)

**Returns**: Created sitelink extension ID.

**Example Values**:
- customer_id: "1234567890"
- link_text: "Shop Men's Shoes"
- final_urls: `["https://example.com/mens"]`
- description1: "Premium running shoes"
- description2: "Free shipping available"

**Related Tools**: google_ads_create_callout_extension, google_ads_create_structured_snippet, google_ads_list_extensions

---

#### google_ads_create_structured_snippet
**Category**: 🔗 Ad Extensions

**What it does**: Add structured snippet extensions to highlight specific aspects of products/services.

**When to use**:
- Showcasing product features
- Highlighting service types
- Displaying brand variety

**Required**:
- `customer_id` (Customer ID)
- `header` (Predefined header type like BRANDS, TYPES, STYLES)
- `values` (List of values to display, 3-10 items)

**Optional**:
- `campaign_id` (Apply to specific campaign)
- `ad_group_id` (Apply to specific ad group)

**Returns**: Created structured snippet extension ID.

**Example Values**:
- customer_id: "1234567890"
- header: "BRANDS"
- values: `["Nike", "Adidas", "New Balance", "ASICS"]`

**Related Tools**: google_ads_create_sitelink_extension, google_ads_create_callout_extension, google_ads_list_extensions

---

#### google_ads_create_video_campaign
**Category**: 🎯 Campaign Management

**What it does**: Create a video campaign for YouTube advertising.

**When to use**:
- YouTube advertising
- Video marketing campaigns
- Brand awareness through video

**Required**:
- `customer_id` (Customer ID)
- `campaign_name` (Campaign name)
- `budget_amount` (Daily budget)

**Optional**:
- `video_ad_format` (SKIPPABLE, NON_SKIPPABLE, BUMPER, etc.)
- `target_cpm` (Target cost per thousand impressions)

**Returns**: Created video campaign ID.

**Example Values**:
- customer_id: "1234567890"
- campaign_name: "Video Campaign - Product Launch"
- budget_amount: 100.00
- video_ad_format: "SKIPPABLE"

**Related Tools**: google_ads_create_campaign, google_ads_campaign_performance, google_ads_update_campaign_budget

---

---

### D

#### google_ads_delete_ad
**Category**: 📝 Ad Management

**What it does**: Permanently delete an ad from an ad group.

**When to use**:
- Removing underperforming ads
- Cleaning up old creative
- Deleting policy-violating ads

**Required**:
- `customer_id` (Customer ID)
- `ad_id` (Ad resource ID to delete)

**Optional**: None

**Returns**: Confirmation of deletion.

**Example Values**:
- customer_id: "1234567890"
- ad_id: "customers/1234567890/ads/123456"

**Related Tools**: google_ads_update_ad_status, google_ads_list_ads, google_ads_create_responsive_search_ad

---

#### google_ads_delete_ad_group
**Category**: 📁 Ad Group Management

**What it does**: Permanently delete an ad group and all its contents.

**When to use**:
- Removing obsolete ad groups
- Campaign restructuring
- Cleaning up account structure

**Required**:
- `customer_id` (Customer ID)
- `ad_group_id` (Ad group resource ID to delete)

**Optional**: None

**Returns**: Confirmation of deletion.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "customers/1234567890/adGroups/12345678"

**Related Tools**: google_ads_create_ad_group, google_ads_update_ad_group, google_ads_list_ad_groups

---

#### google_ads_delete_campaign
**Category**: 🎯 Campaign Management

**What it does**: Permanently delete a campaign.

**When to use**:
- Removing completed campaigns
- Cleaning up test campaigns
- Account housekeeping

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Campaign ID to delete)

**Optional**: None

**Returns**: Confirmation of deletion.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"

**Related Tools**: google_ads_update_campaign_status, google_ads_create_campaign, google_ads_list_campaigns

---

#### google_ads_device_performance
**Category**: 📈 Reporting & Analytics

**What it does**: Analyze performance breakdown by device type (mobile, desktop, tablet).

**When to use**:
- Setting device bid adjustments
- Understanding mobile vs desktop performance
- Optimizing for specific devices

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Performance breakdown by device with share of spend and conversion rates.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_set_device_bid_adjustment, google_ads_campaign_performance, google_ads_performance_insights

---

#### google_ads_dismiss_recommendation
**Category**: 🤖 Automation & Optimization

**What it does**: Dismiss a single recommendation without applying it.

**When to use**:
- Removing non-applicable recommendations
- Clearing low-priority suggestions
- Managing recommendation queue

**Required**:
- `customer_id` (Customer ID)
- `recommendation_resource_name` (Resource name to dismiss)

**Optional**: None

**Returns**: Success confirmation with dismissal timestamp.

**Example Values**:
- customer_id: "1234567890"
- recommendation_resource_name: "customers/1234567890/recommendations/12345"

**Related Tools**: google_ads_bulk_dismiss_recommendations, google_ads_get_recommendations, google_ads_apply_recommendation

---

---

### E

#### google_ads_export_to_csv
**Category**: ⚡ Batch Operations

**What it does**: Export account structure (campaigns, keywords) to CSV format.

**When to use**:
- Creating account backups
- External data analysis in Excel
- Migrating to another platform

**Required**:
- `customer_id` (Customer ID)
- `entity_type` ("campaigns" or "keywords")

**Optional**:
- `campaign_id` (Filter keywords export to specific campaign)

**Returns**: CSV formatted data in code block ready for download.

**Example Values**:
- customer_id: "1234567890"
- entity_type: "campaigns"

**Related Tools**: google_ads_import_from_csv, google_ads_account_performance, google_ads_custom_query

---

---

### G

#### google_ads_geographic_performance
**Category**: 📈 Reporting & Analytics

**What it does**: Break down performance by geographic location (country, region, city).

**When to use**:
- Identifying high-performing regions
- Optimizing geo-targeting
- Regional budget allocation

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Performance metrics by location with country/region data and conversion rates.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_set_location_bid_adjustment, google_ads_campaign_performance, google_ads_device_performance

---

#### google_ads_get_app_campaign_performance
**Category**: 📱 App Campaigns

**What it does**: Get performance metrics for app campaigns including install data.

**When to use**:
- Monitoring app install campaigns
- Analyzing app engagement metrics
- Optimizing app promotion spend

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (App campaign ID)

**Optional**:
- `date_range` (default: "LAST_30_DAYS")

**Returns**: App-specific metrics including installs, in-app actions, and cost per install.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_7_DAYS"

**Related Tools**: google_ads_create_app_campaign, google_ads_update_app_campaign, google_ads_campaign_performance

---

#### google_ads_get_audience_performance
**Category**: 👥 Audience Management

**What it does**: Analyze performance of audience segments across campaigns.

**When to use**:
- Evaluating audience targeting effectiveness
- Comparing audience segments
- Optimizing audience bid adjustments

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `audience_id` (Filter to specific audience)
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Performance metrics by audience segment with reach and conversion data.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_add_audience_to_campaign, google_ads_create_remarketing_list, google_ads_create_customer_match_audience

---

#### google_ads_get_conversion_performance
**Category**: 📊 Conversion Tracking

**What it does**: Analyze conversion performance across campaigns and conversion actions.

**When to use**:
- Understanding conversion trends
- Analyzing conversion funnel
- Optimizing for specific conversion types

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `conversion_action_id` (Filter to specific conversion)
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Conversion metrics with cost per conversion and conversion rate.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_create_conversion_action, google_ads_list_conversion_actions, google_ads_upload_offline_conversions

---

#### google_ads_get_conversion_tag
**Category**: 📊 Conversion Tracking

**What it does**: Get the conversion tracking tag code for website installation.

**When to use**:
- Setting up conversion tracking
- Providing tag to web developer
- Troubleshooting tracking implementation

**Required**:
- `customer_id` (Customer ID)
- `conversion_action_id` (Conversion action resource ID)

**Optional**: None

**Returns**: Global site tag code and event snippet for installation.

**Example Values**:
- customer_id: "1234567890"
- conversion_action_id: "customers/1234567890/conversionActions/123456"

**Related Tools**: google_ads_create_conversion_action, google_ads_list_conversion_actions, google_ads_verify_conversion_tag

---

#### google_ads_get_keyword_ideas
**Category**: 🔑 Keyword Management

**What it does**: Get keyword suggestions and search volume data for keyword research.

**When to use**:
- Discovering new keyword opportunities
- Expanding keyword lists
- Understanding search volume

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `seed_keywords` (Starting keywords for ideas)
- `url` (Website URL for keyword ideas)
- `location_ids` (Geographic targeting)
- `language_code` (default: "en")

**Returns**: Keyword ideas with search volume, competition, and suggested bids.

**Example Values**:
- customer_id: "1234567890"
- seed_keywords: `["running shoes", "athletic footwear"]`
- location_ids: `["2840"]`
- language_code: "en"

**Related Tools**: google_ads_keyword_research, google_ads_add_keyword, google_ads_batch_add_keywords

---

#### google_ads_get_local_campaign_performance
**Category**: 📍 Local Campaigns

**What it does**: Get performance metrics for local campaigns including store visit data.

**When to use**:
- Monitoring local campaign effectiveness
- Analyzing store visit conversions
- Optimizing local targeting

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Local campaign ID)

**Optional**:
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Local-specific metrics including estimated store visits and local actions.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_create_local_campaign, google_ads_update_local_campaign, google_ads_campaign_performance

---

#### google_ads_get_optimization_score
**Category**: 🤖 Automation & Optimization

**What it does**: Get account optimization score (0-100%) with breakdown by recommendation type.

**When to use**:
- Monthly performance reviews
- Executive reporting on account health
- Identifying optimization opportunities

**Required**:
- `customer_id` (Customer ID)

**Optional**: None

**Returns**: Optimization score percentage with breakdown by recommendation category.

**Example Values**:
- customer_id: "1234567890"

**Related Tools**: google_ads_get_recommendations, google_ads_performance_insights, google_ads_account_performance

---

#### google_ads_get_pmax_performance
**Category**: ⭐ Performance Max

**What it does**: Get performance metrics for Performance Max campaigns.

**When to use**:
- Monitoring Performance Max campaign performance
- Analyzing cross-channel results
- Optimizing Performance Max strategies

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Performance Max campaign ID)

**Optional**:
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Performance Max metrics including asset group performance and channel breakdown.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_create_performance_max_campaign, google_ads_update_pmax_campaign, google_ads_create_pmax_asset_group

---

#### google_ads_get_recommendation_history
**Category**: 🤖 Automation & Optimization

**What it does**: View history of recommendation applications and dismissals.

**When to use**:
- Auditing optimization activities
- Tracking what recommendations were applied
- Understanding optimization timeline

**Required**:
- `customer_id` (Customer ID)
- `start_date` (History start date, YYYY-MM-DD)
- `end_date` (History end date, YYYY-MM-DD)

**Optional**: None

**Returns**: Chronological list of recommendation changes with dates and types.

**Example Values**:
- customer_id: "1234567890"
- start_date: "2025-11-01"
- end_date: "2025-12-17"

**Related Tools**: google_ads_get_recommendations, google_ads_apply_recommendation, google_ads_get_optimization_score

---

#### google_ads_get_recommendation_insights
**Category**: 🤖 Automation & Optimization

**What it does**: Get aggregate insights about recommendations and their potential impact.

**When to use**:
- High-level optimization planning
- Understanding total potential improvement
- Prioritizing recommendation categories

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)

**Returns**: Total potential impact across all recommendations with category breakdown.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"

**Related Tools**: google_ads_get_recommendations, google_ads_get_optimization_score, google_ads_bulk_apply_recommendations

---

#### google_ads_get_recommendations
**Category**: 🤖 Automation & Optimization

**What it does**: Get Google's AI-powered optimization recommendations for your account.

**When to use**:
- Weekly optimization reviews
- Account audits
- Identifying quick wins

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `recommendation_types` (Filter by types: KEYWORD, CAMPAIGN_BUDGET, etc.)
- `campaign_id` (Filter to specific campaign)
- `response_format` (default: "markdown", options: "markdown" or "json")

**Returns**: List of recommendations with projected impact and implementation details.

**Example Values**:
- customer_id: "1234567890"
- recommendation_types: `["KEYWORD", "CAMPAIGN_BUDGET"]`
- response_format: "markdown"

**Related Tools**: google_ads_apply_recommendation, google_ads_bulk_apply_recommendations, google_ads_get_optimization_score

---

#### google_ads_get_shopping_performance
**Category**: 🛍️ Shopping Campaigns

**What it does**: Get performance metrics for Shopping campaigns with product group breakdown.

**When to use**:
- Monitoring Shopping campaign performance
- Analyzing product group effectiveness
- Optimizing product bidding

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Shopping campaign ID)

**Optional**:
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Shopping-specific metrics including product impressions, clicks, and ROAS by product group.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_create_shopping_campaign, google_ads_update_shopping_campaign, google_ads_create_product_group

---

---

### I

#### google_ads_import_from_csv
**Category**: ⚡ Batch Operations

**What it does**: Import entities from CSV format for bulk creation.

**When to use**:
- Migrating from other advertising platforms
- Restoring from backup
- Bulk account setup

**Required**:
- `customer_id` (Customer ID)
- `entity_type` ("campaigns" or "keywords")
- `csv_data` (CSV formatted data with header row)

**Optional**: None

**Returns**: Import result with success/failure details for each row.

**Example Values**:
- customer_id: "1234567890"
- entity_type: "campaigns"
- csv_data: `"Campaign Name,Budget,Type\nHoliday Campaign,50.00,SEARCH"`

**Related Tools**: google_ads_export_to_csv, google_ads_batch_create_campaigns, google_ads_batch_add_keywords

---

---

### L

#### google_ads_list_ad_groups
**Category**: 📁 Ad Group Management

**What it does**: List all ad groups in an account or campaign.

**When to use**:
- Reviewing account structure
- Finding ad group IDs
- Auditing ad group organization

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)

**Returns**: List of ad groups with names, IDs, status, and CPC bids.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"

**Related Tools**: google_ads_list_campaigns, google_ads_create_ad_group, google_ads_ad_group_performance

---

#### google_ads_list_ads
**Category**: 📝 Ad Management

**What it does**: List all ads in an account, campaign, or ad group.

**When to use**:
- Reviewing ad creative
- Finding ad IDs
- Auditing ad inventory

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `ad_group_id` (Filter to specific ad group)

**Returns**: List of ads with headlines, descriptions, URLs, and status.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"

**Related Tools**: google_ads_ad_performance, google_ads_create_responsive_search_ad, google_ads_update_ad_status

---

#### google_ads_list_campaigns
**Category**: 🎯 Campaign Management

**What it does**: List all campaigns in an account.

**When to use**:
- Reviewing campaign inventory
- Finding campaign IDs
- Account structure audits

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `status_filter` (Filter by ENABLED, PAUSED, REMOVED)

**Returns**: List of campaigns with names, IDs, budgets, types, and status.

**Example Values**:
- customer_id: "1234567890"
- status_filter: "ENABLED"

**Related Tools**: google_ads_campaign_performance, google_ads_create_campaign, google_ads_update_campaign_status

---

#### google_ads_list_conversion_actions
**Category**: 📊 Conversion Tracking

**What it does**: List all conversion actions configured in the account.

**When to use**:
- Reviewing conversion tracking setup
- Auditing conversion actions
- Finding conversion action IDs

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `include_hidden` (Include hidden conversions, default: false)

**Returns**: List of all conversion actions with names, IDs, categories, and tracking status.

**Example Values**:
- customer_id: "1234567890"
- include_hidden: false

**Related Tools**: google_ads_create_conversion_action, google_ads_get_conversion_tag, google_ads_update_conversion_action

---

#### google_ads_list_extensions
**Category**: 🔗 Ad Extensions

**What it does**: List all ad extensions in the account.

**When to use**:
- Reviewing extension inventory
- Finding extension IDs
- Auditing extension usage

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `extension_type` (Filter by SITELINK, CALLOUT, CALL, etc.)

**Returns**: List of extensions with type, text/content, and status.

**Example Values**:
- customer_id: "1234567890"
- extension_type: "SITELINK"

**Related Tools**: google_ads_create_sitelink_extension, google_ads_create_callout_extension, google_ads_create_call_extension

---

---

### O

#### google_ads_opportunity_finder
**Category**: 💡 AI Insights

**What it does**: Find optimization opportunities across the account by combining multiple analyses.

**When to use**:
- Quarterly optimization reviews
- Finding quick wins
- Comprehensive account audits

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `opportunity_type` (default: "ALL", options: ALL, BUDGET, WASTE, PERFORMANCE)

**Returns**: Prioritized list of opportunities with expected impact and implementation steps.

**Example Values**:
- customer_id: "1234567890"
- opportunity_type: "ALL"

**Related Tools**: google_ads_performance_insights, google_ads_wasted_spend_analysis, google_ads_budget_recommendations

---

---

### P

#### google_ads_performance_forecaster
**Category**: 💡 AI Insights

**What it does**: Predict future campaign performance based on historical trends.

**When to use**:
- Budget planning
- Performance projections
- Setting realistic goals

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Campaign ID to forecast)

**Optional**:
- `forecast_days` (Number of days to forecast, 7-90, default: 30)

**Returns**: Projected metrics (spend, conversions, ROAS) with confidence ranges.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- forecast_days: 30

**Related Tools**: google_ads_trend_analysis, google_ads_budget_pacing, google_ads_campaign_performance

---

#### google_ads_performance_insights
**Category**: 💡 AI Insights

**What it does**: Get AI-powered performance analysis with actionable recommendations.

**When to use**:
- Weekly optimization reviews
- Troubleshooting underperformance
- Identifying improvement opportunities

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `entity_type` (default: "CAMPAIGN", options: CAMPAIGN, AD_GROUP, KEYWORD, AD)
- `entity_id` (Specific entity ID to analyze)
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Performance insights grouped by severity (HIGH, MEDIUM, POSITIVE) with specific recommendations.

**Example Values**:
- customer_id: "1234567890"
- entity_type: "CAMPAIGN"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_trend_analysis, google_ads_opportunity_finder, google_ads_get_recommendations

---

---

### R

#### google_ads_remove_keyword
**Category**: 🔑 Keyword Management

**What it does**: Remove a keyword from an ad group.

**When to use**:
- Eliminating underperforming keywords
- Cleaning up keyword lists
- Refining targeting

**Required**:
- `customer_id` (Customer ID)
- `ad_group_id` (Ad group containing keyword)
- `criterion_id` (Keyword criterion ID)

**Optional**: None

**Returns**: Confirmation of keyword removal.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"
- criterion_id: "87654321"

**Related Tools**: google_ads_add_keyword, google_ads_keyword_performance, google_ads_wasted_spend_analysis

---

---

### S

#### google_ads_search_impression_share
**Category**: 📈 Reporting & Analytics

**What it does**: Get impression share metrics showing auction visibility and lost opportunities.

**When to use**:
- Budget planning
- Competitive analysis
- Understanding auction performance

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Impression share breakdown with lost IS by budget and lost IS by rank.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_auction_insights, google_ads_budget_recommendations, google_ads_account_performance

---

#### google_ads_search_terms
**Category**: 🔑 Keyword Management

**What it does**: View actual search queries that triggered your ads.

**When to use**:
- Finding new keyword opportunities
- Identifying negative keywords
- Understanding user search behavior

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `ad_group_id` (Filter to specific ad group)
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Search terms with impressions, clicks, conversions, and match type.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_7_DAYS"

**Related Tools**: google_ads_add_keyword, google_ads_add_negative_keyword, google_ads_keyword_performance

---

#### google_ads_set_ad_group_bid
**Category**: 📁 Ad Group Management

**What it does**: Set the default CPC bid for an ad group.

**When to use**:
- Adjusting ad group bids
- Optimizing bid levels
- Testing bid changes

**Required**:
- `customer_id` (Customer ID)
- `ad_group_id` (Ad group to update)
- `cpc_bid` (New max CPC bid)

**Optional**: None

**Returns**: Confirmation of updated bid.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"
- cpc_bid: 3.00

**Related Tools**: google_ads_batch_update_bids, google_ads_update_keyword_bid, google_ads_ad_group_performance

---

#### google_ads_set_ad_schedule
**Category**: 🎯 Campaign Management

**What it does**: Set ad scheduling (dayparting) for a campaign.

**When to use**:
- Limiting ads to specific hours/days
- Optimizing for high-converting times
- Budget management through scheduling

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Campaign to schedule)
- `schedule_rules` (Days and hours to run ads)

**Optional**:
- `bid_modifier` (Bid adjustment for scheduled times)

**Returns**: Confirmation of ad schedule with active periods.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- schedule_rules: `[{"day": "MONDAY", "start_hour": 9, "end_hour": 17}]`
- bid_modifier: 1.20

**Related Tools**: google_ads_time_performance, google_ads_create_campaign, google_ads_set_device_bid_adjustment

---

#### google_ads_set_campaign_targeting
**Category**: 🎯 Campaign Management

**What it does**: Configure targeting settings for a campaign.

**When to use**:
- Setting up campaign targeting
- Refining audience reach
- Geo and demographic targeting

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Campaign to target)

**Optional**:
- `location_ids` (Geographic targeting)
- `language_codes` (Language targeting)
- `age_ranges` (Age demographic targeting)
- `genders` (Gender targeting)

**Returns**: Confirmation of targeting settings.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- location_ids: `["2840"]`
- language_codes: `["en"]`

**Related Tools**: google_ads_set_location_targeting, google_ads_set_language_targeting, google_ads_create_campaign

---

#### google_ads_set_conversion_value_rules
**Category**: 📊 Conversion Tracking

**What it does**: Set rules for dynamically adjusting conversion values.

**When to use**:
- Value-based bidding optimization
- Adjusting conversion values by segment
- Smart bidding enhancements

**Required**:
- `customer_id` (Customer ID)
- `rule_name` (Name for the value rule)
- `value_adjustment` (Adjustment type and amount)

**Optional**:
- `geo_location` (Apply to specific locations)
- `device` (Apply to specific devices)
- `audience` (Apply to specific audiences)

**Returns**: Created value rule ID and configuration.

**Example Values**:
- customer_id: "1234567890"
- rule_name: "Mobile Premium"
- value_adjustment: 1.20
- device: "MOBILE"

**Related Tools**: google_ads_create_conversion_action, google_ads_get_conversion_performance, google_ads_list_conversion_actions

---

#### google_ads_set_demographic_bid_adjustment
**Category**: 💰 Bidding & Optimization

**What it does**: Set bid adjustments based on demographic targeting.

**When to use**:
- Optimizing bids by age/gender
- Demographic performance optimization
- Targeted bid strategies

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` or `ad_group_id` (Where to apply adjustment)
- `demographic_type` (AGE_RANGE or GENDER)
- `demographic_value` (Specific age range or gender)
- `bid_modifier` (Adjustment multiplier, e.g., 1.20 for +20%)

**Optional**: None

**Returns**: Confirmation of demographic bid adjustment.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- demographic_type: "AGE_RANGE"
- demographic_value: "25-34"
- bid_modifier: 1.30

**Related Tools**: google_ads_set_device_bid_adjustment, google_ads_set_location_bid_adjustment, google_ads_campaign_performance

---

#### google_ads_set_device_bid_adjustment
**Category**: 💰 Bidding & Optimization

**What it does**: Set bid adjustments for different device types.

**When to use**:
- Optimizing mobile vs desktop bids
- Device-specific bid strategies
- Performance-based device adjustments

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` or `ad_group_id` (Where to apply adjustment)
- `device` (MOBILE, DESKTOP, or TABLET)
- `bid_modifier` (Adjustment multiplier, e.g., 1.20 for +20%)

**Optional**: None

**Returns**: Confirmation of device bid adjustment.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- device: "MOBILE"
- bid_modifier: 1.25

**Related Tools**: google_ads_device_performance, google_ads_set_location_bid_adjustment, google_ads_campaign_performance

---

#### google_ads_set_language_targeting
**Category**: 🎯 Campaign Management

**What it does**: Set language targeting for a campaign.

**When to use**:
- Targeting specific language speakers
- Multi-language campaigns
- Regional language optimization

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Campaign to target)
- `language_codes` (List of language codes like "en", "es", "fr")

**Optional**: None

**Returns**: Confirmation of language targeting.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- language_codes: `["en", "es"]`

**Related Tools**: google_ads_set_location_targeting, google_ads_set_campaign_targeting, google_ads_create_campaign

---

#### google_ads_set_location_bid_adjustment
**Category**: 💰 Bidding & Optimization

**What it does**: Set bid adjustments for specific geographic locations.

**When to use**:
- Optimizing bids by region
- Geographic performance optimization
- Location-based bid strategies

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Campaign to adjust)
- `location_id` (Geographic location ID)
- `bid_modifier` (Adjustment multiplier, e.g., 1.20 for +20%)

**Optional**: None

**Returns**: Confirmation of location bid adjustment.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- location_id: "1023191"
- bid_modifier: 1.15

**Related Tools**: google_ads_geographic_performance, google_ads_set_device_bid_adjustment, google_ads_set_location_targeting

---

#### google_ads_set_location_targeting
**Category**: 🎯 Campaign Management

**What it does**: Set geographic targeting for a campaign.

**When to use**:
- Defining campaign geography
- Local advertising
- Regional targeting strategies

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Campaign to target)
- `location_ids` (List of geographic location IDs)

**Optional**:
- `location_type` (PRESENCE or INTEREST, default: PRESENCE)

**Returns**: Confirmation of location targeting.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- location_ids: `["2840", "1023191"]`
- location_type: "PRESENCE"

**Related Tools**: google_ads_set_language_targeting, google_ads_geographic_performance, google_ads_set_location_bid_adjustment

---

#### google_ads_set_portfolio_bid_strategy
**Category**: 💰 Bidding & Optimization

**What it does**: Apply a portfolio bidding strategy across multiple campaigns.

**When to use**:
- Automated bidding across campaigns
- Smart bidding strategies
- Portfolio-level optimization

**Required**:
- `customer_id` (Customer ID)
- `strategy_name` (Name for the bid strategy)
- `strategy_type` (TARGET_CPA, TARGET_ROAS, MAXIMIZE_CONVERSIONS, etc.)

**Optional**:
- `target_cpa` (Target cost per acquisition for TARGET_CPA)
- `target_roas` (Target ROAS for TARGET_ROAS)
- `campaign_ids` (Campaigns to apply strategy to)

**Returns**: Created bid strategy ID and configuration.

**Example Values**:
- customer_id: "1234567890"
- strategy_name: "Portfolio Target CPA"
- strategy_type: "TARGET_CPA"
- target_cpa: 15.00
- campaign_ids: `["12345678", "87654321"]`

**Related Tools**: google_ads_batch_update_bids, google_ads_bid_simulation, google_ads_campaign_performance

---

---

### T

#### google_ads_time_performance
**Category**: 📈 Reporting & Analytics

**What it does**: Analyze performance by hour of day and day of week.

**When to use**:
- Ad scheduling optimization
- Dayparting strategy
- Identifying optimal times for ad delivery

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `date_range` (default: "LAST_30_DAYS")

**Returns**: Performance grouped by time periods (morning, afternoon, evening, night) and day of week.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- date_range: "LAST_30_DAYS"

**Related Tools**: google_ads_set_ad_schedule, google_ads_campaign_performance, google_ads_device_performance

---

#### google_ads_trend_analysis
**Category**: 💡 AI Insights

**What it does**: Analyze performance trends over time and detect anomalies.

**When to use**:
- Detecting performance changes
- Identifying unusual data points
- Understanding trend direction

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `campaign_id` (Filter to specific campaign)
- `lookback_days` (7-90 days, default: 30)

**Returns**: Trend direction (INCREASING, DECREASING, STABLE), percentage changes, and anomaly detection.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- lookback_days: 30

**Related Tools**: google_ads_performance_insights, google_ads_compare_periods, google_ads_performance_forecaster

---

---

### U

#### google_ads_update_ad_group
**Category**: 📁 Ad Group Management

**What it does**: Update settings for an existing ad group.

**When to use**:
- Changing ad group names
- Adjusting ad group bids
- Updating ad group configuration

**Required**:
- `customer_id` (Customer ID)
- `ad_group_id` (Ad group to update)

**Optional**:
- `ad_group_name` (New name)
- `cpc_bid` (New max CPC bid)
- `status` (ENABLED or PAUSED)

**Returns**: Confirmation of updated settings.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"
- ad_group_name: "Running Shoes - Premium"
- cpc_bid: 3.50

**Related Tools**: google_ads_create_ad_group, google_ads_set_ad_group_bid, google_ads_ad_group_performance

---

#### google_ads_update_ad_group_status
**Category**: 📁 Ad Group Management

**What it does**: Change the status of an ad group (enable or pause).

**When to use**:
- Pausing underperforming ad groups
- Enabling seasonal ad groups
- Ad group lifecycle management

**Required**:
- `customer_id` (Customer ID)
- `ad_group_id` (Ad group to update)
- `status` (ENABLED or PAUSED)

**Optional**: None

**Returns**: Confirmation of status change.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"
- status: "PAUSED"

**Related Tools**: google_ads_update_ad_group, google_ads_batch_status_change, google_ads_update_campaign_status

---

#### google_ads_update_ad_status
**Category**: 📝 Ad Management

**What it does**: Change the status of an ad (enable, pause, or remove).

**When to use**:
- Pausing underperforming ads
- Enabling new ads
- Managing ad lifecycle

**Required**:
- `customer_id` (Customer ID)
- `ad_id` (Ad resource ID to update)
- `status` (ENABLED, PAUSED, or REMOVED)

**Optional**: None

**Returns**: Confirmation of status change.

**Example Values**:
- customer_id: "1234567890"
- ad_id: "customers/1234567890/ads/123456"
- status: "PAUSED"

**Related Tools**: google_ads_batch_status_change, google_ads_ad_performance, google_ads_delete_ad

---

#### google_ads_update_app_campaign
**Category**: 📱 App Campaigns

**What it does**: Update settings for an existing app campaign.

**When to use**:
- Adjusting app campaign budgets
- Changing targeting or bidding
- Optimizing app campaign performance

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (App campaign ID to update)

**Optional**:
- `budget_amount` (New daily budget)
- `target_cpa` (New target CPA)
- `status` (ENABLED or PAUSED)

**Returns**: Confirmation of updated settings.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- budget_amount: 150.00
- target_cpa: 4.50

**Related Tools**: google_ads_create_app_campaign, google_ads_get_app_campaign_performance, google_ads_update_campaign_budget

---

#### google_ads_update_campaign_budget
**Category**: 🎯 Campaign Management

**What it does**: Update the daily budget for a campaign.

**When to use**:
- Adjusting spend levels
- Seasonal budget changes
- Performance-based budget optimization

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Campaign ID to update)
- `budget_amount` (New daily budget in account currency)

**Optional**: None

**Returns**: Confirmation of updated budget with new amount.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- budget_amount: 75.00

**Related Tools**: google_ads_batch_update_budgets, google_ads_budget_recommendations, google_ads_budget_pacing

---

#### google_ads_update_campaign_status
**Category**: 🎯 Campaign Management

**What it does**: Change the status of a campaign (enable, pause, or remove).

**When to use**:
- Pausing underperforming campaigns
- Enabling seasonal campaigns
- Managing campaign lifecycle

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Campaign ID to update)
- `status` (New status: ENABLED, PAUSED, or REMOVED)

**Optional**: None

**Returns**: Confirmation of status change.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- status: "PAUSED"

**Related Tools**: google_ads_batch_pause_campaigns, google_ads_batch_enable_campaigns, google_ads_batch_status_change

---

#### google_ads_update_conversion_action
**Category**: 📊 Conversion Tracking

**What it does**: Update settings for an existing conversion action.

**When to use**:
- Changing conversion values
- Adjusting counting method
- Updating conversion window

**Required**:
- `customer_id` (Customer ID)
- `conversion_action_id` (Conversion action resource ID)

**Optional**:
- `status` (ENABLED or REMOVED)
- `value_settings` (Conversion value configuration)
- `counting_type` (ONE or EVERY)

**Returns**: Confirmation of updated conversion action settings.

**Example Values**:
- customer_id: "1234567890"
- conversion_action_id: "customers/1234567890/conversionActions/123456"
- status: "ENABLED"
- counting_type: "ONE"

**Related Tools**: google_ads_create_conversion_action, google_ads_list_conversion_actions, google_ads_get_conversion_tag

---

#### google_ads_update_keyword_bid
**Category**: 🔑 Keyword Management

**What it does**: Update the max CPC bid for a specific keyword.

**When to use**:
- Optimizing keyword bids
- Adjusting bids based on performance
- Testing bid changes

**Required**:
- `customer_id` (Customer ID)
- `ad_group_id` (Ad group containing keyword)
- `criterion_id` (Keyword criterion ID)
- `cpc_bid` (New max CPC bid)

**Optional**: None

**Returns**: Confirmation of updated bid.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"
- criterion_id: "87654321"
- cpc_bid: 2.75

**Related Tools**: google_ads_batch_update_bids, google_ads_keyword_performance, google_ads_bid_simulation

---

#### google_ads_update_local_campaign
**Category**: 📍 Local Campaigns

**What it does**: Update settings for an existing local campaign.

**When to use**:
- Adjusting local campaign budgets
- Changing location targeting
- Optimizing for store visits

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Local campaign ID to update)

**Optional**:
- `budget_amount` (New daily budget)
- `target_cpa` (New target CPA)
- `optimization_goal` (STORE_VISITS or STORE_SALES)

**Returns**: Confirmation of updated local campaign settings.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- budget_amount: 100.00
- optimization_goal: "STORE_VISITS"

**Related Tools**: google_ads_create_local_campaign, google_ads_get_local_campaign_performance, google_ads_update_campaign_budget

---

#### google_ads_update_pmax_campaign
**Category**: ⭐ Performance Max

**What it does**: Update settings for an existing Performance Max campaign.

**When to use**:
- Adjusting Performance Max budgets
- Changing bidding targets
- Optimizing cross-channel performance

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Performance Max campaign ID to update)

**Optional**:
- `budget_amount` (New daily budget)
- `target_roas` (New target ROAS)
- `target_cpa` (New target CPA)

**Returns**: Confirmation of updated Performance Max settings.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- budget_amount: 250.00
- target_roas: 5.0

**Related Tools**: google_ads_create_performance_max_campaign, google_ads_get_pmax_performance, google_ads_create_pmax_asset_group

---

#### google_ads_update_product_bid
**Category**: 🛍️ Shopping Campaigns

**What it does**: Update the CPC bid for a Shopping campaign product group.

**When to use**:
- Optimizing product group bids
- Adjusting bids for specific products
- Performance-based bid optimization

**Required**:
- `customer_id` (Customer ID)
- `ad_group_id` (Shopping ad group ID)
- `criterion_id` (Product group criterion ID)
- `cpc_bid` (New max CPC bid)

**Optional**: None

**Returns**: Confirmation of updated product bid.

**Example Values**:
- customer_id: "1234567890"
- ad_group_id: "12345678"
- criterion_id: "87654321"
- cpc_bid: 1.75

**Related Tools**: google_ads_create_product_group, google_ads_get_shopping_performance, google_ads_batch_update_bids

---

#### google_ads_update_shopping_campaign
**Category**: 🛍️ Shopping Campaigns

**What it does**: Update settings for an existing Shopping campaign.

**When to use**:
- Adjusting Shopping campaign budgets
- Changing bidding strategies
- Optimizing product group performance

**Required**:
- `customer_id` (Customer ID)
- `campaign_id` (Shopping campaign ID to update)

**Optional**:
- `budget_amount` (New daily budget)
- `priority` (Campaign priority: LOW, MEDIUM, HIGH)
- `bidding_strategy_type` (New bidding strategy)

**Returns**: Confirmation of updated Shopping campaign settings.

**Example Values**:
- customer_id: "1234567890"
- campaign_id: "12345678"
- budget_amount: 200.00
- priority: "HIGH"

**Related Tools**: google_ads_create_shopping_campaign, google_ads_get_shopping_performance, google_ads_create_product_group

---

#### google_ads_upload_customer_match_data
**Category**: 👥 Audience Management

**What it does**: Upload customer data (emails, phone numbers, addresses) to a customer match audience.

**When to use**:
- Adding customers to remarketing lists
- Uploading CRM data for targeting
- Creating lookalike audiences

**Required**:
- `customer_id` (Customer ID)
- `user_list_id` (Customer match list ID)
- `customer_data` (List of customer records with emails/phones/addresses)

**Optional**:
- `app_id` (Mobile app ID for mobile identifier upload)

**Returns**: Upload confirmation with match rate and processing status.

**Example Values**:
- customer_id: "1234567890"
- user_list_id: "customers/1234567890/userLists/123456"
- customer_data: `[{"email": "customer@example.com", "phone": "+1234567890"}]`

**Related Tools**: google_ads_create_customer_match_audience, google_ads_add_audience_to_campaign, google_ads_get_audience_performance

---

#### google_ads_upload_offline_conversions
**Category**: 📊 Conversion Tracking

**What it does**: Upload offline conversion data to attribute conversions that happen outside your website.

**When to use**:
- Tracking phone call conversions
- Importing in-store purchases
- CRM conversion attribution

**Required**:
- `customer_id` (Customer ID)
- `conversion_action_id` (Conversion action resource ID)
- `conversions` (List of offline conversions with GCLID, conversion_date_time, and value)

**Optional**:
- `partial_failure` (Allow partial success, default: true)

**Returns**: Upload result with successfully imported conversions.

**Example Values**:
- customer_id: "1234567890"
- conversion_action_id: "customers/1234567890/conversionActions/123456"
- conversions: `[{"gclid": "abc123", "conversion_date_time": "2025-12-15 10:30:00", "conversion_value": 99.99}]`

**Related Tools**: google_ads_create_conversion_action, google_ads_list_conversion_actions, google_ads_verify_conversion_tag

---

---

### V

#### google_ads_verify_conversion_tag
**Category**: 📊 Conversion Tracking

**What it does**: Verify that conversion tracking tag is properly installed and firing.

**When to use**:
- Troubleshooting conversion tracking
- Validating tag installation
- Testing conversion tracking setup

**Required**:
- `customer_id` (Customer ID)
- `conversion_action_id` (Conversion action resource ID)

**Optional**:
- `url` (URL to verify tag on)

**Returns**: Tag verification status with installation details.

**Example Values**:
- customer_id: "1234567890"
- conversion_action_id: "customers/1234567890/conversionActions/123456"
- url: "https://example.com/thank-you"

**Related Tools**: google_ads_get_conversion_tag, google_ads_create_conversion_action, google_ads_get_conversion_performance

---

---

### W

#### google_ads_wasted_spend_analysis
**Category**: 💡 AI Insights

**What it does**: Identify sources of wasted ad spend such as high-cost, zero-conversion keywords.

**When to use**:
- Cost optimization initiatives
- Keyword pruning
- Finding inefficient spending

**Required**:
- `customer_id` (Customer ID)

**Optional**:
- `date_range` (default: "LAST_30_DAYS")
- `min_cost` (Minimum cost threshold to consider, default: 10.0)

**Returns**: Wasted spend analysis with top wasters and monthly savings potential.

**Example Values**:
- customer_id: "1234567890"
- date_range: "LAST_30_DAYS"
- min_cost: 20.0

**Related Tools**: google_ads_performance_insights, google_ads_opportunity_finder, google_ads_keyword_performance

---

---

## Category Index

### 🎯 Campaign Management Tools (15 tools)
- [google_ads_create_campaign](#google_ads_create_campaign)
- [google_ads_create_campaign_experiment](#google_ads_create_campaign_experiment)
- [google_ads_create_display_campaign](#google_ads_create_display_campaign)
- [google_ads_create_search_campaign](#google_ads_create_search_campaign)
- [google_ads_create_video_campaign](#google_ads_create_video_campaign)
- [google_ads_delete_campaign](#google_ads_delete_campaign)
- [google_ads_list_campaigns](#google_ads_list_campaigns)
- [google_ads_set_ad_schedule](#google_ads_set_ad_schedule)
- [google_ads_set_campaign_targeting](#google_ads_set_campaign_targeting)
- [google_ads_set_language_targeting](#google_ads_set_language_targeting)
- [google_ads_set_location_targeting](#google_ads_set_location_targeting)
- [google_ads_update_campaign_budget](#google_ads_update_campaign_budget)
- [google_ads_update_campaign_status](#google_ads_update_campaign_status)

### 📁 Ad Group Management Tools (10 tools)
- [google_ads_ad_group_performance](#google_ads_ad_group_performance)
- [google_ads_create_ad_group](#google_ads_create_ad_group)
- [google_ads_delete_ad_group](#google_ads_delete_ad_group)
- [google_ads_list_ad_groups](#google_ads_list_ad_groups)
- [google_ads_set_ad_group_bid](#google_ads_set_ad_group_bid)
- [google_ads_update_ad_group](#google_ads_update_ad_group)
- [google_ads_update_ad_group_status](#google_ads_update_ad_group_status)

### 🔑 Keyword Management Tools (10 tools)
- [google_ads_add_keyword](#google_ads_add_keyword)
- [google_ads_add_negative_keyword](#google_ads_add_negative_keyword)
- [google_ads_create_negative_keyword_list](#google_ads_create_negative_keyword_list)
- [google_ads_get_keyword_ideas](#google_ads_get_keyword_ideas)
- [google_ads_keyword_performance](#google_ads_keyword_performance)
- [google_ads_remove_keyword](#google_ads_remove_keyword)
- [google_ads_search_terms](#google_ads_search_terms)
- [google_ads_update_keyword_bid](#google_ads_update_keyword_bid)

### 📝 Ad Management Tools (8 tools)
- [google_ads_ad_performance](#google_ads_ad_performance)
- [google_ads_create_display_ad](#google_ads_create_display_ad)
- [google_ads_create_responsive_search_ad](#google_ads_create_responsive_search_ad)
- [google_ads_delete_ad](#google_ads_delete_ad)
- [google_ads_list_ads](#google_ads_list_ads)
- [google_ads_update_ad_status](#google_ads_update_ad_status)

### 💰 Bidding & Optimization Tools (8 tools)
- [google_ads_bid_simulation](#google_ads_bid_simulation)
- [google_ads_set_demographic_bid_adjustment](#google_ads_set_demographic_bid_adjustment)
- [google_ads_set_device_bid_adjustment](#google_ads_set_device_bid_adjustment)
- [google_ads_set_location_bid_adjustment](#google_ads_set_location_bid_adjustment)
- [google_ads_set_portfolio_bid_strategy](#google_ads_set_portfolio_bid_strategy)

### 🤖 Automation & Optimization Tools (10 tools)
- [google_ads_apply_recommendation](#google_ads_apply_recommendation)
- [google_ads_apply_recommendations_by_type](#google_ads_apply_recommendations_by_type)
- [google_ads_auto_apply_safe_recommendations](#google_ads_auto_apply_safe_recommendations)
- [google_ads_bulk_apply_recommendations](#google_ads_bulk_apply_recommendations)
- [google_ads_bulk_dismiss_recommendations](#google_ads_bulk_dismiss_recommendations)
- [google_ads_dismiss_recommendation](#google_ads_dismiss_recommendation)
- [google_ads_get_optimization_score](#google_ads_get_optimization_score)
- [google_ads_get_recommendation_history](#google_ads_get_recommendation_history)
- [google_ads_get_recommendation_insights](#google_ads_get_recommendation_insights)
- [google_ads_get_recommendations](#google_ads_get_recommendations)

### 👥 Audience Management Tools (12 tools)
- [google_ads_add_audience_to_campaign](#google_ads_add_audience_to_campaign)
- [google_ads_create_customer_match_audience](#google_ads_create_customer_match_audience)
- [google_ads_create_remarketing_list](#google_ads_create_remarketing_list)
- [google_ads_get_audience_performance](#google_ads_get_audience_performance)
- [google_ads_upload_customer_match_data](#google_ads_upload_customer_match_data)

### 📊 Conversion Tracking Tools (10 tools)
- [google_ads_create_conversion_action](#google_ads_create_conversion_action)
- [google_ads_get_conversion_performance](#google_ads_get_conversion_performance)
- [google_ads_get_conversion_tag](#google_ads_get_conversion_tag)
- [google_ads_list_conversion_actions](#google_ads_list_conversion_actions)
- [google_ads_set_conversion_value_rules](#google_ads_set_conversion_value_rules)
- [google_ads_update_conversion_action](#google_ads_update_conversion_action)
- [google_ads_upload_offline_conversions](#google_ads_upload_offline_conversions)
- [google_ads_verify_conversion_tag](#google_ads_verify_conversion_tag)

### 📈 Reporting & Analytics Tools (7 tools)
- [google_ads_account_performance](#google_ads_account_performance)
- [google_ads_campaign_comparison](#google_ads_campaign_comparison)
- [google_ads_campaign_performance](#google_ads_campaign_performance)
- [google_ads_compare_periods](#google_ads_compare_periods)
- [google_ads_device_performance](#google_ads_device_performance)
- [google_ads_geographic_performance](#google_ads_geographic_performance)
- [google_ads_search_impression_share](#google_ads_search_impression_share)
- [google_ads_time_performance](#google_ads_time_performance)

### 💡 AI Insights Tools (8 tools)
- [google_ads_auction_insights](#google_ads_auction_insights)
- [google_ads_budget_pacing](#google_ads_budget_pacing)
- [google_ads_budget_recommendations](#google_ads_budget_recommendations)
- [google_ads_opportunity_finder](#google_ads_opportunity_finder)
- [google_ads_performance_forecaster](#google_ads_performance_forecaster)
- [google_ads_performance_insights](#google_ads_performance_insights)
- [google_ads_trend_analysis](#google_ads_trend_analysis)
- [google_ads_wasted_spend_analysis](#google_ads_wasted_spend_analysis)

### ⚡ Batch Operations Tools (11 tools)
- [google_ads_batch_add_keywords](#google_ads_batch_add_keywords)
- [google_ads_batch_create_ad_groups](#google_ads_batch_create_ad_groups)
- [google_ads_batch_create_ads](#google_ads_batch_create_ads)
- [google_ads_batch_create_campaigns](#google_ads_batch_create_campaigns)
- [google_ads_batch_enable_campaigns](#google_ads_batch_enable_campaigns)
- [google_ads_batch_pause_campaigns](#google_ads_batch_pause_campaigns)
- [google_ads_batch_status_change](#google_ads_batch_status_change)
- [google_ads_batch_update_bids](#google_ads_batch_update_bids)
- [google_ads_batch_update_budgets](#google_ads_batch_update_budgets)
- [google_ads_export_to_csv](#google_ads_export_to_csv)
- [google_ads_import_from_csv](#google_ads_import_from_csv)

### 🔗 Ad Extensions Tools (8 tools)
- [google_ads_create_call_extension](#google_ads_create_call_extension)
- [google_ads_create_callout_extension](#google_ads_create_callout_extension)
- [google_ads_create_price_extension](#google_ads_create_price_extension)
- [google_ads_create_promotion_extension](#google_ads_create_promotion_extension)
- [google_ads_create_sitelink_extension](#google_ads_create_sitelink_extension)
- [google_ads_create_structured_snippet](#google_ads_create_structured_snippet)
- [google_ads_list_extensions](#google_ads_list_extensions)

### 🛍️ Shopping Campaigns Tools (4 tools)
- [google_ads_create_product_group](#google_ads_create_product_group)
- [google_ads_create_shopping_campaign](#google_ads_create_shopping_campaign)
- [google_ads_get_shopping_performance](#google_ads_get_shopping_performance)
- [google_ads_update_product_bid](#google_ads_update_product_bid)
- [google_ads_update_shopping_campaign](#google_ads_update_shopping_campaign)

### ⭐ Performance Max Tools (5 tools)
- [google_ads_add_pmax_asset](#google_ads_add_pmax_asset)
- [google_ads_create_performance_max_campaign](#google_ads_create_performance_max_campaign)
- [google_ads_create_pmax_asset_group](#google_ads_create_pmax_asset_group)
- [google_ads_get_pmax_performance](#google_ads_get_pmax_performance)
- [google_ads_update_pmax_campaign](#google_ads_update_pmax_campaign)

### 📍 Local Campaigns Tools (3 tools)
- [google_ads_create_local_campaign](#google_ads_create_local_campaign)
- [google_ads_get_local_campaign_performance](#google_ads_get_local_campaign_performance)
- [google_ads_update_local_campaign](#google_ads_update_local_campaign)

### 📱 App Campaigns Tools (3 tools)
- [google_ads_create_app_campaign](#google_ads_create_app_campaign)
- [google_ads_get_app_campaign_performance](#google_ads_get_app_campaign_performance)
- [google_ads_update_app_campaign](#google_ads_update_app_campaign)

---

**[Back to Top](#tools-reference)** | **[Home](./Home.md)** | **[Prompts](./Prompts.md)**

*Last Updated: December 17, 2025*
