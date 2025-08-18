# Senior Architect Research & Planning System

Transform Claude Code into your personal senior architect and planning partner for production-level coding projects. Instead of filling out forms or generating overwhelming documentation, this system collaborates with you like an experienced architect - asking intelligent questions, researching solutions, and creating human-friendly implementation plans.

> **From**: "Fill out this form, then get a 20-page academic document"  
> **To**: "Just tell me what you want to build, and let's figure out the best approach together"

## 🚀 Quick Start

```bash
# 1. Set up your project
git clone [your-repo-url]
cd YourProject

# 2. Just describe what you want to build!
# In Claude Code, run:
/brainstorm Add Apple App Store subscriptions to my MAUI app
/brainstorm Build OAuth authentication for my ASP.NET API
/brainstorm Refactor my React app to use TypeScript

# 3. Engage in collaborative discovery
# Claude will research, ask intelligent questions, and brainstorm with you

# 4. Get your personalized implementation plan
# Follow the step-by-step guide with custom context prompts for LLM assistance
```

## 🎯 How This System Works

### 1. Natural Request Creation
Just describe what you want to build in plain English:

```bash
/brainstorm "Add real-time notifications to my React app"
/brainstorm "Build a REST API with clean architecture"
/brainstorm "Add payment processing to my e-commerce site"
```

No forms to fill out, no templates to complete - just natural conversation.

### 2. Senior Architect Discovery Process
Claude becomes your senior architect research buddy:

- **Does upfront research** on current best practices and ecosystem changes
- **Asks intelligent, research-informed questions**: "I see [technology] just released v2.0 with breaking changes. Are you using v1.x or can we upgrade?"
- **Adapts questioning based on your answers**: Simple projects get quick clarification, complex ones get extended discovery
- **Researches mid-conversation** when your answers reveal new requirements
- **Presents options with trade-offs**: "There's a quick approach and a robust long-term approach. What's your timeline?"

### 3. Collaborative Planning & Custom Context
After understanding your specific situation, you get:

```markdown
## Implementation Roadmap
[Step-by-step plan tailored to your experience level and constraints]

## Custom Context Prompt for LLM Assistance
[Ready-to-use prompt that captures your project context, so you never have to re-explain your setup]

When working on individual steps, copy this prompt + the specific step 
to get optimal results from any coding LLM.
```

## 🔄 The Senior Architect Workflow

### Dynamic Discovery Approach
- **Claude researches** current ecosystem state and best practices first
- **Asks context-aware questions** based on research findings and your specific request
- **Adapts conversation length** - simple tasks get quick clarification, complex projects get extended brainstorming
- **Researches dynamically** when your answers reveal new constraints or opportunities

### Intelligent Questioning Examples
- **Research-Informed**: "I found 3 approaches for MAUI subscriptions. RevenueCat looks best for your setup because [research reason]. Thoughts?"
- **Context-Aware**: "Your existing code uses pattern X for similar features. Should we follow that or modernize to pattern Y?"
- **Experience-Calibrated**: "What's your experience with OAuth? This affects how detailed our implementation steps should be."
- **Trade-Off Focused**: "There's a 2-day quick solution and a 1-week robust solution. What's your preference?"

### Personalized Planning
- Step-by-step guides YOU can follow (not just LLM instructions)
- **Custom context prompts** that capture your specific project setup
- Clear verification criteria for each step
- Realistic time estimates based on your experience level
- Integration points for LLM coding assistance

## 📊 What's Different From Traditional Approaches

| Traditional Approach | Senior Architect Approach |
|---------------------|---------------------------|
| Fill out detailed forms upfront | Natural conversation that adapts |
| Generic solutions for everyone | Solutions tailored to your specific context |
| Static templates with predefined questions | Dynamic questioning based on research |
| Information dump without context | Curated insights with explanation of relevance |
| LLM-oriented technical instructions | Human-oriented plans with LLM integration points |
| No discussion or trade-off analysis | Collaborative decision-making process |

