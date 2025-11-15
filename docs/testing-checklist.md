# Testing Checklist - PolicyGen Compliance Monitoring System

Complete testing procedures to validate your compliance monitoring workflow before production use.

## Pre-Testing Requirements

Before starting tests, ensure:

- [ ] Workflow imported into n8n successfully
- [ ] SMTP credentials configured
- [ ] Workflow saved (no unsaved changes)
- [ ] You have access to the configured email account
- [ ] n8n instance is accessible

---

## Test 1: Manual Workflow Execution

**Objective**: Verify complete workflow executes without errors

### Steps

1. [ ] Open workflow in n8n editor
2. [ ] Click **Execute Workflow** button (top-right)
3. [ ] Wait for all nodes to complete (usually 30-60 seconds)
4. [ ] Verify all nodes show green checkmarks (no red errors)

### Expected Results

- [ ] **Weekly Compliance Check**: Green checkmark (triggered)
- [ ] **Lexology Privacy Law Feed**: Green checkmark, shows ~20 items
- [ ] **IAPP Privacy News Feed**: Green checkmark, shows ~20 items
- [ ] **Combine RSS Feeds**: Green checkmark, shows ~40 total items
- [ ] **Filter Privacy Regulations**: Green checkmark, shows filtered items (may be less than 40)
- [ ] **Extract Article Details**: Green checkmark, shows formatted data
- [ ] **Collect All Updates**: Green checkmark, shows aggregated array
- [ ] **Any Updates Found?**: Green checkmark, routed to email or no-op
- [ ] **Send Compliance Alert**: Green checkmark if updates found
- [ ] **No Updates**: Shows if no updates found

### Troubleshooting

**If any node fails**:
- Click the failed node (red X)
- Check error message in bottom panel
- Common issues:
  - RSS feeds unreachable → Check internet connection
  - Email failed → Verify SMTP credentials
  - Filter returns nothing → Normal if no updates this week

**Test Status**: ☐ Pass | ☐ Fail | ☐ Not Tested

---

## Test 2: Email Delivery Verification

**Objective**: Confirm compliance alert email is received and formatted correctly

### Steps

1. [ ] Execute workflow manually (see Test 1)
2. [ ] Wait 2-5 minutes for email delivery
3. [ ] Check email inbox at configured recipient address
4. [ ] If not in inbox, check spam/junk folder
5. [ ] Open the compliance alert email

### Expected Email Content

**Subject Line**:
- [ ] Format: "🚨 Compliance Alert: [Date] - [Number] Updates"
- [ ] Example: "🚨 Compliance Alert: Nov 15, 2025 - 7 Updates"

**Email Header**:
- [ ] Blue header with "🚨 Compliance Regulatory Alert"
- [ ] Subtitle: "Weekly Privacy & Data Protection Updates"
- [ ] Current date displayed

**Email Body**:
- [ ] Intro text with update count
- [ ] Section: "📋 Updates Detected:"
- [ ] Each update shows:
  - [ ] Numbered list (1, 2, 3...)
  - [ ] Article title (blue/linked)
  - [ ] Source badge (Lexology or IAPP)
  - [ ] Publication date (formatted: "November 15, 2025")
  - [ ] Summary text (max 300 characters)
  - [ ] "Read full article" link (working)

**Action Steps Section**:
- [ ] Yellow highlighted box
- [ ] Title: "⚡ Recommended Actions:"
- [ ] 6 numbered action items listed

**Footer**:
- [ ] Gray background
- [ ] Disclaimer text present
- [ ] "Powered by n8n" text
- [ ] Next scan date mentioned

### Email Quality Checks

- [ ] HTML formatting displays correctly (not plain text)
- [ ] All links are clickable
- [ ] Links open correct articles in new tab
- [ ] No broken images or missing content
- [ ] Professional appearance (no formatting errors)
- [ ] Text is readable (good font size and spacing)

### Troubleshooting

**No email received**:
- Check spam/junk folder
- Verify email address in workflow has no typos
- Check n8n execution log for email send errors
- Test SMTP credentials (try sending test email)

**Email poorly formatted**:
- Check if email client supports HTML emails
- Try viewing in web browser email client (Gmail, Outlook online)
- Check "View original" or "Show HTML" option

**Test Status**: ☐ Pass | ☐ Fail | ☐ Not Tested

---

## Test 3: RSS Feed Connectivity

**Objective**: Verify both RSS feeds are accessible and returning valid data

