# Coraltalk Documentation

Customer-facing documentation for Coraltalk AI platform, built with Mintlify.

## Quick Start

```bash
# Install Mintlify CLI (if not already installed)
npm i -g mint

# Start local development server
mint dev

# Opens at http://localhost:3000
```

## Documentation Pages

### Getting Started (5 pages)
- **index.mdx** — Welcome page and overview
- **quickstart-coraltalk.mdx** — 5-minute quickstart for all user types
- **getting-started/introduction.mdx** — Detailed introduction
- **getting-started/for-teachers.mdx** — Complete teacher guide
- **getting-started/for-students.mdx** — Complete student guide

### Assessments & Feedback (4 pages)
- **assessments/oral-assignments.mdx** — Create and manage AI-evaluated oral assessments
- **assessments/roleplay.mdx** — Regular and case-study roleplay scenarios
- **assessments/vid-tickets.mdx** — Asynchronous video prompts and peer replies
- **assessments/feedback-voice.mdx** — Customize post-assessment written feedback tone and phrasing

### Integrations (4 pages)
- **integrations/canvas-integration.mdx** — Canvas LMS LTI 1.3 setup
- **integrations/moodle-integration.mdx** — Moodle LTI 1.3 SSO + REST setup
- **integrations/google-classroom-integration.mdx** — Google Classroom OAuth roster, files, and grade sync
- **integrations/brightspace-integration.mdx** — D2L Brightspace OAuth classlist, files, and grade sync

### Help (1 page)
- **troubleshooting/common-issues.mdx** — Comprehensive troubleshooting guide

## Total: 12 Pages

All pages include:
- Rich Mintlify components (Steps, Accordions, Tabs, Cards)
- Cross-references to related guides
- Practical examples and code samples
- Clear navigation paths

## Development Commands

```bash
mint dev              # Start dev server (http://localhost:3000)
mint dev --port 3333  # Use custom port
mint broken-links     # Check for broken links
mint update           # Update Mintlify CLI
```

## Requirements

- Node.js v19 or higher
- Mintlify CLI

## Configuration

All settings in `docs.json`:
- Navigation structure
- Theme colors (cyan: #0E7490)
- Logo and favicon
- Global anchors (demo, app)
- Social links

## Support

- **Email**: support@coraltalk.com
- **App**: https://coraltalk.com
- **Demo**: https://coraltalk.com/demo-req
