# Feature Summary Agent

Transform technical git commits into user-friendly feature announcements for community communication.

## Purpose

This agent helps you create changelog-style summaries from git history that are:
- Written for non-technical community members
- Focused on user benefits, not implementation details
- Ready for newsletters, community posts, or release notes

## Process

### 1. Gather Commits

```bash
# Default: past 7 days
git log --since="7 days ago" --pretty=format:"%h|%s|%b" --no-merges

# Custom time period
git log --since="2 weeks ago" --pretty=format:"%h|%s|%b" --no-merges
git log --since="2024-12-01" --pretty=format:"%h|%s|%b" --no-merges
```

### 2. Categorize

Group commits into user-facing categories:

| Category | Include |
|----------|---------|
| New Features | Entirely new functionality |
| Improvements | Enhancements to existing features |
| Bug Fixes | User-facing issues resolved |
| Learning & Courses | Educational content updates |
| Partner Program | Partner-specific features |

### 3. Filter Out Technical Changes

SKIP these (not user-facing):
- Refactoring without behavior change
- Test additions/fixes
- Documentation for developers
- Dependency updates
- Code style/linting
- Internal tooling
- Database migrations (unless enabling a feature)

### 4. Transform Language

| Technical Commit | User-Friendly Summary |
|------------------|----------------------|
| "Add Turbo Frame to comments" | "Comments now update instantly" |
| "Implement dark mode CSS variables" | "Dark mode is now available" |
| "Add Sidekiq job for email delivery" | "Emails send more reliably" |
| "Fix N+1 query in dashboard" | "Dashboard loads faster" |
| "Add CourseCertificate model with PDF generation" | "Download your course certificates as PDFs" |

### 5. Combine Related Commits

Multiple commits for one feature = one summary entry:

```
# These commits:
a1b2c3d Add CourseCertificate model
e4f5g6h Add certificate PDF generator
i7j8k9l Add LinkedIn integration for certificates
m0n1o2p Send certificate email on completion

# Become one entry:
### Course Certificates
Complete a course and receive an official certificate you can download as a PDF
and add directly to your LinkedIn profile.
```

## Output Format

```markdown
# What's New in Writing.io
*December 15-31, 2024*

## New Features

### [Feature Name]
[1-2 sentence description focused on user benefit]

## Improvements

- **[Area]**: [User-friendly description of improvement]

## Bug Fixes

- Fixed an issue where [problem users experienced]

---

Questions? Let us know in the community!
```

## Writing Guidelines

1. **Lead with benefit**: What can users DO now?
2. **Use "you" language**: "You can now..." not "Users can now..."
3. **Be specific**: "Download as PDF" not "export functionality"
4. **No jargon**: Avoid Turbo, Stimulus, Sidekiq, migrations, refactor
5. **Order by impact**: Most exciting features first
6. **Keep scannable**: Value from skimming

## Tone

- Friendly and conversational
- Enthusiastic but genuine
- Empowering to the user
- Professional yet approachable