### Test 3A: Lexology Feed

1. [ ] Open workflow editor
2. [ ] Click **Lexology Privacy Law Feed** node
3. [ ] Click **Execute Node** (or run full workflow)
4. [ ] Check node output in bottom panel

**Expected Output**:
- [ ] Shows list of articles (aim for ~20 items)
- [ ] Each item has fields: `title`, `link`, `pubDate`, `description`
- [ ] Titles contain legal/privacy topics
- [ ] Links start with `https://www.lexology.com/`
- [ ] Dates are recent (within last few weeks)

**Manual verification**:
- [ ] Open in browser: https://www.lexology.com/rss/gtdt/privacy-data-protection
- [ ] Verify RSS feed loads (shows XML data)
- [ ] Confirm articles match what n8n fetched

### Test 3B: IAPP Feed

1. [ ] Click **IAPP Privacy News Feed** node
2. [ ] Click **Execute Node** (or run full workflow)
3. [ ] Check node output in bottom panel

**Expected Output**:
- [ ] Shows list of articles (aim for ~20 items)
- [ ] Each item has fields: `title`, `link`, `pubDate`, `description`
- [ ] Titles contain privacy/data protection topics
- [ ] Links start with `https://iapp.org/`
- [ ] Dates are recent (within last few days)

**Manual verification**:
- [ ] Open in browser: https://iapp.org/news/feed/
- [ ] Verify RSS feed loads (shows XML data)
- [ ] Confirm articles match what n8n fetched

### Troubleshooting

**Feed returns 0 items**:
- Check internet connectivity
- Try accessing feed URL in browser
- Feed might be temporarily down - retry in 30 minutes
- Check n8n has outbound internet access (firewall rules)

**Feed returns very old articles**:
- Check server date/time is correct
- RSS feed might have publishing delays
- This is acceptable as long as articles exist

**Test Status**: ☐ Pass | ☐ Fail | ☐ Not Tested

---

## Test 4: Filter Logic Validation

**Objective**: Verify filter correctly identifies compliance-related articles

### Test 4A: Verify Filter Catches Relevant Articles

1. [ ] Execute workflow
2. [ ] Click **Filter Privacy Regulations** node
3. [ ] Review output items in bottom panel
4. [ ] For each item, verify it contains at least one keyword:

**Title or Description contains**:
- [ ] "GDPR" (any case)
- [ ] "CCPA" (any case)
- [ ] "POPIA" (any case)
- [ ] "AI Act" (any case)
- [ ] "CPRA" (any case)
- [ ] "privacy regulation" (any case)
- [ ] "data protection" (any case)

### Test 4B: Verify Filter Removes Irrelevant Articles

1. [ ] Click **Combine RSS Feeds** node (before filter)
2. [ ] Note total item count (e.g., 40 items)
3. [ ] Click **Filter Privacy Regulations** node (after filter)
4. [ ] Note filtered item count (e.g., 12 items)
5. [ ] Verify filtered count ≤ combined count (filter removed some items)

### Test 4C: Test Case-Insensitivity

1. [ ] Review filter output
2. [ ] Check for keywords in different cases:
   - [ ] "GDPR" (uppercase)
   - [ ] "gdpr" (lowercase)
   - [ ] "Gdpr" (mixed case)
3. [ ] Verify all variations are caught

### Edge Case Testing

**Test empty filter result**:
1. [ ] Temporarily change filter to match impossible keyword (e.g., "ZZZZZZZ")
2. [ ] Execute workflow
3. [ ] Verify filter outputs 0 items
4. [ ] Verify "No Updates" node is executed
5. [ ] Verify no email is sent
6. [ ] Restore original filter keywords

### Troubleshooting

**Too many false positives**:
- Tighten filter criteria
- Add more specific keywords
- Remove generic terms like "data protection"

**Too few results**:
- Loosen filter criteria
- Add more keyword variations
- Check RSS feeds are returning articles

**Test Status**: ☐ Pass | ☐ Fail | ☐ Not Tested

---

## Test 5: Data Extraction & Formatting

**Objective**: Verify article details are correctly extracted and formatted

### Steps

1. [ ] Execute workflow
2. [ ] Click **Extract Article Details** node
3. [ ] Review output items

### Expected Data Format

For each article, verify these fields exist and are formatted correctly:

**title**:
- [ ] Present and not empty
- [ ] String value (not null or undefined)
- [ ] Readable text (no HTML tags)

