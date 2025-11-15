# Customization Guide - PolicyGen Compliance Monitoring System

Learn how to extend and customize your compliance monitoring workflow to meet specific organizational needs.

## Table of Contents

1. [Modifying Schedule Frequency](#modifying-schedule-frequency)
2. [Adding New RSS Feeds](#adding-new-rss-feeds)
3. [Customizing Filter Keywords](#customizing-filter-keywords)
4. [Customizing Email Templates](#customizing-email-templates)
5. [Adding Slack Notifications](#adding-slack-notifications)
6. [Integrating ScrapeGraphAI](#integrating-scrapegraphai)
7. [Adding Webhook Integration](#adding-webhook-integration)
8. [Database Storage](#database-storage)
9. [Multi-Channel Delivery](#multi-channel-delivery)
10. [Advanced Filtering](#advanced-filtering)

---

## Modifying Schedule Frequency

### Change Execution Time

**Current**: Every Monday at 9:00 AM (Africa/Johannesburg)

**To change time**:

1. Click **Weekly Compliance Check** node
2. Update **Cron Expression** field
3. Save workflow

**Common Schedule Examples**:

```bash
# Every day at 9:00 AM
0 9 * * *

# Every Monday and Thursday at 9:00 AM
0 9 * * 1,4

# Every weekday (Mon-Fri) at 8:30 AM
30 8 * * 1-5

# First day of every month at 10:00 AM
0 10 1 * *

# Every 6 hours (4 times daily)
0 */6 * * *

# Every Monday at 9 AM and Friday at 5 PM
0 9 * * 1
0 17 * * 5
(Requires two separate schedule nodes)
```

**Cron Format**: `minute hour day month weekday`

- Minute: 0-59
- Hour: 0-23 (24-hour format)
- Day: 1-31
- Month: 1-12
- Weekday: 0-7 (0 and 7 are Sunday)

**Test Your Cron**: https://crontab.guru/

### Change Timezone

**Current**: Africa/Johannesburg (SAST)

**To change**:

1. Edit **Weekly Compliance Check** node
2. Update **Timezone** dropdown
3. Select your timezone (e.g., America/New_York, Europe/London)
4. Save workflow

**Note**: For self-hosted n8n, also set `GENERIC_TIMEZONE` environment variable.

---

## Adding New RSS Feeds

Expand monitoring to additional privacy/compliance news sources.

### Popular Compliance RSS Feeds

**Privacy & Data Protection**:
- **Privacy Laws & Business**: https://www.privacylaws.com/rss-feed/
- **Hunton Privacy Blog**: https://www.huntonprivacyblog.com/feed/
- **Future of Privacy Forum**: https://fpf.org/feed/
- **Data Protection Report**: https://www.dataprotectionreport.com/feed/

**AI & Technology Regulation**:
- **AI Law Hub**: https://law.mit.edu/feed (check for AI-specific RSS)
- **Stanford HAI**: https://hai.stanford.edu/feed

**Regional Compliance**:
- **POPIA South Africa**: Check INFOREGULATOR.org.za for RSS
- **EU GDPR News**: https://gdpr.eu/feed/ (if available)

### Step-by-Step: Add New RSS Feed

1. **Add RSS Feed Read Node**
   - Click anywhere on canvas to deselect nodes
   - Click **+** button (or press Tab)
   - Search for "RSS Feed Read"
   - Click to add node
   - Position it next to existing RSS nodes

2. **Configure RSS Node**
   - Click the new node
   - Enter **URL**: (your RSS feed URL)
   - Set **Options** → **Limit**: 20 (or desired amount)
   - Optionally rename node to describe source

3. **Connect to Merge Node**
   - Hover over new RSS node's right output dot
   - Click and drag connection to **Combine RSS Feeds** node
   - The merge node will now accept 3 inputs

4. **Update Merge Node**
   - Click **Combine RSS Feeds** node
   - If needed, adjust merge mode (usually "Append" is correct)
   - Verify all inputs are connected

5. **Test**
   - Execute workflow manually
   - Verify new feed returns articles
   - Check merged output includes new feed items

6. **Save Workflow**

### Example: Adding Privacy Laws & Business Feed

```json
{
  "parameters": {
    "url": "https://www.privacylaws.com/rss-feed/",
    "options": {
      "limit": 20
    }
  },
  "name": "Privacy Laws & Business Feed",
  "type": "n8n-nodes-base.rssFeedRead"
}
```

---

## Customizing Filter Keywords

Adjust which compliance topics trigger alerts.

### Current Keywords

**Titles and Descriptions Searched For**:
- GDPR
- CCPA
- POPIA
- AI Act
- CPRA
- "privacy regulation"
- "data protection"

### Adding Keywords

1. **Open Filter Node**
   - Click **Filter Privacy Regulations** node
   - View current conditions

2. **Add New Condition**
   - Click **Add Condition** button
   - Set:
     - **Field**: `{{ $json.title }}` or `{{ $json.description }}`
     - **Operator**: "contains"
     - **Value**: Your keyword (e.g., "HIPAA")
   - Ensure **Combinator** is "OR" (match any keyword)

3. **Save and Test**

### Example: Add HIPAA Monitoring

Add these conditions:

```
Condition 8:
  Left Value: {{ $json.title }}
  Operator: contains
  Right Value: HIPAA

Condition 9:
  Left Value: {{ $json.description }}
  Operator: contains
  Right Value: health information
```

### Remove Keywords

1. Click filter node
2. Find condition to remove
3. Click **X** button next to condition
4. Save workflow

### Advanced: Regex Filtering

For more sophisticated matching:

1. Change operator to "regex"
2. Use regex pattern, e.g.:
   - `GDPR|General Data Protection Regulation` (match either)
   - `AI.{0,5}Act` (match "AI Act" with up to 5 chars between)
   - `\bGDPR\b` (match whole word only)

---

## Customizing Email Templates

Modify alert email appearance and content.

### Email Template Location

The email HTML is in **Send Compliance Alert** node → **Message** field.

### Simple Changes

**Change Email Subject**:
1. Click **Send Compliance Alert** node
2. Find **Subject** field
3. Modify template:
   ```
   {{ "🚨 Weekly Compliance Report: " + $now.format('MMM D, YYYY') }}
   ```

**Change From Name**:
1. Update **From Email** field
2. Use format: `"PolicyGen Alerts" <compliance@yourdomain.com>`

**Add CC/BCC Recipients**:
1. Add **CC** or **BCC** field (click "Add Field")
2. Enter email addresses (comma-separated)

### Advanced: Modify HTML Template

The email uses embedded CSS and HTML. Key sections:

**Header Styling** (line ~20):
```css
.header {
  background-color: #1e3a8a;  /* Change color */
  color: white;
  padding: 20px;
}
```

**Article Card Styling** (line ~30):
```css
.article {
  border-left: 4px solid #3b82f6;  /* Accent color */
  padding: 15px;
  margin: 15px 0;
  background-color: #f8fafc;
}
```

**Add Company Logo**:
```html
<div class="header">
  <img src="https://your-domain.com/logo.png" alt="Logo" style="height: 50px;">
  <h1>🚨 Compliance Regulatory Alert</h1>
  ...
</div>
```

### Example: Simplified Email Template

For a minimal design, replace the message field with:

```html
<!DOCTYPE html>
<html>
<body style="font-family: Arial, sans-serif;">
  <h2>Compliance Updates - {{ $now.format('MMM D, YYYY') }}</h2>
  <p>{{ $json.data.length }} new regulatory updates detected.</p>

  <ul>
    {{ $json.data.map((article) => {
      return `<li>
        <strong>${article.title}</strong><br>
        ${article.source} - ${article.pubDate}<br>
        <a href="${article.link}">Read more</a>
      </li>`;
    }).join('') }}
  </ul>

  <p><em>Automated by PolicyGen Compliance Monitor</em></p>
</body>
</html>
```

---

## Adding Slack Notifications

Send alerts to Slack channel in addition to (or instead of) email.

### Prerequisites

- Slack workspace admin access
- Ability to create Slack apps

### Step 1: Create Slack Webhook

1. **Go to Slack API**: https://api.slack.com/apps
2. **Create New App** → "From scratch"
3. **Name**: "Compliance Monitor"
4. **Select Workspace**: Your workspace
5. **Add Incoming Webhook**:
   - Navigate to "Incoming Webhooks"
   - Toggle "Activate Incoming Webhooks" ON
   - Click "Add New Webhook to Workspace"
   - Select channel (e.g., #compliance-alerts)
   - Click "Allow"
6. **Copy Webhook URL**: Save for next step

### Step 2: Add Slack Node to Workflow

1. **Add Slack Node**
   - In n8n, click **+** after "Any Updates Found?" node
   - Search "Slack"
   - Add "Slack" node (or "HTTP Request" for webhook)

2. **Configure Slack Node**
   - **Method**: POST
   - **URL**: (your webhook URL from Step 1)
   - **Body**:
     ```json
     {
       "text": "🚨 *Compliance Alert*",
       "blocks": [
         {
           "type": "section",
           "text": {
             "type": "mrkdwn",
             "text": "*{{ $json.data.length }} New Compliance Updates*\n{{ $now.format('MMMM D, YYYY') }}"
           }
         },
         {
           "type": "divider"
         }
       ]
     }
     ```

3. **Connect Node**
   - Connect from "Any Updates Found?" (True output)
   - Can connect in parallel with email node

4. **Test and Save**

### Advanced Slack Formatting

Use Slack Block Kit for rich messages: https://api.slack.com/block-kit

**Example with article list**:
```javascript
{
  "blocks": [
    {
      "type": "header",
      "text": {
        "type": "plain_text",
        "text": "🚨 Compliance Alert"
      }
    },
    {
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": `*${$json.data.length} updates detected*\n${$now.format('MMMM D, YYYY')}`
      }
    },
    ...($json.data.slice(0, 5).map(article => ({
      "type": "section",
      "text": {
        "type": "mrkdwn",
        "text": `*<${article.link}|${article.title}>*\n${article.source} • ${article.pubDate}\n${article.description}`
      }
    })))
  ]
}
```

---

## Integrating ScrapeGraphAI

Add AI-powered deep analysis of flagged compliance articles.

### What is ScrapeGraphAI?

ScrapeGraphAI can extract detailed information from web pages and provide AI-powered summaries. Useful for:
- Summarizing long compliance articles
- Extracting key regulatory changes
- Identifying action items
- Analyzing impact on your organization

### Prerequisites

- ScrapeGraphAI API key (sign up at scrapegraphai.com)
- Or self-hosted ScrapeGraphAI instance

### Step 1: Add HTTP Request Node

1. **Add Node** after "Extract Article Details"
2. Select **HTTP Request** node
3. Name it: "Scrape Article Content"

### Step 2: Configure ScrapeGraphAI Request

```javascript
// Configuration
Method: POST
URL: https://api.scrapegraphai.com/v1/scrape
Authentication: Bearer Token
Token: {{ $env.SCRAPEGRAPH_API_KEY }}

// Body (JSON)
{
  "url": "={{ $json.link }}",
  "extraction_config": {
    "type": "smart",
    "extract": [
      "main_content",
      "key_points",
      "regulatory_changes",
      "affected_parties",
      "effective_date"
    ]
  }
}
```

### Step 3: Process Results

Add **Function** node after ScrapeGraphAI:

```javascript
// Combine original data with scraped analysis
const items = [];

for (const item of $input.all()) {
  const original = item.json.original_data;
  const scraped = item.json.scraped_data;

  items.push({
    json: {
      ...original,
      ai_summary: scraped.key_points?.join(', ') || 'No summary available',
      full_content: scraped.main_content,
      regulatory_changes: scraped.regulatory_changes,
      effective_date: scraped.effective_date
    }
  });
}

return items;
```

### Step 4: Update Email Template

Include AI summary in email:

```html
<div class="article">
  <h3>${article.title}</h3>
  <p><strong>AI Summary:</strong> ${article.ai_summary}</p>
  <p><strong>Regulatory Changes:</strong> ${article.regulatory_changes}</p>
  <p><strong>Effective Date:</strong> ${article.effective_date || 'TBD'}</p>
  <a href="${article.link}">Read full article</a>
</div>
```

### Environment Variables

Add to `.env` file:

```bash
SCRAPEGRAPH_API_KEY=your-api-key-here
```

**Note**: ScrapeGraphAI integration may incur costs. Check API pricing.

---

## Adding Webhook Integration

Send compliance alerts to external systems (e.g., PolicyGen admin dashboard).

### Use Cases

- Post updates to internal dashboard
- Trigger additional workflows
- Log to compliance management system
- Notify ticketing system (Jira, ServiceNow)

### Step 1: Add Webhook Node

1. **Add HTTP Request Node** after "Collect All Updates"
2. Name it: "Send to PolicyGen Dashboard"

### Step 2: Configure Webhook

```javascript
// Configuration
Method: POST
URL: https://your-dashboard.com/api/compliance-updates
Authentication: Header Auth
Header Name: Authorization
Header Value: Bearer {{ $env.POLICYGEN_API_KEY }}

// Body (JSON)
{
  "event": "compliance_updates",
  "timestamp": "={{ $now.toISO() }}",
  "source": "n8n_monitor",
  "update_count": "={{ $json.data.length }}",
  "updates": "={{ JSON.stringify($json.data) }}"
}
```

### Step 3: Handle Response

Add **IF** node to check webhook success:

```javascript
Condition: {{ $json.status_code }} equals 200
True: Continue to email
False: Send error notification
```

### Example: Jira Ticket Creation

Create Jira ticket for each high-priority update:

```javascript
// HTTP Request to Jira API
Method: POST
URL: https://your-domain.atlassian.net/rest/api/3/issue
Auth: Basic Auth (email + API token)

Body:
{
  "fields": {
    "project": { "key": "COMP" },
    "summary": "{{ $json.title }}",
    "description": {
      "type": "doc",
      "version": 1,
      "content": [
        {
          "type": "paragraph",
          "content": [
            {
              "type": "text",
              "text": "{{ $json.description }}\n\nSource: {{ $json.source }}\nDate: {{ $json.pubDate }}\nLink: {{ $json.link }}"
            }
          ]
        }
      ]
    },
    "issuetype": { "name": "Task" },
    "priority": { "name": "High" }
  }
}
```

---

## Database Storage

Store compliance alerts for historical tracking and reporting.

### Supported Databases

- PostgreSQL (recommended)
- MySQL/MariaDB
- MongoDB
- Google Sheets (simple option)
- Airtable

### Option 1: PostgreSQL Storage

**Step 1: Create Table**

```sql
CREATE TABLE compliance_alerts (
  id SERIAL PRIMARY KEY,
  title TEXT NOT NULL,
  link TEXT NOT NULL,
  pub_date DATE,
  description TEXT,
  source VARCHAR(50),
  keywords TEXT[],
  detected_at TIMESTAMP DEFAULT NOW(),
  status VARCHAR(20) DEFAULT 'new'
);
```

**Step 2: Add Postgres Node**

1. Add **Postgres** node after "Extract Article Details"
2. Configure credentials:
   - Host: your-db-host.com
   - Database: compliance_db
   - User: n8n_user
   - Password: (secure password)

3. Set operation: **Insert**
4. Map fields:
   ```
   title → {{ $json.title }}
   link → {{ $json.link }}
   pub_date → {{ $json.pubDate }}
   description → {{ $json.description }}
   source → {{ $json.source }}
   ```

**Step 3: Query Historical Data**

Create separate workflow to generate weekly reports:

```sql
SELECT source, COUNT(*) as update_count
FROM compliance_alerts
WHERE detected_at > NOW() - INTERVAL '7 days'
GROUP BY source;
```

### Option 2: Google Sheets (Simple)

**Step 1: Create Google Sheet**
- Create sheet named "Compliance Alerts"
- Headers: Title | Link | Date | Source | Description | Detected

**Step 2: Add Google Sheets Node**

1. Add **Google Sheets** node
2. Authenticate with Google account
3. Operation: **Append**
4. Spreadsheet: (select your sheet)
5. Map columns to data fields

**Step 3: Set Up**
- Easy to view and share
- No database setup required
- Limited to 5M cells per sheet

---

## Multi-Channel Delivery

Send alerts through multiple channels simultaneously.

### Architecture

```
Any Updates Found? (IF)
  ├── Send Email (existing)
  ├── Send Slack Message (parallel)
  ├── Post to Webhook (parallel)
  └── Store in Database (parallel)
```

### Implementation

1. **From IF node (True branch)**, create multiple connections:
   - Drag to Email node
   - Drag to Slack node
   - Drag to Webhook node
   - Drag to Database node

2. **All nodes execute in parallel** automatically

3. **Optional: Add NoOp node** after all to merge paths

### Priority-Based Routing

Route high-priority alerts differently:

1. **Add IF node** after filter: "Check Priority"
2. **Condition**: Keywords contain "breach" OR "violation" OR "fine"
3. **True**: Send SMS + Email + Slack (urgent)
4. **False**: Send Email only (normal)

---

## Advanced Filtering

Sophisticated filtering beyond keyword matching.

### Date-Based Filtering

Only alert on recent updates (last 7 days):

```javascript
// In Function node after RSS feeds
const sevenDaysAgo = new Date();
sevenDaysAgo.setDate(sevenDaysAgo.getDate() - 7);

const recentItems = $input.all().filter(item => {
  const pubDate = new Date(item.json.pubDate || item.json.isoDate);
  return pubDate >= sevenDaysAgo;
});

return recentItems;
```

### Sentiment Analysis

Filter for negative/concerning news:

1. **Add Sentiment Analysis Node** (requires API)
2. Analyze article description
3. Filter where sentiment < 0 (negative news)
4. Only alert on concerning developments

### Deduplication

Prevent duplicate alerts for same article:

```javascript
// Function node: Remove duplicates by link
const seen = new Set();
const unique = $input.all().filter(item => {
  const link = item.json.link;
  if (seen.has(link)) {
    return false;
  }
  seen.add(link);
  return true;
});

return unique;
```

### Jurisdict-Specific Filtering

Only alert on specific regions:

```javascript
// Filter for EU/South Africa relevant news
Condition 1: description contains "European Union"
Condition 2: description contains "South Africa"
Condition 3: description contains "Africa"
Condition 4: title contains "EU"
Combinator: OR
```

---

## Best Practices

### Performance Optimization

- **Limit RSS items**: Don't fetch more than 50 per feed
- **Use caching**: Store processed items to avoid reprocessing
- **Async operations**: Use parallel execution for independent tasks
- **Error handling**: Always implement try-catch in Function nodes

### Security

- **Store credentials securely**: Use n8n credential management
- **Use environment variables**: Never hardcode API keys
- **Limit permissions**: Use read-only credentials where possible
- **Regular updates**: Keep n8n and nodes updated

### Maintenance

- **Monitor execution logs**: Review weekly for errors
- **Test after changes**: Always test modifications manually
- **Document customizations**: Keep notes on why changes were made
- **Version control**: Export workflow JSON regularly as backup

### Scaling

Start simple, add features incrementally:

1. **Week 1**: Basic workflow (email alerts)
2. **Week 2**: Add Slack notifications
3. **Week 3**: Implement database storage
4. **Week 4**: Add ScrapeGraphAI analysis
5. **Week 5**: Dashboard webhook integration

---

## Example: Complete Custom Workflow

Here's a fully customized workflow incorporating multiple enhancements:

### Features

- ✅ 4 RSS feeds (added 2 custom)
- ✅ Advanced filtering (GDPR, CCPA, POPIA, AI Act, HIPAA)
- ✅ ScrapeGraphAI analysis
- ✅ Multi-channel: Email + Slack + Webhook
- ✅ PostgreSQL storage
- ✅ Priority routing
- ✅ Deduplication

### Node Flow

```
Schedule Trigger
  ↓
RSS Feeds (4 parallel)
  ↓
Merge Feeds
  ↓
Filter by Date (last 7 days)
  ↓
Deduplicate by Link
  ↓
Filter Keywords
  ↓
Extract Details
  ↓
ScrapeGraphAI Analysis (parallel per article)
  ↓
Aggregate Results
  ↓
Check Priority
  ├── High Priority: Email + Slack + SMS + Store
  └── Normal: Email + Store
```

This guide provides foundation for endless customization possibilities!

---

**Ready to customize?** Start with one enhancement at a time and test thoroughly before adding more.

*Last updated: November 15, 2025*
