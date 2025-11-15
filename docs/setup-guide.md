# Setup Guide - PolicyGen Compliance Monitoring System

Complete step-by-step instructions for installing, configuring, and deploying the compliance monitoring workflow.

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [n8n Installation](#n8n-installation)
3. [Workflow Import](#workflow-import)
4. [Email Configuration](#email-configuration)
5. [Workflow Testing](#workflow-testing)
6. [Schedule Activation](#schedule-activation)
7. [Advanced Configuration](#advanced-configuration)
8. [Troubleshooting](#troubleshooting)

---

## Prerequisites

Before you begin, ensure you have:

- [ ] n8n instance (cloud or self-hosted) - see installation options below
- [ ] SMTP email account for sending alerts
- [ ] Admin access to configure n8n workflows
- [ ] Internet connectivity for RSS feed access
- [ ] Email client to test alert delivery

### Email Account Options

**Option 1: Gmail (Recommended for testing)**
- Free and easy to set up
- Requires app-specific password (not regular password)
- Daily sending limits apply

**Option 2: SendGrid (Recommended for production)**
- Professional email delivery service
- Free tier: 100 emails/day
- Better deliverability than Gmail

**Option 3: Custom SMTP**
- Your organization's email server
- Contact IT for SMTP settings
- May require firewall configuration

---

## n8n Installation

### Option A: n8n Cloud (Easiest)

1. **Sign up for n8n Cloud**
   - Visit: https://n8n.io/cloud
   - Click "Start Free Trial"
   - Create account with email
   - Choose region (select closest to Africa/Johannesburg for best performance)

2. **Access your instance**
   - You'll receive cloud instance URL: `https://yourname.app.n8n.cloud`
   - Login with your credentials
   - You're ready to import the workflow!

**Pros**: No installation, automatic updates, managed hosting
**Cons**: Monthly cost after trial, requires internet connection

### Option B: Self-Hosted (Docker)

1. **Install Docker**
   ```bash
   # Ubuntu/Debian
   sudo apt-get update
   sudo apt-get install docker.io docker-compose

   # macOS (with Homebrew)
   brew install docker docker-compose
   ```

2. **Create docker-compose.yml**
   ```yaml
   version: '3.8'

   services:
     n8n:
       image: n8nio/n8n
       restart: always
       ports:
         - "5678:5678"
       environment:
         - N8N_BASIC_AUTH_ACTIVE=true
         - N8N_BASIC_AUTH_USER=admin
         - N8N_BASIC_AUTH_PASSWORD=change-this-password
         - N8N_HOST=localhost
         - N8N_PORT=5678
         - N8N_PROTOCOL=http
         - NODE_ENV=production
         - WEBHOOK_URL=http://localhost:5678/
         - GENERIC_TIMEZONE=Africa/Johannesburg
       volumes:
         - n8n_data:/home/node/.n8n

   volumes:
     n8n_data:
   ```

3. **Start n8n**
   ```bash
   docker-compose up -d
   ```

4. **Access n8n**
   - Open browser: http://localhost:5678
   - Login with credentials from docker-compose.yml
   - Change default password immediately!

**Pros**: Full control, no monthly costs, data privacy
**Cons**: Requires server management, manual updates

### Option C: Self-Hosted (npm)

1. **Install Node.js** (v18 or higher)
   ```bash
   # Ubuntu/Debian
   curl -fsSL https://deb.nodesource.com/setup_18.x | sudo -E bash -
   sudo apt-get install -y nodejs

   # macOS (with Homebrew)
   brew install node@18
   ```

2. **Install n8n globally**
   ```bash
   npm install n8n -g
   ```

3. **Start n8n**
   ```bash
   n8n start
   ```

4. **Access n8n**
   - Open browser: http://localhost:5678
   - Create owner account on first launch

**Pros**: Simple installation, easy to update
**Cons**: Runs in terminal, stops when session ends (use PM2 for production)

---

## Workflow Import

### Step 1: Download Workflow File

1. Clone this repository or download `workflows/compliance-monitoring.json`
   ```bash
   git clone https://github.com/yourorg/policygen-compliance-monitoring.git
   cd policygen-compliance-monitoring
   ```

### Step 2: Import into n8n

1. **Open n8n interface**
   - Navigate to your n8n instance URL
   - Login with your credentials

2. **Import workflow**
   - Click **Workflows** in left sidebar
   - Click **Import from File** (top-right menu)
   - Select `workflows/compliance-monitoring.json`
   - Click **Import**

3. **Verify import**
   - Workflow should open automatically
   - You should see 11 nodes connected:
     1. Weekly Compliance Check (Schedule Trigger)
     2. Lexology Privacy Law Feed (RSS)
     3. IAPP Privacy News Feed (RSS)
     4. Combine RSS Feeds (Merge)
     5. Filter Privacy Regulations (Filter)
     6. Extract Article Details (Code)
     7. Collect All Updates (Aggregate)
     8. Any Updates Found? (IF)
     9. Send Compliance Alert (Email)
     10. No Updates (NoOp)
     11. Send Error Notification (Email - error handler)

4. **Save workflow**
   - Click **Save** button (top-right)
   - Workflow name: "Compliance Monitoring Workflow"

---

## Email Configuration

### Gmail Setup (For Testing)

1. **Enable 2-Factor Authentication**
   - Go to: https://myaccount.google.com/security
   - Enable 2-Step Verification (required for app passwords)

2. **Create App Password**
   - Visit: https://myaccount.google.com/apppasswords
   - Select app: "Mail"
   - Select device: "Other (Custom name)"
   - Name it: "n8n Compliance Monitor"
   - Click **Generate**
   - **SAVE THE PASSWORD** - you won't see it again

3. **Configure in n8n**
   - In workflow, click "Send Compliance Alert" node
   - Click **Credentials** dropdown
   - Click **Create New Credential**
   - Select credential type: **SMTP**
   - Fill in details:
     ```
     User: your-email@gmail.com
     Password: [16-character app password from step 2]
     Host: smtp.gmail.com
     Port: 465
     SSL/TLS: Enabled
     ```
   - Click **Save**

4. **Repeat for Error Notification node**
   - Click "Send Error Notification" node
   - Select the same SMTP credential you just created
   - Click **Save**

### SendGrid Setup (For Production)

1. **Create SendGrid account**
   - Visit: https://signup.sendgrid.com/
   - Sign up for free account (100 emails/day)

2. **Create API Key**
   - Navigate to: Settings > API Keys
   - Click "Create API Key"
   - Name: "n8n Compliance Monitor"
   - Permissions: "Restricted Access" → Enable "Mail Send"
   - Click **Create & View**
   - **COPY THE API KEY** - save it securely

3. **Verify sender email**
   - Navigate to: Settings > Sender Authentication
   - Click "Verify a Single Sender"
   - Enter your email and details
   - Check your email and verify

4. **Configure in n8n**
   - In workflow, click "Send Compliance Alert" node
   - Click **Credentials** dropdown
   - Click **Create New Credential**
   - Select credential type: **SMTP**
   - Fill in details:
     ```
     User: apikey
     Password: [Your SendGrid API key]
     Host: smtp.sendgrid.net
     Port: 465
     SSL/TLS: Enabled
     From Email: verified-sender@yourdomain.com
     ```
   - Click **Save**

### Custom SMTP Setup

Contact your IT department for these settings:

- **SMTP Host**: (e.g., smtp.yourcompany.com)
- **SMTP Port**: Usually 465 (SSL) or 587 (TLS)
- **Username**: Your email address
- **Password**: Your email password or app token
- **Security**: SSL/TLS or STARTTLS

Enter these in n8n as shown in Gmail/SendGrid steps above.

---

## Workflow Testing

### Configure Email Recipient

Before testing, update the recipient email:

1. **Click "Send Compliance Alert" node**
2. **Find `toEmail` parameter**
   - Current value: `CONFIGURE_YOUR_EMAIL@example.com`
3. **Replace with your email**:
   ```
   your-actual-email@yourdomain.com
   ```
4. **Click "Save"** (top-right)

### Manual Test Execution

1. **Click "Execute Workflow"** button (top-right)
   - Should see each node execute in sequence
   - Green checkmarks indicate success
   - Red X indicates errors

2. **Check execution results**
   - Click each node to view output
   - Verify RSS feeds returned articles
   - Check filter caught relevant items
   - Confirm email node executed

3. **Check your email inbox**
   - Should receive compliance alert email within 1-2 minutes
   - Check spam/junk folder if not in inbox
   - Verify email formatting looks correct

4. **Review email content**
   - Should list current regulatory updates
   - Each article should have title, source, date, summary, link
   - Action steps section should be present
   - Footer disclaimer should be visible

### Test Error Handling

1. **Temporarily break the workflow**
   - Click "Lexology Privacy Law Feed" node
   - Change URL to: `https://invalid-url-test.com/feed`
   - Save workflow

2. **Execute workflow**
   - Click "Execute Workflow"
   - Workflow should fail at RSS node

3. **Check for error notification**
   - Wait 1-2 minutes
   - Check email for error notification
   - Should receive email with error details

4. **Fix the workflow**
   - Change RSS URL back to: `https://www.lexology.com/rss/gtdt/privacy-data-protection`
   - Save workflow
   - Re-test to confirm it works

---

## Schedule Activation

### Activate Automated Schedule

1. **Verify workflow is saved**
   - Ensure no unsaved changes (check top-right)

2. **Toggle Active switch**
   - Find toggle switch in top-right corner
   - Click to enable (should turn green/blue)
   - Status should show: "Active"

3. **Verify schedule settings**
   - Click "Weekly Compliance Check" node
   - Confirm cron expression: `0 9 * * 1`
   - Confirm timezone: `Africa/Johannesburg`
   - This runs **every Monday at 9:00 AM**

4. **Check next execution**
   - n8n shows "Next execution" time below workflow name
   - Should show next Monday at 9:00 AM

### Monitor First Scheduled Run

1. **Wait for first execution**
   - Workflow will run next Monday at 9:00 AM
   - Or test with a shorter schedule (see below)

2. **Check execution history**
   - Click **Executions** tab (left sidebar)
   - Should see automatic execution in list
   - Click to view details

3. **Verify email received**
   - Check inbox Monday morning
   - If no email, check if there were any updates that week
   - Review execution logs for errors

### Test Schedule (Optional)

To test scheduling without waiting a week:

1. **Temporarily change schedule**
   - Click "Weekly Compliance Check" node
   - Change cron to run in 5 minutes
   - Example: If current time is 10:15, set: `20 10 * * *`
   - Save and ensure workflow is Active

2. **Wait 5 minutes**
   - Monitor Executions tab
   - Should see automatic execution appear

3. **Restore original schedule**
   - Change cron back to: `0 9 * * 1`
   - Save workflow

---

## Advanced Configuration

### Adding Additional Recipients

To send alerts to multiple people:

1. **Option A: Multiple email addresses**
   - In "Send Compliance Alert" node
   - Set `toEmail` to comma-separated list:
     ```
     team@company.com, manager@company.com, compliance@company.com
     ```

2. **Option B: Distribution list**
   - Create email group/alias: compliance-team@company.com
   - Add team members to group
   - Use group email in workflow

### Environment Variables (Advanced)

For better security, use environment variables:

1. **Create .env file** (if self-hosted)
   ```bash
   SMTP_USER=your-email@gmail.com
   SMTP_PASSWORD=your-app-password
   SMTP_HOST=smtp.gmail.com
   SMTP_PORT=465
   RECIPIENT_EMAIL=compliance@yourdomain.com
   ```

2. **Reference in n8n**
   - Use expressions: `{{ $env.RECIPIENT_EMAIL }}`
   - Restart n8n to load variables

### SSL/HTTPS Configuration (Self-hosted)

For production deployments:

1. **Get SSL certificate**
   - Use Let's Encrypt (free): https://letsencrypt.org/
   - Or use your organization's SSL certificate

2. **Configure reverse proxy**
   - Use nginx or Caddy
   - Example nginx config:
     ```nginx
     server {
       listen 443 ssl;
       server_name n8n.yourdomain.com;

       ssl_certificate /path/to/cert.pem;
       ssl_certificate_key /path/to/key.pem;

       location / {
         proxy_pass http://localhost:5678;
         proxy_set_header Host $host;
       }
     }
     ```

3. **Update n8n environment**
   ```yaml
   - N8N_PROTOCOL=https
   - N8N_HOST=n8n.yourdomain.com
   - WEBHOOK_URL=https://n8n.yourdomain.com/
   ```

---

## Troubleshooting

### Email Not Received

**Check 1: SMTP Credentials**
- Click email node → Credentials
- Test connection (click "Test" if available)
- Verify username/password are correct

**Check 2: Recipient Email**
- Verify email address has no typos
- Check spam/junk folder
- Try sending to different email address

**Check 3: Execution Logs**
- Go to Executions tab
- Click failed execution
- Check email node output for error message

**Common Gmail Errors**:
- "Invalid credentials" → Use app password, not regular password
- "Less secure app" → Enable 2FA and create app password
- "Daily limit exceeded" → Wait 24 hours or use SendGrid

### Workflow Fails During Execution

**RSS Feed Errors**:
- Check internet connectivity
- Test RSS URLs in browser:
  - https://www.lexology.com/rss/gtdt/privacy-data-protection
  - https://iapp.org/news/feed/
- RSS feed might be temporarily down - retry later

**Filter Returns No Results**:
- This is normal if no updates match keywords
- Workflow will end without sending email
- To test, temporarily loosen filter criteria

**Merge Node Errors**:
- Ensure both RSS feeds are connected
- Check that merge mode is "Append"

### Schedule Not Running

**Check 1: Workflow Active**
- Ensure Active toggle is ON (green/blue)
- Inactive workflows don't execute on schedule

**Check 2: Cron Expression**
- Verify format: `0 9 * * 1`
- Test cron: https://crontab.guru/

**Check 3: n8n Running**
- Self-hosted: Ensure n8n process is running
- Cloud: Should always be running

**Check 4: Timezone**
- Confirm timezone setting: Africa/Johannesburg
- Check server time matches expected timezone

### Performance Issues

**Slow Execution**:
- Normal for first run (fetching 40+ articles)
- Should complete in 30-60 seconds
- If slower, check internet speed

**Timeout Errors**:
- Increase timeout in node settings
- Reduce RSS feed limit from 20 to 10

### Need More Help?

1. **n8n Documentation**: https://docs.n8n.io
2. **n8n Community Forum**: https://community.n8n.io
3. **Check n8n logs** (self-hosted):
   ```bash
   docker logs n8n
   ```
4. **Review execution details**: Click Executions → Select failed execution

---

## Next Steps

After successful setup:

1. **Review [Testing Checklist](testing-checklist.md)** - Complete all tests
2. **Explore [Customization Guide](customization-guide.md)** - Extend functionality
3. **Monitor execution history** - Check weekly for issues
4. **Plan enhancements** - Add Slack, webhooks, or database logging

---

**Setup Complete!** Your compliance monitoring system is now operational.

*Last updated: November 15, 2025*
