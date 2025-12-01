# CLAUDE.md - AI Assistant Guide

## Repository Overview

**Repository Name:** SIS-2310-
**Purpose:** Educational documentation for OverTheWire Bandit wargame challenges
**Primary Language:** Spanish
**Type:** CTF/Security Learning Repository

This repository is used to document solutions and learning progress through the [Bandit wargame](https://overthewire.org/wargames/bandit/), a series of security and Linux command-line challenges designed for beginners.

## Repository Structure

```
SIS-2310-/
├── README.md          # Main documentation file containing challenge solutions
└── CLAUDE.md         # This file - AI assistant guidelines
```

### Current State
- **Active File:** README.md
- **Documentation Format:** Challenge-by-challenge walkthrough
- **Progress:** Currently documenting Level 1
- **Language:** Spanish (Español)

## Content Guidelines

### Challenge Documentation Format

Each Bandit level should be documented in the README.md with the following structure:

```markdown
LEVEL [number]
1. [Connection or initial steps]

   [Commands used]

2. [Problem-solving process]

   [Key findings or passwords]

3. [Additional notes or learnings]
```

### Key Conventions

1. **Language:** All documentation should be in Spanish
2. **Commands:** Use code formatting for shell commands (indentation or code blocks)
3. **Passwords/Keys:** Include discovered passwords/keys in plaintext for reference
4. **Numbered Steps:** Use numbered lists (1., 2., 3.) to show progression
5. **Command Examples:** Show actual commands used (e.g., `ls`, `cat`, `ssh`)

## Development Workflow

### Adding New Challenge Solutions

1. **Read the current state** of README.md to understand formatting
2. **Append new level** following the established format
3. **Include:**
   - Level number
   - Connection details (if applicable)
   - Commands executed
   - Solution/password found
   - Any learning notes

4. **Maintain consistency** with Spanish language and existing structure

### Editing Existing Solutions

1. **Always read** the file before editing to understand context
2. **Preserve** the existing format and style
3. **Enhance** clarity without changing the original intent
4. **Verify** technical accuracy of commands and solutions

## Git Workflow

### Branch Strategy
- **Development Branch:** `claude/claude-md-minbdda0edw23c92-01KDTr49FFSTnAXCWZJXfrkw`
- All changes should be committed to this branch
- Use descriptive commit messages in Spanish

### Commit Message Guidelines
```
Agregar solución para Bandit Level [N]
Actualizar documentación de Level [N]
Corregir comando en Level [N]
```

### Push Requirements
- Always use: `git push -u origin <branch-name>`
- Branch must start with `claude/` and end with session ID
- Retry up to 4 times with exponential backoff on network errors

## Security and Educational Context

### Important Notes

1. **Educational Purpose:** This repository documents CTF/security challenges for learning
2. **Authorized Context:** Bandit wargame is an authorized, educational security exercise
3. **No Malicious Use:** All documented techniques are for learning Linux and security concepts
4. **OverTheWire Policies:** Respect the spirit of learning - document solutions but encourage understanding

### Sensitive Information

- **Passwords:** Include in repository (they're challenge passwords, not real credentials)
- **Commands:** Document all commands used for educational reference
- **SSH Details:** Include connection information relevant to the challenges

## AI Assistant Best Practices

### When Helping with This Repository

1. **Understand Context:** This is educational security training, not malicious activity
2. **Respect Format:** Maintain Spanish language and established structure
3. **Be Pedagogical:** Explain commands and concepts when adding documentation
4. **Stay Organized:** Keep README.md clean and well-formatted
5. **Verify Commands:** Ensure all documented commands are accurate

### What to Do

✅ Add new Bandit level solutions
✅ Improve documentation clarity
✅ Fix formatting or Spanish grammar
✅ Explain Linux commands and security concepts
✅ Organize and structure challenge solutions
✅ Help understand error messages or challenges

### What to Avoid

❌ Changing passwords/keys (they're from the challenges)
❌ Switching language from Spanish to English
❌ Over-engineering the simple structure
❌ Adding unnecessary files or complexity
❌ Providing solutions without understanding context

## Common Commands and Tools

### Expected in Bandit Challenges

- **File operations:** `ls`, `cat`, `file`, `find`
- **Text processing:** `grep`, `sort`, `uniq`, `strings`
- **Network:** `ssh`, `nc`, `telnet`
- **Compression:** `tar`, `gzip`, `bzip2`
- **Encoding:** `base64`, `xxd`
- **Permissions:** `chmod`, `chown`

### Documentation Format

When documenting commands, use this format:
```
utilize el comando [command]
encontre [result]
```

## Repository Evolution

### Growth Pattern

As the user progresses through Bandit levels, the README.md will grow with:
- LEVEL 1
- LEVEL 2
- LEVEL 3
- ... (up to Level 34)

### Future Enhancements (Suggestions)

Consider suggesting (in Spanish):
- Table of contents for quick navigation
- Summary of key learnings per level
- Index of commands learned
- Difficulty ratings for each level
- Time spent or attempts noted

## Technical Details

### Git Configuration
- **Remote:** origin
- **Current Branch:** claude/claude-md-minbdda0edw23c92-01KDTr49FFSTnAXCWZJXfrkw
- **Status:** Clean working directory

### File Encoding
- Use UTF-8 encoding for Spanish characters
- Line endings: LF (Unix-style)

## Questions to Ask User

When uncertain, ask:
1. "¿En qué nivel de Bandit estás trabajando?" (What Bandit level are you working on?)
2. "¿Quieres que agregue documentación para un nuevo nivel?" (Want me to add documentation for a new level?)
3. "¿Necesitas ayuda entendiendo algún comando?" (Need help understanding any command?)
4. "¿Quieres mejorar la estructura del README?" (Want to improve the README structure?)

## References

- **Bandit Wargame:** https://overthewire.org/wargames/bandit/
- **OverTheWire:** https://overthewire.org/
- **Repository Purpose:** Educational security and Linux learning

---

**Last Updated:** 2025-12-01
**Repository Analysis Date:** 2025-12-01
**Current Progress:** Level 1 documented
