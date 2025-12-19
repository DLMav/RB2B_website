# RB2B Setup Guide for DipenTech Website

## Overview

This guide will help you set up RB2B (Revenue-Based B2B) visitor identification on your website hosted at:
`https://swanclone1-git-main-dlmavs-projects.vercel.app/`

## What You Need

| Item | Where to Get It |
|------|-----------------|
| RB2B Account | https://rb2b.com (free tier: 200 identifications/month) |
| RB2B Key | RB2B Dashboard → Settings → Tracking |
| n8n Instance | Cloud (https://n8n.cloud) or Self-hosted |
| Webhook URL | From your n8n instance |

---

## Step 1: Sign Up for RB2B

1. Go to **https://rb2b.com**
2. Click **"Start Free"** or **"Sign Up"**
3. Enter your email and create account
4. Verify your email

**Free Tier Includes:**
- 200 person identifications/month
- Slack integration
- Webhook support
- US visitors only

---

## Step 2: Get Your RB2B Tracking Key

1. Log into RB2B Dashboard
2. Go to **Settings** → **Tracking**
3. Copy your **RB2B Key** (looks like: `XXXXXXXX-XXXX-XXXX-XXXX-XXXXXXXXXXXX`)

---

## Step 3: Add RB2B Script to Your Website

Replace `YOUR_RB2B_KEY_HERE` in your website's `<head>` section:

```html
<!-- RB2B Tracking Script -->
<script>
!function () {
    var reb2b = window.reb2b = window.reb2b || [];
    if (reb2b.invoked) return;
    reb2b.invoked = true;
    reb2b.methods = ["identify", "collect"];
    reb2b.factory = function (method) {
        return function () {
            var args = Array.prototype.slice.call(arguments);
            args.unshift(method);
            reb2b.push(args);
            return reb2b;
        };
    };
    for (var i = 0; i < reb2b.methods.length; i++) {
        var key = reb2b.methods[i];
        reb2b[key] = reb2b.factory(key);
    }
    reb2b.load = function (key) {
        var script = document.createElement("script");
        script.type = "text/javascript";
        script.async = true;
        script.src = "https://s3-us-west-2.amazonaws.com/b2bjsstore/b/" + key + "/reb2b.js.gz";
        var first = document.getElementsByTagName("script")[0];
        first.parentNode.insertBefore(script, first);
    };
    reb2b.SNIPPET_VERSION = "1.0.1";
    
    // ⚠️ REPLACE WITH YOUR ACTUAL RB2B KEY
    reb2b.load("YOUR_RB2B_KEY_HERE");
}();
</script>
```

---

## Step 4: Set Up Webhook in RB2B

### Option A: Direct Slack Integration (Easiest)

1. In RB2B Dashboard → **Integrations** → **Slack**
2. Connect your Slack workspace
3. Select channel for notifications
4. Done! You'll get Slack alerts for each identified visitor

### Option B: Custom Webhook (For n8n/Custom Processing)

1. In RB2B Dashboard → **Integrations** → **Webhooks**
2. Click **"Add Webhook"**
3. Enter your webhook URL:
   ```
   https://your-n8n-instance.com/webhook/rb2b-visitor
   ```
4. Select events to receive:
   - ✅ New Visitor Identified
   - ✅ Page View
5. Save

---

## Step 5: Import n8n Workflow

1. Open your n8n instance
2. Click **"Import Workflow"**
3. Import the file: `n8n-rb2b-workflow.json`
4. Configure credentials:
   - **Slack**: Connect your workspace
   - **Google Sheets**: Connect and create a sheet with columns:
     - Timestamp, Full Name, Email, Title, Company, LinkedIn, Phone, City, State, Pages Viewed, Source

5. Update the Google Sheet ID in the workflow
6. **Activate** the workflow

---

## Step 6: Deploy to Vercel

1. Update your `index.html` with the RB2B script (with your key)
2. Commit and push to GitHub
3. Vercel will auto-deploy

OR manually:
```bash
vercel deploy --prod
```

---

## Testing

### Can't Test with Your Own IP
⚠️ **RB2B will NOT identify you** because:
- You're in India (RB2B is US-only)
- You'd need a US-based visitor to test

### How to Test
1. Ask a US-based colleague to visit your site
2. Or use a US VPN (might not work due to detection)
3. Wait for real US traffic

### What You'll See When It Works

**In Slack:**
```
🎯 New Website Visitor Identified!

Person: John Smith
Title: VP of Marketing
Company: Acme Corp
Email: john.smith@acmecorp.com
LinkedIn: linkedin.com/in/johnsmith
Location: San Francisco, CA

Pages Viewed:
• /
• /pricing
• /demo

Identified via RB2B
```

**In Google Sheets:**
| Timestamp | Full Name | Email | Title | Company | LinkedIn | Phone | City | State | Pages Viewed |
|-----------|-----------|-------|-------|---------|----------|-------|------|-------|--------------|
| 2024-12-19T10:30:00Z | John Smith | john.smith@acmecorp.com | VP of Marketing | Acme Corp | linkedin.com/in/johnsmith | +1-555-1234 | San Francisco | CA | /, /pricing, /demo |

---

## Expected RB2B Webhook Payload

This is what RB2B sends to your webhook:

```json
{
  "email": "john.smith@acmecorp.com",
  "firstName": "John",
  "lastName": "Smith",
  "title": "VP of Marketing",
  "company": "Acme Corp",
  "linkedIn": "https://linkedin.com/in/johnsmith",
  "phone": "+1-555-123-4567",
  "pageViews": [
    {
      "url": "https://swanclone1-git-main-dlmavs-projects.vercel.app/",
      "timestamp": "2024-12-19T10:30:00Z"
    },
    {
      "url": "https://swanclone1-git-main-dlmavs-projects.vercel.app/pricing",
      "timestamp": "2024-12-19T10:32:00Z"
    }
  ],
  "ipAddress": "203.45.67.89",
  "location": {
    "city": "San Francisco",
    "state": "CA",
    "country": "US"
  },
  "companyData": {
    "name": "Acme Corp",
    "industry": "Software",
    "employees": "500-1000",
    "revenue": "$50M-$100M"
  }
}
```

---

## Limitations

| Limitation | Details |
|------------|---------|
| **US Only** | RB2B only identifies US-based visitors |
| **Free Tier** | 200 identifications/month |
| **Match Rate** | ~15-30% of visitors can be identified |
| **No Real-time** | Some delay in identification (minutes to hours) |
| **Business Only** | Works best for B2B traffic |

---

## Alternatives for Non-US Traffic

Since you're targeting US companies, RB2B is perfect. But if you ever need global coverage:

| Tool | Coverage | Pricing |
|------|----------|---------|
| **Leadfeeder** | Global (EU-focused) | $99/mo+ |
| **Clearbit Reveal** | Global | Contact sales |
| **6sense** | Global | Enterprise |
| **Factors.ai** | Global | Contact sales |

---

## Troubleshooting

### "No visitors being identified"
- Ensure RB2B script is on ALL pages
- Check browser console for script errors
- Verify your RB2B key is correct
- Remember: Only US visitors are identified

### "Webhook not receiving data"
- Test webhook URL manually with curl
- Check n8n workflow is active
- Verify webhook URL in RB2B dashboard

### "Low match rate"
- This is normal (15-30%)
- RB2B can only identify visitors in their database
- More traffic = more identifications

---

## Cost Estimate

| Traffic Level | Free Tier | Pro Needed |
|---------------|-----------|------------|
| <200 US visitors/month | ✅ Covered | No |
| 200-1000 US visitors/month | ❌ | Yes ($149/mo) |
| 1000+ US visitors/month | ❌ | Yes (Custom) |

---

## Files Included

1. `index.html` - Updated with RB2B tracking script
2. `n8n-rb2b-workflow.json` - Import into n8n
3. `SETUP_GUIDE.md` - This file

---

## Quick Start Checklist

- [ ] Sign up at rb2b.com
- [ ] Get RB2B tracking key
- [ ] Update index.html with your key
- [ ] Deploy to Vercel
- [ ] Set up webhook in RB2B dashboard
- [ ] Import n8n workflow
- [ ] Configure Slack & Google Sheets
- [ ] Activate n8n workflow
- [ ] Wait for US visitor traffic

---

## Support

- **RB2B Help**: https://help.rb2b.com
- **n8n Docs**: https://docs.n8n.io
- **Vercel Docs**: https://vercel.com/docs

Good luck! 🚀
