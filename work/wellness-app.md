# Children's digital wellness app: case study

> Separate iOS and Android experiences for parents, children and coaches, with secure sign-in, subscriptions and an automated path to TestFlight and Google Play.

- **Role:** Mobile Lead · Toptal client
- **Period:** Jul – Aug 2026
- **Team:** 8 people across backend, QA, DevOps and mobile
- **Stack:** Expo, React Native, TypeScript, RevenueCat, GitHub Actions, EAS

## The problem

A US Toptal client needed a children's digital wellness app for iOS and Android that served three different people: parents, children and coaches. Each needed their own experience.

Sign-in had to be secure in an app used by children, paid features had to sit behind subscriptions, and an 8-person team working in parallel needed releases to reach TestFlight and Google Play without anyone building them by hand.

## What was built

- Led mobile development in an 8-person team, working alongside backend, QA and DevOps.
- Separate experiences for parents, children and coaches, in Expo React Native and TypeScript.
- Secure sign-in with one-time passcodes, Sign in with Apple and Sign in with Google.
- In-app subscriptions with RevenueCat, with paid features gated by entitlement.
- The release pipeline: linting, type checks, tests and builds run automatically, and builds are submitted to TestFlight and Google Play through GitHub Actions and EAS.

## Key decisions

### Gate features by entitlement

Instead of: Checking for specific store products in the app.

RevenueCat entitlements describe what a user can access, whichever product they bought. The app asks one question, whether the user has the entitlement, so the subscription products can change without touching every paid screen.

### Automate the release path

Instead of: Building and uploading releases by hand.

With eight people shipping in parallel, every change runs the same lint, type-check, test and build steps in GitHub Actions, and EAS submits the builds to TestFlight and Google Play. Releases don't depend on one person's machine.

## Results

Delivered separate experiences for parents, children and coaches on iOS and Android, with secure sign-in, entitlement-gated subscriptions, and a release pipeline that runs every change through the same checks before it is submitted to TestFlight and Google Play.