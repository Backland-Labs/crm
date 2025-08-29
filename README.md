# CRM File System

A simple, file-based CRM system using Markdown for managing contacts, companies, and relationships.

## Directory Structure

```
crm/
├── contacts/
│   ├── individuals/     # Individual contact files
│   └── companies/        # Company profile files
├── interactions/         # Meeting notes and interaction logs
├── pipeline/            # Deal tracking and opportunity management
├── templates/           # Templates for new entries
└── archive/             # Inactive contacts and closed deals
```

## Quick Start

### Adding a New Contact
1. Copy `templates/contact-template.md` to `contacts/individuals/firstname-lastname.md`
2. Fill in the contact details
3. Update status and follow-up dates as needed

### Adding a New Company
1. Copy `templates/company-template.md` to `contacts/companies/company-name.md`
2. Fill in company information
3. Link to individual contacts using relative paths

## File Naming Conventions

- **Individuals:** `firstname-lastname.md` (lowercase, hyphenated)
- **Companies:** `company-name.md` (lowercase, hyphenated)
- **Interactions:** `YYYY-MM-DD-type-participant.md`

## Status Definitions

### Contact Status
- **Lead:** Initial contact, not yet qualified
- **Active:** Ongoing conversations
- **Engaged:** Regular interaction, high interest
- **Dormant:** No recent activity but potential remains
- **Do-Not-Contact:** Opted out or relationship ended

### Relationship Strength
- **Cold:** No prior relationship
- **Warm:** Some rapport established
- **Hot:** Strong relationship, high engagement

## Search and Organization

### Using Tags
Add tags at the bottom of each file for easy searching:
- Industry tags: `#saas` `#fintech` `#healthcare` `#technology` `#automotive` `#food-service`
- Location tags: `#san-diego`
- Role tags: `#cto` `#vp` `#engineering`
- Technology tags: `#ai` `#ml` `#genai` `#machine-learning`
- Company tags: `#tesla` `#qualcomm` `#rubios` `#shopboss`
- Event tags: `#AI-Tinkerers:speaker` `#AI-Tinkerers:sponsor`
- Status tags: `#active` `#prospect` `#client`
- Priority tags: `#high-priority` `#follow-up`

### Finding Information
Use your text editor's search functionality to find:
- All contacts at a company: Search for company name
- All contacts with a tag: Search for `#tagname`
- Upcoming follow-ups: Search for dates

## Best Practices

1. **Regular Updates:** Update contact status after each interaction
2. **Cross-linking:** Use relative links to connect related contacts and companies
3. **Transcript Links:** Store meeting recordings/transcripts externally, link in files
4. **Archiving:** Move inactive contacts to `archive/` to keep main directories clean
5. **Backup:** Regular git commits to track changes and maintain history

## Workflow Tips

- Review `Next Follow-up` dates weekly
- Use pipeline folder for active deals
- Keep interaction logs in `interactions/` folder with date prefixes
- Tag contacts for easy bulk operations and reporting