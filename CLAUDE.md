# Claude AI Instructions

A simple guide to customizing Claude's behavior via instruction files for code generation and development assistance.

## Overview

This project provides a way to enhance and tailor Claude AI's code generation by adding custom instruction files to your projects. These instruction files help Claude understand your project's conventions, coding standards, and domain-specific requirements.

- [4D development instructions](4d.instructions.md)

## What Are Instruction Files?

Instruction files are markdown documents (`.instructions.md` or `.md`) that contain guidelines, best practices, and rules for Claude to follow when generating or reviewing code. They can include:

- Language-specific syntax rules and conventions
- Framework or library usage patterns
- Project-specific coding standards
- Error handling approaches
- Testing requirements
- Naming conventions

## Using Instructions with Claude

### Option 1: Claude Code (CLI)

When using Claude Code, you can:

1. **Project-level instructions**: Place instruction files in your project root or in a dedicated directory
2. **Reference in conversations**: Claude Code will automatically have access to files in your working directory
3. **Explicit file references**: You can ask Claude to read specific instruction files by mentioning them in your prompts

Example prompts:
- "Please read the 4d.instructions.md file and help me write a new method following those guidelines"
- "Generate a User class following the conventions in 4d.instructions.md"
- "Review my code against the standards in 4d.instructions.md"

### Option 2: Claude Projects (Web/Desktop)

1. Create a new Project in Claude
2. Add your instruction files as Project Knowledge:
   - Upload the `.instructions.md` files directly
   - Or copy and paste the instructions into the Project's custom instructions
3. Claude will reference these instructions throughout all conversations in that project

### Option 3: Custom Instructions (Global)

For instructions you want Claude to follow across all conversations:

1. Access Claude's settings
2. Navigate to Custom Instructions
3. Add your general development preferences and guidelines
4. Claude will apply these to all conversations

## Best Practices for Instruction Files

### Structure Your Instructions Clearly

Use markdown headers, bullet points, and code examples:

```markdown
## Core Principles
- **ALWAYS** use proper syntax
- **PREFER** explicit type declarations
- **FOLLOW** naming conventions

## Examples
```language
// Good example
code here
```
```

### Be Specific and Actionable

Instead of:
- "Write good code"

Write:
- "**ALWAYS** declare variables with explicit types"
- "**USE** PascalCase for method names"
- "**INCLUDE** error handling with Try/Catch blocks"

### Include Code Examples

Show both good and bad examples:

```markdown
// ✅ GOOD - Explicit declaration
var $userName: Text
$userName = "John Doe"

// ❌ AVOID - No declaration
$userName = "John Doe"
```

### Use Frontmatter for Metadata (Optional)

You can include metadata at the top of your instruction files:

```markdown
---
applyTo: '**/*.4dm'
language: 4D
version: 20
---
```

## Organization Strategies

### Single Project

```
my-project/
├── .claude/
│   └── instructions.md          # Project-wide instructions
├── docs/
│   ├── 4d.instructions.md       # Language-specific
│   └── testing.instructions.md  # Testing guidelines
└── src/
```

### Multiple Projects

Create a central repository (like this one) with reusable instruction files:

```
instructions/
├── 4d.instructions.md
├── javascript.instructions.md
├── python.instructions.md
└── testing.instructions.md
```

Reference them in your Claude Projects as needed.

## Example Usage Workflows

### Starting a New Feature

1. Open your project in Claude Code
2. Reference your instruction files: "I need to create a new User authentication class. Please follow the patterns in 4d.instructions.md"
3. Claude will generate code following your established conventions

### Code Review

1. Paste your code into Claude
2. Ask: "Review this code against the standards in 4d.instructions.md"
3. Claude will provide feedback based on your documented conventions

### Team Onboarding

1. Add your team's instruction files to a Claude Project
2. Share the Project with team members
3. Everyone gets consistent code generation following the same standards

## Tips for Effective Instructions

1. **Keep them updated**: As your conventions evolve, update your instruction files
2. **Be consistent**: Use similar formatting and language across all instruction files
3. **Prioritize clarity**: Use **bold** for important keywords like ALWAYS, NEVER, PREFER
4. **Include rationale**: Explain *why* a convention exists when it's not obvious
5. **Test them**: Try generating code with your instructions and refine as needed

## Advantages Over Comments

While code comments are valuable, instruction files offer:

- **Project-wide scope**: Apply to all code generation, not just specific files
- **Centralized documentation**: One place for all conventions and standards
- **Language-agnostic**: Describe patterns that apply across multiple languages
- **Context-rich**: Include examples, rationale, and detailed explanations
- **Reusable**: Share across projects and team members

## Combining with Other Claude Features

### Claude Projects + Instructions

Create domain-specific projects with tailored instruction sets:
- Frontend project with React/TypeScript instructions
- Backend project with API design guidelines
- 4D project with 4D-specific conventions (like this repository)

### Claude Code + Git

1. Version control your instruction files
2. Share them via Git repositories
3. Keep instructions synchronized across your team

## Requirements

- Access to Claude AI (via claude.ai, Claude Code, or API)
- Instruction files in markdown format
- (Optional) Claude Projects for persistent instruction sets

## License

[MIT](LICENSE)

---

Enhance your development workflow by guiding Claude with your own instructions!
