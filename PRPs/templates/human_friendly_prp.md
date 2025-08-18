# {Feature Name} - Implementation Plan

*Generated through collaborative discovery and research*

## What We're Building

[Conversational explanation of the feature/project in plain English, based on our discovery conversation. Include why this specific approach makes sense for their situation, constraints, and experience level.]

## Our Discovery Journey

**Your Request**: [Original request in their words]

**Key Insights from Our Conversation**: 
- [Important constraint or preference they mentioned]
- [Their experience level with relevant technologies]
- [Existing patterns we need to follow/modernize]
- [Timeline and complexity preferences]

**Why This Approach**: [Based on our discussion and research, explain why we chose this specific path over alternatives, referencing their specific context]

## Essential Resources

[3-5 curated resources with context about why each matters for their specific implementation]

### 📖 Primary Documentation
- **[Resource Title](URL)**: [Why this specific documentation matters for your implementation and experience level]

### 🔧 Key Tools/Packages
- **Package Name (v1.2.3)**: [What it does, why you need this specific version, and how it fits your tech stack]

### 💡 Implementation Examples
- **[Example/Tutorial](URL)**: [What pattern or approach this demonstrates that matches your existing code style]

### ⚠️ Important Gotchas
- **[Issue/Consideration]**: [Why this matters for your specific setup and how to avoid problems]

## Architecture Overview

[Simple explanation of how this will fit into their existing project structure, referencing specific files/patterns they mentioned]

```
Your Current Project Structure:
├── [their existing important files]
└── [what we're adding and where]

Integration Points:
- [How this connects to their existing systems]
- [What existing patterns we're following from their codebase]
- [Any modernization opportunities we discussed]
```

## Custom Context Prompt for LLM Assistance

When working on individual steps, copy and paste this prompt along with the specific step you're working on to get the best results from any coding LLM:

```
You are helping implement [Feature Name] for a [Technology Stack] project.

IMPORTANT CONTEXT:
- Tech Stack: [Their specific versions and frameworks]
- Developer Experience: [Their experience level with relevant technologies]
- Existing Patterns: [Key patterns from their codebase to follow]
- Project Constraints: [Important constraints from our conversation]
- Current Architecture: [Brief description of their existing setup]

APPROACH WE'RE FOLLOWING:
[Summary of the approach we agreed on and why]

INTEGRATION REQUIREMENTS:
- Follow existing patterns in [specific files they mentioned]
- Ensure compatibility with [their existing systems]
- [Any other specific requirements from our conversation]

CODING PREFERENCES:
- [Their coding style preferences]
- [Testing requirements]
- [Any specific conventions to follow]

Please help me with: [PASTE THE SPECIFIC STEP HERE]

Make sure your solution:
1. Follows the existing patterns in my codebase
2. Is appropriate for my experience level
3. Includes clear comments explaining key concepts
4. Provides verification steps to confirm it's working
```

## Implementation Roadmap

### Phase 1: Foundation Setup
**Goal**: [What you'll have accomplished after this phase]
**Time Estimate**: [Rough timeframe based on their experience level]

1. **Set up project structure**
   - Create folders: `[specific folders based on their existing structure]`
   - Install packages: `[specific commands for their tech stack]`
   - *Ask Claude to help*: Use the custom prompt above + "Generate the initial project structure and package installation commands"

2. **Configure basic setup**
   - Add configuration to `[specific file from their project]`
   - Update `[existing file]` to include `[specific changes that follow their patterns]`
   - *Ask Claude to help*: Use the custom prompt above + "Write the configuration code following my existing patterns"

**✅ Verification**: [How to know this phase is complete - specific to their setup]

### Phase 2: Core Implementation
**Goal**: [What you'll have accomplished after this phase]
**Time Estimate**: [Rough timeframe]

3. **Implement main functionality**
   - Create `[specific files/classes based on their naming conventions]`
   - Follow the pattern from their existing `[reference file they mentioned]`
   - *Ask Claude to help*: Use the custom prompt above + "Write the main business logic for [specific functionality]"

4. **Add integration points**
   - Update `[existing file from their project]` to integrate with new functionality
   - Test integration with `[their existing system]`
   - *Ask Claude to help*: Use the custom prompt above + "Write the integration code that connects to my existing [system]"

**✅ Verification**: [How to know this phase is complete - specific tests they can run]

### Phase 3: Testing & Polish
**Goal**: [What you'll have accomplished after this phase]
**Time Estimate**: [Rough timeframe]

5. **Add comprehensive testing**
   - Create test files following their existing test patterns in `[their test directory]`
   - Test both happy path and error scenarios relevant to their use case
   - *Ask Claude to help*: Use the custom prompt above + "Generate unit tests following my existing test patterns"

6. **Final integration and deployment prep**
   - Update documentation following their existing format
   - Test end-to-end functionality in their environment
   - *Ask Claude to help*: Use the custom prompt above + "Create deployment configuration for my [specific environment]"

**✅ Verification**: [How to know everything is working in their specific setup]

## Quick Reference

### Commands You'll Need
```bash
# [Specific commands for their tech stack and environment]
```

### Key Files You'll Be Working With
- `[file path from their project]`: [What you'll do with this file]
- `[file path from their project]`: [What you'll do with this file]

### Integration Checklist
- [ ] [Specific integration point from their existing system]
- [ ] [Another integration requirement we discussed]
- [ ] [Final verification step specific to their setup]

## Common Issues & Solutions

**If you run into**: [Likely problem specific to their tech stack]
**Solution**: [How to fix it based on their setup]
**Ask Claude**: Use custom prompt above + "Help me debug [specific error], here's my current code..."

**If you run into**: [Another likely problem based on their constraints]
**Solution**: [How to fix it]

## Next Steps After Implementation

[What to do once this is complete - testing, deployment, future enhancements, etc. - specific to their project and goals]

---

*This plan was created through collaborative discovery and research. The custom context prompt above captures your specific project context for optimal LLM assistance. If you need to modify the approach or run into unexpected issues, feel free to start a new planning session.*