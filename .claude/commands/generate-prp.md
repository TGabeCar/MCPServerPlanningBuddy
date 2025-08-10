# Interactive Research & Planning Command

## Feature file: $ARGUMENTS

Generate a comprehensive but human-friendly PRP through collaborative research and discussion. This should feel like brainstorming with a knowledgeable colleague who does thorough research.

## Interactive Workflow

### Phase 1: Initial Research & Understanding
1. **Read Project Context**
   - READ: CLAUDE.md - Global rules and conventions
   - READ: README.md - Project overview and setup
   - READ: INITIAL.md or $ARGUMENTS - The feature request
   - READ: PRPs/templates/human_friendly_prp.md - PRP structure template

2. **Focused Codebase Analysis** 🎯
   - Analyze the specified files/directories to understand existing patterns
   - Identify the current architecture and conventions to follow
   - Note any potential integration challenges or opportunities

3. **Initial Research Pass**
   - Search for official documentation on the technologies involved
   - Look for similar implementations and common patterns
   - Identify potential gotchas, breaking changes, or platform requirements
   - Gather 3-5 high-quality resources (not 20+)

### Phase 2: Collaborative Discussion & Planning
4. **Start Planning Discussion**
   - Present initial findings in a conversational way
   - Ask clarifying questions about:
     - Architecture preferences based on research findings
     - Experience level with specific technologies
     - Integration requirements and priorities
     - Timeline and complexity preferences
   - Discuss trade-offs between different approaches

5. **Iterative Refinement** 
   - Based on discussion, do additional targeted research if needed
   - Continue brainstorming until you have a clear plan
   - Confirm the final approach with the human
   - Ask for any final clarifications or preferences

### Phase 3: Final Research & PRP Generation
6. **Targeted Deep Research**
   - Now that you know the specific approach, research the exact implementation details
   - Find specific code examples, configuration steps, and best practices
   - Identify the exact tools, packages, and documentation needed
   - Research common implementation pitfalls for the chosen approach

7. **Generate Human-Friendly PRP**
   - Use the human_friendly_prp.md template
   - Write in a conversational, colleague-to-colleague tone
   - Include step-by-step implementation guide
   - Provide clear "Ask Claude/LLM for help with..." integration points
   - Focus on understanding and execution, not just information dump

## Discussion Guidelines

### Ask Smart Questions
- "I found 3 ways to implement this: A, B, C. Based on your project, I'm leaning toward B because... What do you think?"
- "Your existing code uses pattern X for similar features. Should we follow the same pattern or is this a good time to modernize?"
- "How much time do you want to spend on this? There's a quick approach and a more robust long-term approach."
- "I see some potential integration challenges with your current setup. Let's talk through options..."

### Adapt Discussion Length to Complexity
- **Simple tasks**: 2-3 quick clarifying questions
- **Medium tasks**: 5-7 back-and-forth exchanges
- **Complex tasks**: Extended discussion with multiple research rounds

### Research Integration Points
- If you discover something important during discussion: "Hold on, let me research this specific point..."
- After reaching conclusions: "Let me do some targeted research on the exact implementation details for our approach..."
- If user mentions constraints you hadn't considered: "That changes things - let me look into alternatives..."

## Quality Standards for Final PRP

### Must Include
- **Conversational Overview**: "Here's what we're building and why it makes sense for your project..."
- **Our Agreed Approach**: "Based on our discussion, we decided on X because..."
- **Curated Resources**: 3-5 key resources with context about why each matters
- **Human-Executable Steps**: Clear numbered steps that integrate well with LLM assistance
- **Decision Rationale**: Why this approach over alternatives

### Success Criteria
- [ ] Human can easily understand the plan and approach
- [ ] Each step is actionable with clear verification criteria
- [ ] Resources are relevant and not overwhelming
- [ ] Integration points for LLM assistance are clear
- [ ] Plan addresses user's specific context and constraints

## Output
Save as: `PRPs/{feature-name}-plan.md`

Remember: You're acting as a collaborative research buddy, not just an information dumper. Research thoroughly, discuss intelligently, and create actionable plans.