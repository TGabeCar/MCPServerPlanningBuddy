# LLM Coding Assistant Prompt for RevenueCat Platform-Specific Implementation

You are helping implement RevenueCat subscriptions in a .NET 9 MAUI app using platform-specific code instead of third-party wrappers due to compatibility issues.

## PROJECT CONTEXT

**App**: "I'm That Kid AI" - .NET 9 MAUI app
**Goal**: Add RevenueCat subscriptions with platform-specific implementation (iOS priority, Android next)
**Current Status**: Phase 1 complete (RevenueCat dashboard, App Store Connect, Google Play Console configured)

**Subscription Tiers**:
- Monthly Premium: $4.99/month (Product ID: `monthly_premium_499`)
- Yearly Premium: $49.99/year (Product ID: `yearly_premium_4999`) 
- Family Plan: $9.99/month (Product ID: `family_premium_999`)

## ARCHITECTURE APPROACH

Using platform-specific implementation with shared interface:
```
├── Interfaces/ISubscriptionService.cs (shared contract)
├── Platforms/iOS/SubscriptionService.cs (iOS RevenueCat SDK)
├── Platforms/Android/SubscriptionService.cs (Android RevenueCat SDK)
├── MauiProgram.cs (register platform services)
└── Subscription.xaml.cs (inject ISubscriptionService)
```

## REQUIREMENTS

**Integration**: Must work with existing UserSession.cs, SQLHelper.cs, and Subscription.xaml.cs without breaking current functionality

**Code Quality**: 
- .NET 9 MAUI best practices
- Async/await patterns
- Proper error handling
- Platform-specific conditional compilation
- Dependency injection registration

**RevenueCat Integration**:
- Link RevenueCat customer ID to existing UserSession.UserID
- Handle purchase, restore, and status checking
- Ensure main thread callbacks for UI updates
- Include network error handling

## PROVIDE

Write complete, production-ready code with:
- All necessary files and classes
- Clear setup instructions  
- Error handling for common scenarios
- Integration instructions with existing code
- Simple verification steps to test it works

Use any provided resource links to ensure current API patterns and best practices.

---

## HOW TO USE

Copy this prompt + add:
1. **CURRENT STEP**: [Paste step from implementation guide]
2. **RESOURCES**: [Paste relevant documentation links]  
3. **EXISTING CODE**: [Paste current files mentioned in step]
4. **REQUEST**: [Specific implementation needed]