# TestFlight build for your own iPhone (fork)

`.github/workflows/testflight.yml` builds NOOPiOS under your own Apple Developer account and uploads
it to TestFlight. Unlike the sideload ipa, this build has the real HealthKit entitlement, so it can
write to Apple Health. The upload is marked internal-only, so it needs no Beta App Review. It is for
your own devices, which fits the PolyForm Noncommercial license. Don't submit it to the App Store.

## What you need

- A paid Apple Developer Program membership.
- A GitHub fork of this repository with Actions enabled.

## One-time setup

1. **Choose a bundle-id prefix** you control, for example `com.yourname`. The app's id becomes
   `<prefix>.noop`, and the widget, watch app and complication ids are derived from it.
2. **Register the app id.** In developer.apple.com > Certificates, IDs & Profiles > Identifiers, add
   an App ID `<prefix>.noop` with the capabilities **HealthKit** and **App Groups**. The workflow
   registers the other three ids and the App Group `group.<prefix>.noop.staging` on its first run.
3. **Create the app record.** In App Store Connect > Apps > New App: platform iOS, any unique name
   (for example "NOOP (yourname)"), bundle id `<prefix>.noop`, any SKU.
4. **Create an API key.** In App Store Connect > Users and Access > Integrations > App Store Connect
   API > Team Keys, generate a key with the **Admin** role. Admin is needed because Xcode creates the
   signing certificates and profiles itself. Download the `.p8` file (you can download it only once)
   and note the Key ID and the Issuer ID.
5. **Add the settings to the fork** (Settings > Secrets and variables > Actions):
   - Variable `BUNDLE_ID_PREFIX`: your prefix.
   - Secret `APPLE_TEAM_ID`: your 10-character team id (developer.apple.com > Membership details).
   - Secret `ASC_KEY_ID`: the Key ID.
   - Secret `ASC_ISSUER_ID`: the Issuer ID.
   - Secret `ASC_PRIVATE_KEY`: the full text of the `.p8` file, including the BEGIN and END lines.

## Each build

1. Actions > **TestFlight (fork)** > Run workflow (pick the branch to build).
2. When it finishes, wait about 5 to 30 minutes for App Store Connect to process the build.
3. In App Store Connect > your app > TestFlight, add yourself to an **internal** testing group once.
   Later builds reach that group automatically.
4. Install **TestFlight** from the App Store on your iPhone, accept the invite and install NOOP.
5. In NOOP's Apple Health settings, grant write access (Sleep at minimum). The app should report
   HealthKit as authorized, not "entitlement missing".

TestFlight builds expire after 90 days, so run the workflow again before then.

## If it fails

- **"No profiles for '<prefix>.noop' were found" or a capability error:** check that step 2's App ID
  exists with HealthKit and App Groups, and that the API key has the Admin role.
- **"No suitable application records were found":** the App Store Connect app record from step 3 is
  missing, or its bundle id doesn't match `<prefix>.noop`.
- **Certificate limit reached:** revoke old CI-created certificates in Certificates, IDs & Profiles.
- **Build sits at "Missing Compliance":** the workflow sets `ITSAppUsesNonExemptEncryption = NO`. If it
  still asks, answer that the app uses only exempt encryption.
