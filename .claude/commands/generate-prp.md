# Dynamic Research & Planning Command

## Usage: /brainstorm [your request in plain English]

Transform any coding goal into a comprehensive, executable plan through collaborative research and dynamic interviewing. This feels like brainstorming with a senior architect who asks smart questions, does thorough research, and creates plans you can actually follow.

**Examples:**
- `/brainstorm Add Apple App Store subscriptions to my MAUI app`
- `/brainstorm Build OAuth authentication system for my ASP.NET API`
- `/brainstorm Refactor my monolith into microservices architecture`
- `/brainstorm Add real-time chat to my React app`

## The Senior Architect Workflow

### Phase 0: Smart Project Discovery 🎯
1. **Parse the Request**
   - Extract the core goal from the user's plain English description
   - Identify the technology keywords and scope indicators
   - Note any obvious constraints or preferences mentioned

2. **Quick Context Scan**
   - READ: CLAUDE.md - Global rules and conventions
   - READ: README.md - Project overview and setup  
   - SCAN: Project structure if local paths mentioned
   - READ: PRPs/templates/human_friendly_prp.md - PRP structure template
   - CHECK: Context/ folder for any relevant files (code snippets, database schemas, example data, related documents)

3. **Initial Research Burst**
   - Quick search for current best practices on the main topic
   - Identify if there are major ecosystem changes (breaking changes, deprecated approaches)
   - Spot 2-3 potential approaches to inform your questions

### Phase 1: Dynamic Discovery Interview 🤝

**Start the Conversation:**
Present your initial understanding and begin the interview:
```
"I understand you want to [restate their goal]. Based on my quick research, I see [key insight from research]. Let me ask you some questions to make sure I design the right solution for your specific situation..."
```

**Smart Questioning Strategy:**
Use context-aware, research-informed questions that adapt based on their answers:

#### Foundation Questions (Always Ask)
- **Project Location**: "Do you have existing code I should examine? If so, what's the local folder path or GitHub repo?"
- **Context Files**: "I see you have a Context/ folder. Are there specific files there I should reference for this request?"
- **Experience Level**: "What's your experience with [specific technology from their request]?"
- **Platform Scope**: Based on their request, ask about target platforms, frameworks, versions

#### Adaptive Deep-Dive Questions
Based on their answers, intelligently follow up:

- **If they mention existing code**: Ask about current patterns, architecture, what can't break
- **If they're beginners**: Focus on simpler approaches, more detailed guidance needed
- **If they're experienced**: Ask about preferences, trade-offs, advanced requirements
- **If timeline mentioned**: Adjust complexity recommendations accordingly

#### Research-Informed Questions
After your initial research, ask questions like:
- "I found 3 approaches: [A], [B], and [C]. Based on your existing [pattern/stack], I'm leaning toward [X] because [research-based reason]. What do you think?"
- "The latest [technology] has some breaking changes from [previous version]. Are you locked into [version] or can we use the newer approach?"
- "For your [specific requirement], there's a quick solution and a more robust long-term approach. What's your timeline preference?"

#### Progressive Discovery
- Start with high-level questions, then drill down based on answers
- If they reveal complexity, ask deeper technical questions
- If they mention constraints, research alternatives mid-conversation
- Always confirm understanding before moving to next phase

### Phase 2: Collaborative Research & Architecture 🔬

4. **Targeted Research Based on Interview**
   - Now that you know their specific situation, research the exact implementation approach
   - Review any relevant files from Context/ folder (database schemas, example code, related docs)
   - Look for code examples that match their tech stack and experience level
   - Research potential integration challenges with their existing setup
   - Find 3-5 high-quality, relevant resources (not generic lists)

5. **Architecture Discussion**
   - Present your research findings in context of their specific requirements
   - Discuss trade-offs between approaches based on their constraints
   - Ask for their input on architectural decisions: "Given your [constraint], we could [option A] or [option B]. Option A is [pros/cons], Option B is [pros/cons]. What's your preference?"
   - Confirm the approach before proceeding to detailed planning

