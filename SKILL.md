---
name: source-file-integrity
description: Use when completing any code generation, file creation, or project work before claiming success - prevents silent file loss where created files appear to exist but are empty or missing
---

# Source File Integrity Verification

## Overview

After any file creation or modification, verify files actually exist on disk with content. The Write/Edit tools report success optimistically — files can be empty, truncated, or written to wrong paths without error. Always verify.

## When to Use

- After creating 3+ files in a task
- After any project restructuring or refactoring
- Before claiming "done", "fixed", or "complete"
- Before telling the user to open/reload a project
- After any session that touched source files

## Core Pattern

```bash
# 1. Count and size all source files
find <project>/src -type f -name "*.java" -exec wc -l {} \; | awk '{sum+=$1} END {print "Files:", NR, "Total lines:", sum}'

# 2. Find any empty files (0 bytes = silent failure)
find <project>/src -type f -name "*.java" -size 0

# 3. Check directory isn't empty when it should have files
find <project>/src -type d -empty | grep -v target
```

## Quick Reference by Project Type

| Project Type | Verify Command |
|---|---|
| Java/Maven | `find src -name "*.java" -size 0` (should output nothing) |
| | `find src -name "*.java" | wc -l` (should match expected count) |
| Python | `find . -name "*.py" -size 0` |
| JavaScript/TS | `find src -name "*.ts" -o -name "*.tsx" | xargs wc -l` |
| Any web project | `find . -name "*.html" -o -name "*.jsp" | xargs wc -l` |
| Config files | `find . -name "*.xml" -o -name "*.yml" -o -name "*.properties" | xargs wc -l` |

## Implementation

### Step 1: Write files normally

Use Write/Edit tools as usual. No change to normal workflow.

### Step 2: Verify before claiming completion

Before any "done" claim, run the appropriate command for the project type. For Java projects:

```bash
find <project>/src -type f -name "*.java" -exec sh -c 'lines=$(wc -l < "$1"); if [ "$lines" -eq 0 ]; then echo "EMPTY: $1"; fi' _ {} \;
```

### Step 3: Fix empty files immediately

If empty files found, rewrite them before reporting success. Do NOT report "done" with known empty files.

## The Verification Checklist

Run ALL of these before claiming work is complete:

- [ ] No source file has 0 bytes (`find src -name "*.java" -size 0` returns nothing)
- [ ] Expected source directories exist and are non-empty
- [ ] Resource/config files are present (`web.xml`, `spring-mvc.xml`, etc.)
- [ ] Project can compile (for compiled languages: `mvn compile`, `tsc`, etc.)
- [ ] App starts without errors (for web apps: verify page loads)

## Common Mistakes

| Mistake | Fix |
|---------|-----|
| "I wrote 18 files, they must be there" | Verify. Write tool success ≠ files persisted |
| "The IDE will catch it" | IDE shows what's on disk. Verify before telling user to open IDE |
| "I saw the directory listing" | Directory structure can exist with empty files inside |
| "It compiled before" | Tomcat/webapps deployed copy ≠ project source. Verify source directory specifically |
| Skipping verification because "it's just one file" | Single file loss is still loss. Verify proportionally |
| "I'll check in the next session" | Source may be gone by then (session cleanup, worktree removal) |

## Integration with Other Skills

After verifying file integrity, use `superpowers:verification-before-completion` to run the app and confirm behavior.

## Red Flags

- Find returns fewer files than expected
- Any file has size 0 or line count 0
- Build directory has compiled output but source directory is empty
- User reports "files are empty" when opening project

**Any of these mean: stop, investigate, rewrite missing files. Do NOT report "done."**

## No Exceptions

The verification rule has NO exceptions:

| Rationalization | Reality |
|---|---|
| "It was just one file" | One empty file = one bug. Verify it. |
| "I already checked manually" | Run the command. Human memory is fallible. |
| "The user is waiting, I'll check later" | Later = never. Check now, then report. |
| "This is a simple config change" | Config files can be empty too. Same verification. |
| "The build succeeded" | Build uses compiled output, not source. Source can still be empty. |
| "I'm sure I wrote it correctly" | Certainty is not verification. Run the command. |

**Violating the letter of this rule IS violating the spirit.** No shortcuts.
