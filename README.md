# Quick Chat

![Quick Chat logo](./assets/quick-chat-feature-graphic.png)

> Chat with any number without adding it to your contacts.

Have you ever wanted to chat with someone but didn't want to add them as a contact?
Quick Chat is here for the rescue!

Type (or paste) the number you want to chat with and let the magic happen 🙂.

## Screenshots

![Quick Chat screenshot](./assets/screenshots/quick-chat-screenshot-1.png)

![Quick Chat screenshot](./assets/screenshots/quick-chat-screenshot-2.png)

## Links

- Android: <https://play.google.com/store/apps/details?id=com.wilmarques.quick_chat>
- PWA: <https://wil.marques.dev/quick-chat/>

## Android deployment

When Release Please creates a release, Pages waits for both release builds to
succeed. Once Pages deploys, the workflow saves the matching signed Android
bundle on Google Play’s **Internal testing** track. To submit it, open
**Play Console → Quick Chat → Publishing overview**, check the pending changes,
and select **Send changes for review**. If Play fails, use **Re-run
failed jobs** on that workflow run to retry with the signed artifact.
Pull requests and ordinary pushes only build and test.
The APK and AAB remain available as the `android-release` workflow artifact.
For release builds, both platforms check out the source SHA reported by Release Please,
so the uploaded bundle is built from the release tag's exact commit. If Release
Please omits that SHA, the release build fails instead of using the triggering
commit. Pull requests and non-release pushes keep the default event checkout.

### One-time setup

1. In [Google Play Console](https://play.google.com/console/), prepare the existing
   `com.wilmarques.quick_chat` app for releases: complete required declarations,
   configure Play App Signing and the internal testing tester list. The upload
   keystore below must match the app's registered upload certificate.
2. Follow Google's [API access setup](https://developers.google.com/android-publisher/getting_started):
   enable the Google Play Android Developer API in a Google Cloud project, create
   a service account, and invite its email in Play Console's **Users and permissions**.
   Restrict its access to this app, with **View app information (read-only)** and
   **Release apps to testing tracks** permissions; production release permission
   is not needed.
3. Enable the [IAM Service Account Credentials API](https://console.cloud.google.com/apis/library/iamcredentials.googleapis.com)
   and grant the service account **Service Account Token Creator** on itself,
   as required by [Google's authentication action](https://github.com/google-github-actions/auth#inputs-service-account-key-json)
   to mint an access token. On the service account's **Keys** tab, select
   **Add key → Create new key → JSON** and download the file. If a release
   fails during authentication with `SERVICE_DISABLED`, open the activation
   link in the job log, enable the named API in that project, allow a few
   minutes for activation, and re-run the failed job using the existing key.
4. Add these [repository Actions secrets](https://github.com/wilmarques/quick-chat/settings/secrets/actions):

   | Secret | Value |
   | --- | --- |
   | `ANDROID_KEYSTORE_BASE64` | Base64-encoded upload keystore |
   | `ANDROID_KEYSTORE_PASSWORD` | Upload keystore password |
   | `ANDROID_KEY_ALIAS` | Upload key alias |
   | `ANDROID_KEY_PASSWORD` | Upload key password |
   | `GOOGLE_PLAY_SERVICE_ACCOUNT_JSON` | Service account JSON key (preferably minified) |

   Keep the signing secrets at repository scope: the build job does not use an
   environment. The Google Play JSON secret can instead be scoped to the
   `google-play` [environment](https://github.com/wilmarques/quick-chat/settings/environments).
   Restrict that environment to `main` and add approval rules if desired.
   Never commit the keystore or service account key.
5. Ensure the next Release Please-managed `pubspec.yaml` build number exceeds
   every version code already uploaded to Play. Do not override or manually bump
   versions in this workflow; reconcile any existing Play version history before
   the first automated release.

Before uploading, publishing compares the local AAB SHA-256 with bundles already
in the new Play edit. If the same bundle is already completed on the `internal`
track, the workflow reports the existing track configuration and skips upload, track update, and
commit. If its bundle exists but is not completed on that track, the workflow
reuses its version code to update and commit the internal release without
reuploading. It uploads only when no matching bundle exists. This makes a rerun
safe if a prior commit succeeded but its response was lost; API mutations are
not automatically retried. The workflow does not promote to production. Missing
credentials or Play API errors fail the workflow with the API response body where available. If
Play reports changes already in review, wait for or resolve that review before
retrying; the workflow does not cancel reviews or fall back to an unpublished
draft. Google Play review and processing may still delay availability to testers.