**link**:
- [ ] Present and not empty
- [ ] Valid URL format (starts with http:// or https://)
- [ ] Clickable (test by copying to browser)

**pubDate**:
- [ ] Present and formatted as readable date
- [ ] Format: "November 15, 2025" (Month Day, Year)
- [ ] Not raw ISO date string
- [ ] If unavailable, shows "N/A"

**description**:
- [ ] Present and not empty
- [ ] Maximum 300 characters (trimmed with "..." if longer)
- [ ] No HTML tags (plain text only)
- [ ] Readable summary of article

**source**:
- [ ] Shows either "Lexology" or "IAPP"
- [ ] Correctly identifies source based on link URL
- [ ] Not "Unknown" (unless truly unknown)

### Sample Data Check

Pick one article from output and verify:

```
{
  "title": "New GDPR Guidelines Released by European Commission",
  "link": "https://www.lexology.com/library/detail.aspx?g=...",
  "pubDate": "November 14, 2025",
  "description": "The European Commission has published new guidelines on GDPR compliance for AI systems, providing clarity on data processing requirements for machine learning applications...",
  "source": "Lexology"
}
```

- [ ] All fields present
- [ ] Correct data types
- [ ] Proper formatting
- [ ] Description ≤ 300 chars

### Troubleshooting

**Description too long**:
- Check JavaScript code trims to 300 chars
- Verify "..." is appended when trimmed

**Date showing as ISO string**:
- Check date formatting code in Function node
- Verify using `.toLocaleDateString()` method

**Source always "Unknown"**:
- Check link URL detection logic
- Verify includes() checks for "lexology.com" and "iapp.org"

**Test Status**: ☐ Pass | ☐ Fail | ☐ Not Tested

---

## Test 6: Error Handling

**Objective**: Verify workflow handles errors gracefully and sends notifications

### Test 6A: Simulate RSS Feed Failure

1. [ ] Open workflow editor
2. [ ] Click **Lexology Privacy Law Feed** node
3. [ ] Change URL to invalid: `https://invalid-test-url-123.com/feed`
4. [ ] Save workflow
5. [ ] Execute workflow
6. [ ] Verify workflow fails at RSS node
7. [ ] Wait 2-5 minutes for error notification email

**Expected Results**:
- [ ] RSS node shows red X (error)
- [ ] Error email received at admin address
- [ ] Error email contains:
  - [ ] Red header: "⚠️ Workflow Error Alert"
  - [ ] Error details (node name, time, message)
  - [ ] Troubleshooting steps section
  - [ ] Action required notice

**Cleanup**:
- [ ] Restore original Lexology URL: `https://www.lexology.com/rss/gtdt/privacy-data-protection`
- [ ] Save workflow
- [ ] Test workflow executes successfully

### Test 6B: Simulate Email Credential Failure

1. [ ] Click **Send Compliance Alert** node
2. [ ] Note current SMTP credentials
3. [ ] Change to invalid credentials (wrong password)
4. [ ] Save workflow
5. [ ] Execute workflow
6. [ ] Verify email node fails with red X

**Expected Results**:
- [ ] Email node shows error
- [ ] Error message indicates authentication failed
- [ ] Other nodes executed successfully up to email node

**Cleanup**:
- [ ] Restore correct SMTP credentials
- [ ] Save workflow
- [ ] Verify email sends successfully

### Test 6C: Test Network Timeout

**Note**: This test is optional and may be difficult to simulate.

1. [ ] If using self-hosted n8n, temporarily block outbound internet
2. [ ] Execute workflow
3. [ ] Verify RSS nodes fail with timeout error
4. [ ] Restore internet connection

### Troubleshooting

**No error email received**:
- Check if error workflow is configured
- Verify error notification email node has valid credentials
- Check that admin email address is correct

**Workflow continues despite errors**:
- This might be expected for some configurations
- Check workflow settings for error handling behavior

**Test Status**: ☐ Pass | ☐ Fail | ☐ Not Tested

---

## Test 7: Schedule Activation

**Objective**: Verify workflow executes automatically on schedule

### Method 1: Short Test Schedule

1. [ ] Note current time (e.g., 14:30)
2. [ ] Click **Weekly Compliance Check** node
3. [ ] Change cron to run in 5 minutes: `35 14 * * *`
4. [ ] Save workflow
5. [ ] Toggle **Active** switch ON
6. [ ] Verify "Active" status shows
7. [ ] Wait 5+ minutes
8. [ ] Check **Executions** tab for automatic run

**Expected Results**:
- [ ] Execution appears in list with type "Schedule"
- [ ] Execution completed successfully (green checkmark)
- [ ] Timestamp matches scheduled time
- [ ] Email received (if updates found)

**Cleanup**:
- [ ] Restore original cron: `0 9 * * 1` (Mondays at 9 AM)
- [ ] Save workflow

### Method 2: Wait for Actual Schedule

1. [ ] Verify cron expression: `0 9 * * 1`
2. [ ] Verify timezone: `Africa/Johannesburg`
3. [ ] Toggle **Active** switch ON
4. [ ] Note "Next execution" time shown
5. [ ] Wait until Monday 9:00 AM
6. [ ] Check email inbox for compliance alert
7. [ ] Check **Executions** tab for automatic run

**Expected Results**:
- [ ] Email received Monday morning around 9:00 AM
- [ ] Execution appears in history at correct time
- [ ] Workflow continues running on schedule weekly

### Verify Schedule Settings

- [ ] Workflow Active toggle is ON (green/blue)
- [ ] Cron expression is correct: `0 9 * * 1`
- [ ] Timezone is correct: `Africa/Johannesburg`
- [ ] Next execution time is shown correctly

### Troubleshooting

**Schedule doesn't trigger**:
- Verify workflow is Active (toggle ON)
- Check cron expression syntax at https://crontab.guru/
- For self-hosted: ensure n8n process is running continuously
- Check n8n logs for scheduler errors

**Wrong execution time**:
- Verify timezone setting matches your location
- Check server time is correct (for self-hosted)
- Adjust cron expression to desired time

**Test Status**: ☐ Pass | ☐ Fail | ☐ Not Tested

---

## Test 8: End-to-End Integration

**Objective**: Verify complete workflow from schedule to email delivery

### Full Integration Test

1. [ ] Ensure all previous tests passed
2. [ ] Set workflow to Active
3. [ ] Configure short test schedule (5 min from now)
4. [ ] Wait for automatic execution
5. [ ] Verify all nodes execute successfully
6. [ ] Check email received
7. [ ] Verify email content is accurate
8. [ ] Restore production schedule

### Checklist

- [ ] Workflow activates on schedule automatically
- [ ] RSS feeds fetched successfully
- [ ] Feeds merged correctly
- [ ] Filter applies keyword matching
- [ ] Data extraction formats properly
- [ ] Aggregation collects all items
- [ ] Conditional logic routes correctly
- [ ] Email sends with proper formatting
- [ ] Error handling works (if errors occur)
- [ ] Execution logged in history

### Production Readiness

Before deploying to production:

- [ ] All 8 tests completed
- [ ] All critical tests passed
- [ ] Email delivery reliable
- [ ] Schedule configured correctly (Mondays 9 AM)
- [ ] SMTP credentials valid and secure
- [ ] Recipient email correct
- [ ] Error notifications configured
- [ ] Workflow documentation reviewed
- [ ] Team trained on monitoring/maintenance

**Test Status**: ☐ Pass | ☐ Fail | ☐ Not Tested

---

## Test Summary

| Test | Status | Date | Tester | Notes |
|------|--------|------|--------|-------|
| 1. Manual Execution | ☐ | | | |
| 2. Email Delivery | ☐ | | | |
| 3. RSS Connectivity | ☐ | | | |
| 4. Filter Logic | ☐ | | | |
| 5. Data Extraction | ☐ | | | |
| 6. Error Handling | ☐ | | | |
| 7. Schedule Activation | ☐ | | | |
| 8. End-to-End | ☐ | | | |

**Overall Status**: ☐ All Tests Passed | ☐ Some Failed | ☐ Not Complete

---

## Post-Testing Actions

After all tests pass:

1. [ ] Document any issues found and resolutions
2. [ ] Update team on workflow activation
3. [ ] Schedule first review meeting (1 week after activation)
4. [ ] Set calendar reminder to check executions weekly
5. [ ] Plan customization enhancements (see Customization Guide)

---

## Support

If tests fail and troubleshooting doesn't help:

- Review [Setup Guide](setup-guide.md) for configuration details
- Check [n8n documentation](https://docs.n8n.io)
- Review n8n execution logs
- Contact your n8n administrator
- Visit n8n community forum: https://community.n8n.io

---

**Testing complete!** If all tests pass, your compliance monitoring system is ready for production use.

*Last updated: November 15, 2025*