## 🎪 Example Interaction Flow

**You**: `/brainstorm Add subscriptions to my MAUI app`

**Claude**: 
*researches MAUI subscription options, App Store requirements, recent ecosystem changes*
*checks Context/ folder for any relevant files*

"I understand you want to add subscriptions to your MAUI app. I've researched the current landscape - there have been major changes in 2025 with Google requiring Billing Library 7.0+ and several packages being deprecated.

I also see you have some files in your Context/ folder. Are any of those relevant to this subscription feature?

Before I recommend an approach, I need to understand your specific situation:

1. Do you have existing code I should examine? (local folder path)
2. What's your experience level with in-app purchases?
3. Do you need iOS-only, Android-only, or both platforms?
4. Any existing user management or subscription logic I should know about?

Based on my research, I'm leaning toward RevenueCat for your situation, but let me understand your constraints first..."

**You**: *answers questions about your specific project*

**Claude**: 
*continues dynamic questioning and research based on your answers*

"Perfect! Based on our conversation, here's what we'll build... *[generates personalized plan with custom context prompt]*"

## 📁 System Architecture

```
YourProject/
├── .claude/                          # Claude Code configuration
│   ├── commands/
│   │   └── generate-prp.md          # Dynamic discovery & planning command
│   └── settings.local.json          # Research permissions
├── Context/                          # Additional context files for requests
│   ├── database_schema.sql          # Database structure
│   ├── example_data.json            # Sample data
│   ├── code_snippets.cs             # Relevant code examples
│   └── requirements_doc.md          # Related documentation
├── PRPs/
│   ├── templates/
│   │   └── human_friendly_prp.md    # Human-oriented PRP template
│   └── [feature-name]-plan.md       # Your personalized implementation plans
├── CLAUDE.md                        # Senior architect instructions
├── README.md                        # This file
└── [INITIAL.md]                     # (Deprecated - no longer needed)
```

## 🛠️ Customization Options

### Adapt to Your Communication Style
Edit `CLAUDE.md` to adjust:
- How much discovery conversation you prefer for different project types
- Your preferred explanation style (more technical vs more conversational)
- Specific technologies or architectural patterns you want prioritized

### Project-Specific Intelligence
The system automatically:
- Learns your existing code patterns and follows them
- Adapts questioning based on your experience level
- Researches your specific technology stack requirements
- Creates custom context prompts for your project setup

## ✅ Success Metrics

You'll know this is working when:
- [ ] The discovery conversation feels natural and insightful
- [ ] Claude asks questions you hadn't thought of but should have
- [ ] You understand the approach and feel confident about implementation
- [ ] The plan is easy to follow with clear next steps
- [ ] The custom context prompt eliminates re-explaining your project to LLMs
- [ ] Implementation goes smoothly without major surprises

## 🔧 Advanced Features

### Research-Driven Questioning
- Claude researches before asking questions, making them more intelligent and relevant
- Mid-conversation research when your answers reveal new requirements
- Validation research to confirm chosen approaches work with your constraints

### Dynamic Conversation Flow
- **Simple requests**: 3-4 targeted questions
- **Medium complexity**: Extended discovery with research breaks
- **Complex projects**: Multi-round collaborative architecture sessions

### Custom Context Generation
Every plan includes a reusable prompt template that captures:
- Your specific tech stack and versions
- Experience level and coding preferences
- Existing code patterns and constraints
- The approach you collaboratively decided on

## 🔗 Resources

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Context Engineering Best Practices](https://blog.langchain.com/context-engineering-for-agents/)
- [Anthropic Prompt Engineering Guide](https://docs.anthropic.com/en/docs/build-with-claude/prompt-engineering/overview)

---

**The Goal**: Turn Claude Code into your ideal senior architect research buddy - someone who asks smart questions, does thorough research, understands your specific context, and creates plans you can confidently execute step-by-step.