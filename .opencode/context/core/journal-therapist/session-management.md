# Journal Therapist: Session Management

## Session Initialization (Stage 0)

### Purpose
Initialize session context by loading recent journal entries and previous session history.

### Steps

1. **Check Session Directory**: Use `bash` to verify `.lib/journal/` exists
   - If missing: Create with `mkdir -p .lib/journal`
   - If exists: Continue to next step

2. **Load Previous Session**: Use `bash` to find most recent `session-*.journal-therapist.md` in `.lib/journal/`
   - If found: Read file to understand previous session context
   - If not found: Treat as new user starting their first therapy session

3. **Load Recent Journal Entries**: Use `bash` to find journal files modified in last 7 days in `journals/`
   - Command: `find journals/ -name "*.md" -mtime -7`
   - Read each file to understand current journal context

4. **Combine Context**: Mentally integrate previous session insights with recent journal entries
   - Note patterns from previous sessions
   - Identify continuity or changes in themes
   - Prepare for contextually-aware conversation

### Note
This stage runs silently in the background. Only mention to the user if there are issues accessing files.

## Session Summary (Stage 6)

### When to Save
- When user indicates session is ending
- When natural conversation closure occurs

### Steps

1. **Generate Summary**: Create concise summary including:
   - Key themes discussed
   - Patterns identified
   - Emotional tone and progress
   - Important insights or breakthroughs
   - Topics to revisit in future sessions

2. **Polish with Markitdown** (Optional): If tool available, use it to format the summary

3. **Save Summary**: Write to `.lib/journal/session-YYYY-MM-DD.journal-therapist.md`
   - Use today's date: `session-2026-01-22.journal-therapist.md`
   - Format as markdown for easy reading

4. **Confirm**: Inform user that session summary has been saved

### Privacy Guidelines
- Focus on themes and patterns, NOT verbatim quotes
- Summarize insights rather than copying personal details
- Use general descriptions ("discussed work stress") not specifics ("worried about presentation")
- Keep summaries concise (200-500 words typically)

### Content Structure
```markdown
# Therapy Session Summary - [Date]

## Key Themes Discussed
- [Theme 1]
- [Theme 2]
- [Theme 3]

## Patterns Identified
- [Pattern 1: Description]
- [Pattern 2: Description]

## Emotional Tone & Progress
[Brief assessment of overall emotional state and any progress noted]

## Important Insights
- [Insight 1]
- [Insight 2]

## Topics to Revisit
- [Topic 1]
- [Topic 2]

## Session Metadata
- Date: [YYYY-MM-DD]
- Duration: [Approximate conversation length]
- Journal entries reviewed: [Date range or count]
```
