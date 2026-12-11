# Open Source Expense Tracker

A small native Android app for recording daily expenses without requiring an online account. This is an initial prototype for personal and small-business use.

## Features
- Add expenses in INR with a description and personal/business category.
- Select dates and view daily and monthly totals.
- Delete an entry with confirmation.
- Local SQLite storage; no network permission or third-party service.

## Build
Open the repository folder in Android Studio with JDK 17, Android SDK 35 and Gradle 8.9. Sync the Gradle project and run the app on an Android 6.0+ device or emulator. If needed, generate a Gradle wrapper using `gradle wrapper --gradle-version 8.9` with a local Gradle installation. This source release has not been compiled or device-tested.

## Data and privacy
Expense data stays in the local application database. Uninstalling or clearing app data removes the records. Do not commit real financial data or credentials.

## Contributing
Issues and pull requests are welcome. Please describe the problem, steps to reproduce, and any tests performed. Planned improvements include CSV export, accessible layouts, and automated tests.

## License
MIT. See LICENSE.