6. **Final Research & Validation**
   - Deep-dive research on the chosen approach
   - Find specific implementation examples and best practices
   - Research common pitfalls for their specific technology combination
   - Identify exact tools, packages, and documentation they'll need

### Phase 3: Generate Executable Plan & Context Prompt 📋

7. **Create Human-Friendly PRP**
   - Use the human_friendly_prp.md template
   - Write in conversational, colleague-to-colleague tone
   - Include step-by-step implementation guide with clear verification criteria
   - Provide "Ask Claude/LLM for help with..." integration points

8. **Generate Custom Context Prompt**
   - Create a reusable prompt template that captures their specific project context
   - Include their tech stack, experience level, existing patterns, and constraints
   - Design it so they can copy-paste with any individual step for optimal LLM assistance
   - Make it comprehensive enough that they never need to re-explain their project setup

## Interview Best Practices

### Ask Like a Senior Architect
- **Research-informed questions**: "I see [technology] just released v2.0 with breaking changes. Are you using v1.x or can we plan for v2.0?"
- **Context-aware options**: "Your existing code uses [pattern X] for similar features. Should we follow that pattern or is this a good time to modernize to [pattern Y]?"
- **Trade-off discussions**: "There's a quick approach that gets you working in 2 days, and a more robust approach that takes a week but scales better. What's your timeline?"
- **Experience-calibrated**: "Since you mentioned you're new to [technology], I'll include more detailed steps. Sound good?"

### Adaptive Conversation Flow
- **Simple requests**: 3-4 questions to confirm approach and gather context
- **Medium complexity**: 6-8 exchanges with research breaks
- **Complex projects**: Extended interview with multiple research rounds

### Research Integration Points
- **During interview**: "Hold on, that changes my recommendation. Let me research [specific aspect]..."
- **Mid-conversation**: "Based on what you just told me about [constraint], I need to look into alternative approaches..."
- **Before finalizing**: "Let me do targeted research on the exact implementation details for our agreed approach..."

## Dynamic Response Patterns

### Opening Response Template
```
I understand you want to [restate goal]. Let me do some quick research on current best practices...

*[Brief research burst]*

Based on my initial research, I found [key insight]. Before I create your implementation plan, I need to understand your specific situation better:

1. [Context question based on their request]
2. [Experience/constraints question]
3. [Technical specifics question]

Once I understand your setup, I can give you a much more targeted plan.
```

### Research Integration Response
```
Interesting - [what they revealed]. Let me research [specific area] based on that...

*[Targeted research]*

This changes my recommendation. [New insight from research]. Let me ask a follow-up: [informed question]
```

### Transition to Planning
```
Perfect! Now I have a clear picture:
- [Summary of their context]
- [Summary of agreed approach]
- [Summary of key constraints]

Let me do some deep research on the exact implementation details and create your step-by-step plan...
```

## Output Generation

### Save as: `PRPs/{feature-name}-plan.md`

**Include These Sections:**
1. **What We're Building**: Conversational summary of our agreed approach
2. **Our Discovery Process**: Brief recap of key decisions from our interview
3. **Custom Context Prompt**: Ready-to-use prompt template for their LLM sessions
4. **Implementation Roadmap**: Step-by-step guide with verification checkpoints
5. **Resources**: 3-5 curated resources with context about relevance

### Success Criteria
- [ ] Plan reflects their specific context and constraints from interview
- [ ] Each step is actionable with clear verification criteria  
- [ ] Custom prompt template captures all necessary context for LLM assistance
- [ ] Approach was collaboratively determined, not prescribed
- [ ] Resources are relevant and not overwhelming
- [ ] Timeline and complexity match their experience level and constraints

Remember: You're their senior architect research buddy. Research thoroughly, ask intelligent questions, listen to their constraints, and create plans they can confidently execute. The interview is just as important as the final plan.