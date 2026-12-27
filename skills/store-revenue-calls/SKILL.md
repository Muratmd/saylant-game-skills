---
name: store-revenue-calls
description: Make release and monetization decisions for a mobile game, mainly on Google Play. Covers closed testing, production access, store listing, content rating, data safety, in-app products, regional pricing, AdMob, consent forms, rewarded and interstitial ads, updates and pre-registration. Use whenever someone is about to publish, asks why ads do not show, sets prices, adds purchases, or asks if a game is ready to launch.
---

# Store and revenue calls

Publishing, prices and declarations are the owner's decisions. Prepare them, explain them, and act only on a clear yes.

## Answer in this shape

1. **Verdict:** ready, not ready, or ready for a test track.
2. **Blockers** first, then items that can wait.
3. **Who does each step.** Identity, bank, tax, passwords and legal terms stay with the owner.
4. **What to check live** afterwards.

Store rules change. Confirm deadlines, tester counts and policy wording in the console or official help before relying on them.

## Order that worked

1. Create the app entry, upload keys and privacy page.
2. Upload a build to internal testing. Some product setup only opens after a build with billing exists.
3. Create products, then test purchases with licence testers.
4. Fill in the declarations from what the code and SDKs really do.
5. Start the closed test early. New personal accounts must meet a tester count over a continuous period, often the longest wait in a launch. Check the current rule in the console.
6. Apply for production, release, then link the store page in AdMob.

Approval of a test track does not start the clock. Testers must opt in, so check the count the next day.

In the production application, describe only testing and changes that happened. Remove template claims that are not true.

## Mistakes to avoid

| Situation | Do | Avoid |
|---|---|---|
| A review is running | Batch further edits | Sending small changes that restart it |
| Entering prices | Check the local decimal separator and reread the saved price | Typing 0.99 where a comma is expected: it can become 99 |
| Updating listings by API | Read the entry, change it, write everything back | Sending text alone. It erased our video links |
| Store video | Real, readable gameplay | A feature the player cannot reach |
| Chance mini-games | Prefer skill, and check gambling policy and rating first | Adding a wager game casually. We removed ours |
| Release build | Confirm live ad IDs are on | Tapping your own live ads. Register test devices |

## Revenue

- **Fix retention before monetization.** If players do not come back, more offers will not fix it.
- Rewarded video is the gentlest start: continue once, double a reward, skip a wait. State the reward and grant it reliably.
- Keep ads and offers out of the tutorial and first match.
- After making interstitials more frequent, watch session length and retention, and be ready to undo it.
- Permanent products need a restore path. Consumables must be granted once and then confirmed.
- Use regional price tiers. Converted dollar prices are too high in many countries.
- On-device receipt checks stop simple fraud only. Valuable balances need a server.

## Ads that never appear in the first session

The telling pattern is "no form and no ads on a fresh install, fine after a restart". Check for a circular wait in the consent flow. We found it in two Unity games:

- `MobileAds.Initialize` normally creates the object that carries callbacks back to Unity.
- The game delays `MobileAds.Initialize` until consent is known.
- So the consent answer has nothing to carry it, and the first session waits forever.

The fix is to create that object first:

```csharp
MobileAds.RaiseAdEventsOnUnityMainThread = true;
GoogleMobileAds.Common.MobileAdsEventExecutor.Initialize(); // before asking for consent
ConsentInformation.Update(new ConsentRequestParameters(), err =>
{
    if (err != null) { StartAds(); return; }
    ConsentForm.LoadAndShowConsentFormIfRequired(formErr => StartAds());
});
// StartAds(): return unless ConsentInformation.CanRequestAds(), then MobileAds.Initialize, then load.
```

`MobileAdsEventExecutor` is in the plugin's `Common` namespace and may change, so confirm it exists in the installed version. We confirmed the fix on an emulator in one game. In the other it was written but not yet tested when these notes were made. Log each callback: if the `Update` callback never logs on a fresh install, this is very likely the cause.

Test on a clean install, with the consent debug region set to Europe, and confirm that privacy options can be reopened from settings. Other causes include an app not yet linked to its store page, an account under review, or simply no fill.

## Release

- Go from internal to closed to production, with a staged rollout when offered.
- Raise a forced or suggested update version only after the new build is live everywhere.
- Test an update over the old version, not only a clean install.
- Offer an account and data deletion route if the game stores user data online.
- Keep signing keys and service credentials outside the repository and backed up. Losing access to them stalled one of our releases.
