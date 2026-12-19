# StretchQuest

Gamified stretching app: guided stretch sessions, points and rewards, and Game Center leaderboards.

Built in a team at the Apple Developer Academy (UCB).

## Architecture
- **Core** module (framework) with the business rules as use cases: start a session, next stretch, end a session, user attributes
- Repository protocols with Core Data and in-memory implementations
- App layer in UIKit with **Coordinators + MVVM**
- **Unit tests** for the Core and **integration tests** for the session flow

## Stack
Swift · UIKit · SwiftUI (onboarding) · Core Data · GameKit · UserNotifications · AVKit · XCTest
