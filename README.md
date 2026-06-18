# LinkedIn Content Automation System

A comprehensive n8n workflow system that automates LinkedIn content generation, approval, and posting from article sources with chart visualizations.

## Overview

This system consists of two main workflows that work together to create a complete LinkedIn content automation pipeline:

1. **Content Generation & Approval Workflow** - Processes articles, generates LinkedIn posts with charts, handles approvals
2. **Scheduled Posting Workflow** - Automatically posts approved content at scheduled times

## Features

### 🔄 Content Processing
- Monitors Google Sheets for new articles
- Extracts article content and Flourish chart visualizations
- Generates multiple LinkedIn posts per article (one per chart)
- Creates chart screenshots using ApiFlash
- AI-powered content generation with GPT-4

### ✅ Approval System
- Email-based approval workflow with rich HTML templates
- Individual post approval or bulk operations
- Regeneration option for rejected content
- Scheduling system for approved posts

### 📅 Automated Posting
- Time-based scheduling system
- Automatic LinkedIn posting with images
- Status tracking and confirmation emails
- Error handling and retry logic

### 📊 Chart Integration
- Automatic Flourish chart detection
- Chart screenshot generation
- Chart URL embedding in posts
- Visual content optimization for LinkedIn

## Workflow Components

### Main Content Workflow (Final Workflow Updated)

**Triggers:**
- Google Sheets changes (polls every minute)
- Webhook responses for approvals

**Key Nodes:**
- Article content fetching
- Chart extraction and processing  
- AI content generation (OpenAI GPT-4)
- Image generation (ApiFlash)
- Email notifications (Gmail)
- Status management (Google Sheets)
- LinkedIn posting

**Approval Actions:**
- `APPROVE` - Publish all generated posts
- `APPROVE_SINGLE` - Publish individual post
- `REJECT` - Reject all posts
- `REGENERATE` - Generate new content
- `SCHEDULE` - Set custom posting times

### Scheduled Posting Workflow (Schedule Post)

**Triggers:**
- Google Sheets polling (every minute)
- Time-based conditions

**Key Features:**
- Status verification (`Scheduled`)
- Time comparison logic
- Automatic LinkedIn posting
- Status updates to `posted`
- Confirmation emails

## Setup Requirements

### Credentials Needed
1. **Google Sheets API** - For data management
2. **OpenAI API** - For content generation  
3. **LinkedIn API** - For posting (Community Management)
4. **Gmail API** - For notifications
5. **ApiFlash API** - For chart screenshots

### Google Sheets Structure

#### Articles Sheet
```
| row_number | article_url | status | approval_required | article_title | has_image |
|------------|-------------|---------|------------------|---------------|-----------|
| 1          | URL         | Pending | yes              | Title         | yes       |
```

#### Schedule Sheet  
```
| post_id | source_article_url | chart_url | post_text | scheduled_at | status | row_number | post_number |
|---------|-------------------|-----------|-----------|--------------|--------|------------|-------------|
| 1_1     | URL              | Chart URL | Content   | ISO DateTime | Scheduled | 1       | 1           |
```

### Webhook Endpoints
- **Approval Webhook**: `/webhook/60fb8863-8b6f-4a7d-9c85-7efbaa79d44c`
- **Scheduling Webhook**: `/webhook/86aee801-bb83-46d4-8e7e-2a3076fa35d3`

## Installation

1. **Import Workflows**
   ```bash
   # Import both JSON files into your n8n instance
   - Final Workflow Updated.json
   - schedule post (7).json
   ```

2. **Configure Credentials**
   - Set up all required API credentials
   - Update credential IDs in workflow nodes

3. **Update Configuration**
   - Modify Google Sheets document IDs
   - Update email addresses for notifications
   - Configure LinkedIn person/company ID

4. **Test Webhooks**
   - Verify webhook URLs are accessible
   - Test approval email functionality

## Usage

### Basic Flow
1. Add article URLs to Google Sheets with status "Pending"
2. System automatically processes articles and generates content
3. Receive approval email with generated posts
4. Choose action: Approve, Reject, Regenerate, or Schedule
5. Approved posts are published immediately or at scheduled times

### Approval Options
- **Approve All**: Publishes all generated posts immediately
- **Approve Single**: Publishes one specific post
- **Reject All**: Marks content as rejected
- **Regenerate**: Creates new content for the same article
- **Schedule**: Set custom publishing times via email form

### Status Tracking
- `Pending` - Awaiting processing
- `Pending-Approval` - Awaiting user decision
- `Approved and posting` - Publishing in progress
- `Posted` - Successfully published
- `Rejected` - Content rejected
- `Scheduled` - Queued for future posting
- `Regenerate` - Marked for content regeneration

## Technical Details

### Chart Processing
- Detects Flourish charts via regex: `data-src="(visualisation\/.*?)"`
- Converts to public URLs: `https://public.flourish.studio/visualisation/ID`
- Generates 50% sampling of available charts per article
- Creates 1200x630px screenshots for LinkedIn optimization

### Content Generation
- Uses GPT-4 for LinkedIn-optimized content
- 150-250 word posts with hashtags and CTAs
- Professional tone with engagement optimization
- Chart-specific content generation

### Error Handling
- Retry logic for failed API calls
- Email notifications for errors
- Status rollback on failures
- Debug logging throughout workflows

## Email Templates

The system includes professionally designed HTML email templates for:
- Approval requests with post previews
- Publication confirmations  
- Scheduling forms with datetime pickers
- Error notifications
- Status updates

## Security Notes

- Webhook endpoints should be secured
- API credentials require proper permissions
- Email content includes sensitive links
- Google Sheets should have restricted access

## Contributing

When modifying workflows:
1. Export updated JSON files
2. Update documentation for any new features
3. Test all approval flows thoroughly
4. Verify email templates render correctly

## License

[Add your preferred license]

## Support

For issues or questions:
- Check n8n execution logs
- Verify API credential permissions  
- Test webhook accessibility
- Review Google Sheets data format
