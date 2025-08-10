# Collaborative Research & Planning System

Transform Claude Code into your personal research buddy and planning partner for production-level coding projects. Instead of generating complex PRPs that are hard to follow, this system collaborates with you to understand requirements, research solutions, and create human-friendly implementation plans.

> **From**: "Here's a 20-page academic document with every possible detail"  
> **To**: "Let's research this together, discuss options, and create a plan you can actually follow"

## 🚀 Quick Start

```bash
# 1. Set up your project
git clone [your-repo-url]
cd YourProject

# 2. Create your feature request (now much simpler!)
# Edit INITIAL.md with what you want to build

# 3. Start collaborative planning
# In Claude Code, run:
/generate-prp INITIAL.md

# 4. Engage in collaborative discussion
# Claude will research, ask questions, and brainstorm with you

# 5. Get your human-friendly implementation plan
# Follow the step-by-step guide, using Claude/LLMs for individual coding tasks
```

## 🎯 How This System Works

### 1. Simple Request Creation
Create an `INITIAL.md` file with your request - much simpler than before:

```markdown
## What I Want to Build
Add Apple App Store subscriptions to my MAUI app

## My Project Context
Project Location: C:\MyApp\
Technology Stack: .NET 9 MAUI
My Experience Level: Intermediate with MAUI, beginner with in-app purchases

## Key Files to Reference
- MainPage.xaml.cs - Current message limit logic
- UserSession.cs - Session management patterns

## Requirements & Constraints
Must Have: Two subscription tiers, work on both iOS and Android
Can't Break: Existing user session and message counting
Timeline: Next 2 weeks
```

### 2. Collaborative Research & Discussion
Claude becomes your research buddy:

- **Researches** official documentation and current best practices
- **Presents findings** in plain English with options
- **Asks intelligent questions** based on research: "I found 3 approaches: A, B, C. Based on your existing code, I think B works best because..."
- **Discusses trade-offs** and gets your input on preferences
- **Adapts the conversation** - simple tasks get quick clarification, complex projects get extended brainstorming

### 3. Human-Friendly Implementation Plan
After discussion, you get a plan that's actually easy to follow:

```markdown
## What We're Building
[Clear explanation of the agreed approach]

## Phase 1: Foundation Setup (2-3 hours)
1. Install required packages
   Ask Claude to help: "Generate the package.json updates for these specific packages"
   ✅ Verification: Project builds without errors

2. Set up basic configuration
   Ask Claude to help: "Write the config code following my existing patterns in UserSession.cs"
   ✅ Verification: Configuration loads properly
```

## 🔄 The New Workflow

### Research-First Approach
- Claude researches current best practices and ecosystem state
- Identifies deprecated approaches and modern alternatives
- Finds platform-specific requirements (like Google Play Billing Library 7.0+)
- Curates 3-5 essential resources (not 20+)

### Intelligent Discussion
- **Simple tasks**: "Quick question about your preference for X vs Y..."
- **Medium complexity**: "Let's discuss a few options I found..."
- **Complex projects**: Extended collaborative planning session

### Actionable Planning
- Step-by-step guides YOU can follow
- Clear verification criteria for each step
- Integration points for LLM coding assistance
- Realistic time estimates based on your experience level

## 📊 What's Different From Before

| Old Approach | New Collaborative Approach |
|-------------|---------------------------|
| Dense 20-page academic PRP | Conversational plan you can actually follow |
| Information dump without context | Curated resources with explanation of relevance |
| Generic solutions | Solutions tailored to your project and experience |
| No discussion or clarification | Intelligent back-and-forth based on research |
| Hard to know where to start | Clear phases with verification checkpoints |
| LLM-oriented instructions | Human-oriented with LLM integration points |

## 🎪 Example Interaction Flow

**You**: "Help me add subscription payments to my MAUI app"

**Claude**: *researches App Store requirements, Google Play Billing Library updates, MAUI integration options*

**Claude**: "I've researched the current landscape for MAUI in-app purchases. There have been major changes in 2025 - Google requires Billing Library 7.0+ now and the old Plugin.InAppBilling is deprecated. I found 3 viable approaches:
1. RevenueCat (easiest, community-maintained MAUI wrapper)
2. Native platform integration (more work, full control)
3. Hybrid approach (RevenueCat + custom for advanced features)

Based on your existing code patterns and intermediate MAUI experience, I'm leaning toward approach 1 with a fallback plan. What's your timeline and how important is having full control vs getting it working quickly?"

**You**: "I need it working in 2 weeks, so let's go with the easier approach"

**Claude**: *researches RevenueCat MAUI implementation, App Store setup requirements*

**Claude**: "Perfect. Let me research the specific RevenueCat setup for MAUI... *[continues discussion and research]* ...Alright, here's our plan: [generates human-friendly implementation guide]"

## 📁 System Structure

```
YourProject/
├── .claude/                          # Claude Code support
│   ├── commands/
│   │   └── generate-prp.md          # Interactive research & planning command
│   └── settings.local.json          # Permissions
├── PRPs/
│   ├── templates/
│   │   └── human_friendly_prp.md    # Human-friendly PRP template
│   └── [feature-name]-plan.md       # Your generated implementation plans
├── CLAUDE.md                        # Research buddy instructions
├── INITIAL.md                       # Your feature request (simplified)
└── README.md                        # This file
```

## 🛠️ Customization

### Adapt to Your Communication Style
Edit `CLAUDE.md` to adjust:
- How much discussion you prefer for different types of tasks
- Your preferred explanation style (more technical vs more conversational)
- Specific technologies or patterns you want prioritized

### Project-Specific Patterns
The system learns your existing code patterns and follows them unless there's a compelling reason to modernize.

## ✅ Success Metrics

You'll know this is working when:
- [ ] The planning discussion feels natural and helpful
- [ ] You understand the approach and feel confident about implementation
- [ ] The generated plan is easy to follow step-by-step
- [ ] You know exactly when and how to ask LLMs for coding help
- [ ] Implementation goes smoothly without major surprises

## 🔗 Resources

- [Claude Code Documentation](https://docs.anthropic.com/en/docs/claude-code)
- [Context Engineering Best Practices](https://www.anthropic.com/news/context-engineering)

---

**The Goal**: Turn Claude Code into your ideal coding research buddy - someone who does thorough research, asks smart questions, understands your project context, and creates plans you can actually follow.