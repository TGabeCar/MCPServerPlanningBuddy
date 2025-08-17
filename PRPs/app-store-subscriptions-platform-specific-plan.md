# App Store Subscription Implementation - Platform-Specific RevenueCat (.NET 9)

*Generated after researching .NET 9 compatibility issues and collaborative discussion*

## What We're Building

We're keeping your RevenueCat setup from Phase 1 but switching from the problematic Kebechet wrapper to platform-specific RevenueCat implementations. This gives you the most reliable .NET 9 solution while preserving all your store configuration work. You'll have iOS testing ready this weekend with LLM assistance.

## Our Research Findings

**The Bottom Line**: Platform-specific RevenueCat implementation is the most reliable path for .NET 9 MAUI in 2025.

**Current Landscape**: The Kebechet wrapper has known .NET 9 compatibility issues with dependency conflicts, but RevenueCat's native SDKs work perfectly with MAUI platform-specific code.

**Why This Approach**: 
- Preserves all your Phase 1 RevenueCat and store setup work
- Most reliable and maintainable for production .NET 9 apps
- No third-party dependency conflicts or waiting for wrapper updates
- Full control over RevenueCat integration and future updates

## Essential Resources

### 📖 RevenueCat Documentation
- **[RevenueCat iOS SDK Installation](https://www.revenuecat.com/docs/getting-started/installation/ios)**: Official iOS SDK setup and configuration
- **[RevenueCat Android SDK Installation](https://www.revenuecat.com/docs/getting-started/installation/android)**: Official Android SDK integration guide
- **[RevenueCat SDK Configuration](https://www.revenuecat.com/docs/getting-started/configuring-sdk)**: Platform configuration and API key setup
- **[RevenueCat Webhooks Guide](https://www.revenuecat.com/docs/integrations/webhooks)**: Backend sync documentation (unchanged from Phase 1)

### 🔧 .NET MAUI Platform-Specific Implementation
- **[MAUI Platform-Specific Dependency Injection](https://www.coherentsolutions.com/insights/3-ways-to-inject-platform-specific-dependencies-in-net-maui-projects)**: Three approaches for platform-specific services
- **[MAUI Dependency Injection Official Docs](https://learn.microsoft.com/en-us/dotnet/maui/fundamentals/dependency-injection?view=net-maui-9.0)**: Microsoft's official DI guidance
- **[Platform Code in MAUI with DI](https://msicc.net/invoke-platform-code-in-a-maui-app-using-the-built-in-dependency-injection/)**: Practical implementation examples

### 📱 Native SDK Resources
- **[RevenueCat iOS SDK Reference](https://sdk.revenuecat.com/ios/index.html)**: Complete iOS API documentation
- **[RevenueCat Android SDK Reference](https://sdk.revenuecat.com/android/index.html)**: Complete Android API documentation
- **[StoreKit 2 Framework](https://developer.apple.com/documentation/storekit)**: Apple's latest in-app purchase API
- **[Google Play Billing Library 8.0](https://developer.android.com/google/play/billing)**: Android billing implementation

### ⚠️ Platform-Specific Gotchas
- **iOS Simulator Limitations**: Can't test actual purchases on simulator - need physical device or TestFlight
- **Android SDK Binding**: Requires specific NuGet packages for Google Play Billing Library
- **Threading Considerations**: RevenueCat callbacks need main thread dispatching in MAUI
- **Dependency Injection Scope**: Platform services must be registered in MauiProgram.cs
- **Package Restoration**: Some platform-specific packages require conditional compilation directives

## Architecture Overview

Your platform-specific integration will look like this:

```
Current Project Structure (Keep Everything From Phase 1):
├── RevenueCat Dashboard Setup ✅ (Phase 1 complete)
├── App Store Connect Products ✅ (Phase 1 complete)  
├── Google Play Console Products ✅ (Phase 1 complete)
└── New Implementation:
    ├── Interfaces/ISubscriptionService.cs (shared contract)
    ├── Platforms/iOS/SubscriptionService.cs (iOS RevenueCat)
    ├── Platforms/Android/SubscriptionService.cs (Android RevenueCat)
    └── MauiProgram.cs (register platform services)

Integration Points:
- ISubscriptionService injected into your existing Subscription.xaml.cs
- Your existing SQLHelper.cs and UserSession.cs work unchanged
- Your Azure Function webhook handler works unchanged
```

## Implementation Roadmap

### Phase 2A: Platform Interface & iOS Implementation (4-6 hours - Priority for Weekend Testing)
**Goal**: iOS subscription purchases working and testable on device
**Time Estimate**: One evening + weekend morning

1. **Create shared subscription interface**
   - Create `Interfaces/ISubscriptionService.cs` with your subscription methods
   - Define customer info, purchase, and restore operations
   - *Ask Claude to help*: Generate the interface based on your current Subscription.xaml.cs needs

2. **Set up iOS platform-specific implementation**
   - Add iOS RevenueCat SDK NuGet package
   - Create `Platforms/iOS/SubscriptionService.cs` implementing ISubscriptionService
   - Configure RevenueCat with your existing API key from Phase 1
   - *Ask Claude to help*: Write the iOS RevenueCat implementation following MAUI platform patterns

3. **Register iOS service in dependency injection**
   - Update `MauiProgram.cs` to register iOS service
   - Add conditional compilation for iOS platform
   - *Ask Claude to help*: Set up the dependency injection configuration

**✅ Verification**: Can inject ISubscriptionService and call RevenueCat methods on iOS

### Phase 2B: Update UI to Use Platform Service (2-3 hours)
**Goal**: Your existing subscription UI works with the new service
**Time Estimate**: One evening

4. **Refactor Subscription.xaml.cs**
   - Inject ISubscriptionService instead of mock calls
   - Replace mock purchase buttons with real service calls
   - Keep all your existing UI and user experience
   - *Ask Claude to help*: Refactor your subscription page to use dependency injection

5. **Test iOS subscription flow**
   - Deploy to iOS device or TestFlight
   - Test purchase flow with sandbox accounts
   - Verify subscription status checking works
   - *Ask Claude to help*: Create iOS testing checklist and debug any issues

**✅ Verification**: Can successfully purchase test subscriptions on iOS device

### Phase 2C: Android Implementation (3-4 hours)
**Goal**: Android subscriptions work identically to iOS
**Time Estimate**: One evening after iOS is working

6. **Implement Android platform service**
   - Add Android RevenueCat SDK NuGet packages  
   - Create `Platforms/Android/SubscriptionService.cs` with identical interface
   - Configure Google Play Billing Library integration
   - *Ask Claude to help*: Write Android RevenueCat implementation matching iOS patterns

7. **Register Android service and test**
   - Add Android service registration to MauiProgram.cs
   - Test on Android device with Google Play Console test accounts
   - Verify both platforms work identically
   - *Ask Claude to help*: Ensure cross-platform behavior consistency

**✅ Verification**: Subscriptions work on both iOS and Android with identical experience

### Phase 3: Backend Integration (Unchanged from Original Plan)
**Goal**: Your Azure Function webhook handler continues working
**Time Estimate**: Should work unchanged, 1 hour verification

8. **Verify webhook integration still works**
   - Test subscription changes trigger your existing Azure Function
   - Verify SQLHelper.cs updates work correctly
   - Test UserSession.cs subscription logic continues working
   - *Ask Claude to help*: Debug any webhook integration issues

**✅ Verification**: Subscription status syncs automatically between app and backend

## Quick Reference

### Commands You'll Need
```bash
# Add iOS RevenueCat SDK
dotnet add package RevenueCat.iOS

# Add Android RevenueCat SDK  
dotnet add package RevenueCat.Android
dotnet add package Xamarin.Google.Android.Play.Billing

# Test iOS on device
dotnet build -f net9.0-ios
```

### Key Files You'll Be Working With
- `Interfaces/ISubscriptionService.cs`: Shared contract for both platforms
- `Platforms/iOS/SubscriptionService.cs`: iOS RevenueCat implementation
- `Platforms/Android/SubscriptionService.cs`: Android RevenueCat implementation  
- `MauiProgram.cs`: Platform service registration
- `Subscription.xaml.cs`: Update to use injected service (keep existing UI)

### Integration Checklist
- [ ] ISubscriptionService works identically on both platforms
- [ ] Your existing UserSession.UserID links to RevenueCat customer ID
- [ ] Purchase restoration works for existing users
- [ ] Your Azure Function webhook handler continues working unchanged

## LLM Prompt Template for Each Step

When working on any step, use this template to get the best LLM assistance:

```
CONTEXT: I'm implementing RevenueCat subscriptions in my .NET 9 MAUI app using platform-specific code instead of wrappers due to compatibility issues. I've already completed Phase 1 (RevenueCat dashboard, App Store Connect, Google Play Console setup).

CURRENT STEP: [Paste the specific step you're working on]

MY PROJECT SETUP:
- .NET 9 MAUI app called "I'm That Kid AI"  
- Existing files: Subscription.xaml.cs (current UI), UserSession.cs (subscription logic), SQLHelper.cs (database methods)
- RevenueCat project already configured with API keys from Phase 1
- Three subscription tiers: Monthly ($4.99), Yearly ($49.99), Family ($9.99/month)
- Target: Working subscriptions on iOS this weekend, Android next week

WHAT I NEED:
[Describe exactly what code/implementation you need for this step]

REQUIREMENTS:
- Follow .NET 9 MAUI best practices
- Use dependency injection patterns  
- Maintain existing user experience and UI
- Ensure platform-specific implementation works reliably
- Include error handling and edge cases
- Provide clear verification steps to test the implementation

EXISTING CODE TO REFERENCE:
[Paste relevant code sections from your current files if needed]
```

## Common Issues & Solutions

**If you run into**: iOS build errors with RevenueCat SDK
**Solution**: Ensure you're using the latest iOS SDK version and Xcode 16.1+
**Ask Claude**: "Help me debug iOS RevenueCat SDK build errors with my current setup"

**If you run into**: Dependency injection not working for platform services
**Solution**: Check MauiProgram.cs registration and ensure conditional compilation is correct
**Ask Claude**: "Help me debug MAUI platform-specific dependency injection registration"

**If you run into**: Android Google Play Billing Library conflicts
**Solution**: Use explicit package versions to resolve dependency conflicts
**Ask Claude**: "Help me resolve Android billing library dependency conflicts in .NET 9 MAUI"

## Next Steps After Implementation

**iOS Testing This Weekend**: Deploy to device/TestFlight, test sandbox purchases
**Android Testing Next Week**: Deploy to Google Play Console Closed Testing
**Production Deployment**: Your existing store submission process from Phase 1 remains unchanged

---

*This plan preserves all your Phase 1 work while solving the .NET 9 compatibility issues. The platform-specific approach ensures reliability and gives you full control over your subscription implementation.*