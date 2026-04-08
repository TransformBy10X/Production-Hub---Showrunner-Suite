# TBTX Production Bible — Complete Instructions

## Table of Contents

1. [Quick Start Guide](#quick-start-guide)
2. [Navigation Overview](#navigation-overview)
3. [Voice Casting System](#voice-casting-system)
4. [Production Workflow](#production-workflow)
5. [Script Viewer & Collaboration](#script-viewer--collaboration)
6. [Team Management](#team-management)
7. [Marketing Tools](#marketing-tools)
8. [Social Media Integration](#social-media-integration)
9. [Customization Guide](#customization-guide)
10. [Troubleshooting](#troubleshooting)

---

## Quick Start Guide

### First-Time Setup (5 Minutes)

1. **Access Your Production Bible**
   - Navigate to your published URL
   - Click "Sign In" to authenticate with your account
   - You'll automatically be assigned the Owner role

2. **Explore the Interface**
   - The left sidebar contains all production sections
   - Each section has a unique code (e.g., VOX-002 for Voice Casting)
   - The neo-noir surveillance aesthetic provides visual consistency

3. **Review the Overview Page**
   - Quick stats: Episodes, Runtime, Characters, Scenes
   - Navigation cards to all major sections
   - Visual reference images for the production aesthetic

---

## Navigation Overview

### Sidebar Sections

| Code | Section | Purpose |
|------|---------|---------|
| OVR-001 | Overview | Dashboard and quick navigation |
| VOX-002 | Voice Casting | Character-to-voice actor mappings |
| VIS-003 | Visual Templates | Scene category visual guidelines |
| AUD-004 | Audio Assets | Sound design specifications |
| WRK-005 | Production Workflow | 10-phase checklist system |
| EPS-006 | Episode Breakdown | Scene-by-scene specifications |
| SCR-008 | Script Viewer | Searchable script with bookmarks |
| DST-007 | Distribution | Platform export requirements |
| TEAM-009 | Team Management | User roles and invitations |
| LAUNCH-010 | Launch Guide | Financial projections and strategy |
| CAST-011 | Cast Assignments | Voice actor character assignments |
| MKTG-012 | Marketing Campaign | Content calendar and templates |
| ASSET-013 | Asset Generator | Social media graphic creator |
| SCHED-014 | Post Scheduler | Social media scheduling |
| PERF-015 | Performance | Engagement metrics dashboard |

---

## Voice Casting System

### Managing Characters

Each character card displays:
- Character name and role description
- Voice specifications (tone, style, processing)
- ElevenLabs Voice ID (if applicable)
- Audio sample slots for reference recordings

### Uploading Audio Samples

1. Navigate to **Voice Casting** (VOX-002)
2. Find the character you want to update
3. Click **"Voice Samples"** to expand the audio section
4. Click **"Upload Audio"** and select your file
5. Supported formats: MP3, WAV, M4A, OGG, WebM
6. Maximum file size: 10MB per sample

### Audio Sample Types

| Type | Purpose |
|------|---------|
| Reference | Example of desired voice style |
| Audition | Actor tryout recordings |
| Final | Approved production recordings |
| Alt Take | Alternative versions for selection |

### Version History

Every uploaded audio file is tracked with:
- Upload timestamp
- Uploader name
- Approval status (Pending, Approved, Rejected)
- Version number

---

## Production Workflow

### The 10-Phase System

| Phase | Name | Key Activities |
|-------|------|----------------|
| 1 | Voice Production | Record all character dialogue |
| 2 | Audio Assembly | Compile and sequence audio |
| 3 | Visual Production | Generate scene imagery |
| 4 | Motion Design | Add subtle animations |
| 5 | Sound Design | Layer ambient and effects |
| 6 | Music Integration | Add score and transitions |
| 7 | Assembly | Combine all elements |
| 8 | QC Review | Quality control checks |
| 9 | Export | Render final deliverables |
| 10 | Distribution | Publish to platforms |

### Using the Checklist

1. Click on any phase to expand its tasks
2. Check items as you complete them
3. Progress is automatically saved
4. Use "Complete All" to mark an entire phase done
5. Use "Reset" to start a phase over

### Exporting Progress Reports

1. Click **"Print PDF"** in the header
2. A formatted report opens in a new tab
3. Use your browser's print function to save as PDF
4. Share with team members or stakeholders

---

## Script Viewer & Collaboration

### Searching the Script

1. Navigate to **Script Viewer** (SCR-008)
2. Use the search bar to find specific text
3. Filter by episode using the dropdown
4. Filter by character to see only their lines

### Bookmarking Lines

1. Click the bookmark icon next to any line
2. Choose a color category (6 options available)
3. Add an optional note
4. Access all bookmarks from the collapsible panel

### Commenting System

1. Click the comment icon on any script line
2. Choose a comment type:
   - General (gray)
   - Direction (blue)
   - Performance (green)
   - Technical (orange)
   - Approval (teal)
   - Revision (red)
3. Write your comment and submit
4. Reply to existing comments for threaded discussions
5. Mark comments as resolved when addressed

---

## Team Management

### User Roles

| Role | Permissions |
|------|-------------|
| **Owner** | Full access to all features, can manage team |
| **Producer** | Manage workflow, approve content, view all |
| **Director** | Edit visual/audio specs, manage cast |
| **Writer** | Edit script, add comments |
| **Program Manager** | View workflow, manage schedule |
| **Editor** | Upload/edit audio and visual assets |
| **Voice Actor** | View assigned characters, upload samples |
| **Viewer** | Read-only access to all sections |

### Inviting Team Members

1. Navigate to **Team Management** (TEAM-009)
2. Click **"Invite Member"**
3. Enter their email address
4. Select their role
5. Click **"Send Invitation"**

### Managing Permissions

- Role changes take effect immediately
- Users can be removed by clicking the remove icon
- Activity is logged for accountability

---

## Marketing Tools

### Marketing Campaign Page

The campaign is structured around National Human Trafficking Awareness Day (January 11), featuring:
- 6-day content calendar (January 6-11)
- 8 character social media profiles
- Ready-to-use post templates
- Hashtag recommendations
- Partner organization integration

### Asset Generator

1. Navigate to **Asset Generator** (ASSET-013)
2. Select a character from the dropdown
3. Choose a platform (Twitter, Instagram, Instagram Story, TikTok)
4. Select a visual style:
   - **Standard**: Clean neo-noir aesthetic
   - **Glitch**: RGB shift with digital corruption
   - **Redacted**: Classified document style
   - **Emergency Alert**: Broadcast warning format
5. Customize hashtags and branding options
6. Click **"Export PNG"** to download

### Post Scheduler

1. Navigate to **Post Scheduler** (SCHED-014)
2. Click **"Schedule Post"**
3. Select character, platform, and visual style
4. Set the scheduled date and time
5. Write or paste your post content
6. Add hashtags
7. Click **"Schedule Post"**

### Manual Posting Workflow

Since API credentials are not configured by default:
1. Click **"Quick Post"** on any scheduled post
2. Content is automatically copied to clipboard
3. Click the platform icon to open in a new tab
4. Paste and post manually
5. Return and click **"Mark as Published"**
6. Optionally add the post URL for tracking

---

## Social Media Integration

### API Status

The Post Scheduler shows integration status for:
- Twitter/X
- Instagram
- TikTok
- Facebook

Gray indicators mean manual posting mode is active.

### Enabling Automated Posting

To enable one-click publishing, you'll need API credentials:

**Twitter/X:**
1. Apply at developer.twitter.com
2. Create a project and app
3. Generate API keys and access tokens
4. Add to Settings → Secrets

**Instagram (via Meta):**
1. Create a Meta Developer account
2. Set up a Facebook Business Page
3. Connect your Instagram Professional Account
4. Generate access token with publishing permissions
5. Add to Settings → Secrets

---

## Customization Guide

### Adapting for Your Project

This template is designed to be customized. Here's how to adapt each section:

**Voice Casting:**
- Update character names and descriptions
- Modify voice specifications
- Add or remove character slots

**Visual Templates:**
- Adjust color palette descriptions
- Update motion treatment guidelines
- Modify scene category names

**Episode Breakdown:**
- Change episode count and titles
- Update scene descriptions
- Modify runtime estimates

**Script Viewer:**
- Replace script content with your own
- Update character filter options
- Adjust episode structure

### Branding Customization

The neo-noir surveillance aesthetic can be modified:
- Primary color (teal): Update CSS variables
- Typography: Modify font imports
- Logo: Replace in Settings → General

---

## Troubleshooting

### Common Issues

**"Page not loading"**
- Refresh the browser
- Clear cache and cookies
- Try a different browser

**"Can't upload audio files"**
- Check file format (MP3, WAV, M4A, OGG, WebM)
- Ensure file is under 10MB
- Verify you have Editor or higher permissions

**"Checklist not saving"**
- Ensure you're logged in
- Check internet connection
- Try refreshing the page

**"Can't see certain sections"**
- Verify your assigned role
- Contact the Owner for permission changes

**"Social media post not scheduling"**
- Ensure all required fields are filled
- Check that scheduled time is in the future
- Verify character selection

### Getting Help

If you encounter issues not covered here:
1. Check the Launch Guide for additional documentation
2. Review the Marketing Campaign page for content guidance
3. Contact our support team

---

## Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `Ctrl/Cmd + K` | Open search |
| `Ctrl/Cmd + /` | Toggle sidebar |
| `Esc` | Close dialogs |

---

## Version History

| Version | Date | Changes |
|---------|------|---------|
| 1.0 | January 2026 | Initial release |

---

*Thank you for choosing us. Build something amazing.*

© 2026 TransformBy10X. All rights reserved.
