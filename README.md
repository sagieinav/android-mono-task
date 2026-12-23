<p align="center">
  <a href="https://github.com/sagieinav/android-mono-task">
    <img alt="MonoTask — One task at a time" src="docs/media/cover.png" width="100%">
  </a>
</p>

<p align="center">
  <b>A gamified task management app for Android that focuses on eliminating task paralysis and enhancing task completion.</b>
</p>

<p align="center">
  <a href="https://github.com/sagieinav/android-mono-task/issues">Report Bug</a>
  •
  <a href="https://github.com/sagieinav/android-mono-task/issues">Request Feature</a>
  •
  <a href="#5-demonstration">View Demo</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat&logo=kotlin&logoColor=white" alt="Kotlin" />
  <img src="https://img.shields.io/badge/Android-3DDC84?style=flat&logo=android&logoColor=white" alt="Android" />
  <img src="https://img.shields.io/badge/Jetpack%20Compose-4285F4?style=flat&logo=jetpackcompose&logoColor=white" alt="Jetpack Compose" />
  <img src="https://img.shields.io/badge/Firebase-DD2C00?style=flat&logo=firebase&logoColor=white" alt="Firebase" />
  <img src="https://img.shields.io/badge/License-MIT-blue.svg" alt="License" />
</p>

<!-- Screenshots -->
<p align="center">
  <img alt="Focus Ace — One task at a time" src="docs/media/slide-01-focus.png" width="215" />
  <img alt="Swipe to Act — Complete or snooze in one flick" src="docs/media/slide-02-swipe.png" width="215" />
  <img alt="Kanban Flow — Sort and filter your way" src="docs/media/slide-03-kanban.png" width="215" />
  <img alt="Statistics — Measure your momentum" src="docs/media/slide-04-stats.png" width="215" />
  <img alt="Records &amp; Badges — Every milestone, rewarded" src="docs/media/slide-05-badges.png" width="215" />
  <img alt="Friends — Stay accountable, together" src="docs/media/slide-06-friends.png" width="215" />
  <img alt="Quick Capture — Capture tasks in seconds" src="docs/media/slide-07-quick-capture.png" width="215" />
  <img alt="Customization — Tailored to how you work" src="docs/media/slide-08-customization.png" width="215" />
</p>


## About The Project

Developed as a final project for the 'UI Development' course at Afeka College of Engineering, as part of my Computer Science BSc.

MonoTask rewards focus. The idea is simple: stop multitasking, lock in on one task, complete it, and earn XP. Users level up as they complete tasks, build streaks, and unlock achievements. 


<!-- KEY FEATURES -->
## Key Features

- **Focus**: Work through tasks one at a time. Each completion awards XP based on task priority and snooze count.
- **Kanban Board**: View and organize all tasks in an accessible kanban view, with sorting and archive support.
- **Hyperfocus:** An optional toggle that locks access to the kanban board, for those who wanna maximize their focus.
- **Gamification**: XP, levels, streaks, and achievements to make productivity feel rewarding.
- **Statistics**: Activity heatmap, bar and line charts, and trend indicators for tracking your output over time.
- **Social Layer**: Add friends and follow their progress and activity.
- **Daily Brief**: A summary screen that shows your task load and completion status for the day.
- **Custom Design System**: A dedicated `:designsystem` module with reusable Compose components, and a consistent visual language across all screens.

<!-- TECH STACK -->
## Tech Stack

- **Language:** [Kotlin](https://kotlinlang.org/)
- **UI Framework:** [Jetpack Compose](https://developer.android.com/jetpack/compose) with Material 3
- **Dependency Injection:** [Hilt](https://developer.android.com/training/dependency-injection/hilt-android)
- **Backend:** [Firebase](https://firebase.google.com/) (Firestore & Authentication)
- **Navigation:** [Compose Navigation](https://developer.android.com/jetpack/compose/navigation)
- **Asynchronous Programming:** [Coroutines](https://kotlinlang.org/docs/coroutines-overview.html) & [Flow](https://kotlinlang.org/docs/flow.html)
- **Local Storage:** [DataStore Preferences](https://developer.android.com/topic/libraries/architecture/datastore)
- **Testing:** [JUnit 5](https://junit.org/junit5/), [Turbine](https://github.com/cashapp/turbine), [AssertK](https://github.com/willowtreeapps/assertk)

<!-- ARCHITECTURE -->
## Architecture

The project follows Clean Architecture for the overall file structure of the project, and an optimized MVVM with Contract pattern as the app architecture.

The project is split into two Gradle modules. The `:app` module contains all screens, ViewModels, repositories, and business logic. The `:designsystem` module is a standalone library with all reusable UI components and the app theme.

Each screen follows the **Contract pattern**: three files per feature (`*Screen.kt`, `*ViewModel.kt`, `*Contract.kt`) with typed State, Event, and Effect classes. Every ViewModel extends `BaseViewModel<S, E, Ef>`, which enforces this structure.

```
android-mono-task/
├── app/                         # Main application module
│   └── src/main/java/dev/sagi/monotask/
│       ├── data/                # Data layer
│       │   ├── model/           # Data models: Task, User, Workspace, etc.
│       │   └── repository/      # Firebase Firestore repository implementations
│       ├── di/                  # Hilt dependency injection modules
│       ├── domain/              # Business logic layer
│       │   ├── repository/      # Repository interfaces (injected by ViewModels)
│       │   ├── service/         # Domain services: XpEngine, TaskSelector
│       │   └── usecase/         # Use cases: CompleteTaskUseCase, SnoozeTaskUseCase
│       ├── ui/                  # Presentation layer
│       │   ├── auth/            # Login and authentication flow
│       │   ├── brief/           # Daily brief screen
│       │   ├── common/          # BaseViewModel and shared screen components
│       │   ├── focus/           # Focus screen
│       │   ├── kanban/          # Kanban board screen
│       │   ├── onboarding/      # First launch onboarding
│       │   ├── profile/         # User profile screen
│       │   ├── settings/        # Settings screen
│       │   ├── shell/           # App's UI shell: main scaffold, top and bottom bars
│       └── └── statistics/      # Statistics and charts screen
└── designsystem/                # Shared design system module
    └── src/main/java/dev/sagi/monotask/designsystem/
        ├── animation/           # Shared transitions, gestures, nav animations
        ├── components/          # Reusable Compose components
	    ├── gesture/             # Swipe gestures
        └── theme/               # Color, typography, shape, custom tokens
```

<!-- DEMONSTRATION -->
## Demonstration

<!-- DEMO_VIDEO_URL -->

> Demo video coming soon.

<!-- GETTING STARTED -->
## Getting Started

### Install the App (Easy)

Download the latest APK from the [Releases](https://github.com/sagieinav/android-mono-task/releases) page and install it on any Android device running API 26+.

> **Note:** You may need to allow installation from unknown sources in your device settings.

### Build from Source

For developers who want to import and run the project locally.

**Prerequisites**
- **Android Studio**: Ladybug or newer (https://developer.android.com/studio)
- **Kotlin**: 2.x
- **Min SDK**: 26 (Android 8.0)

**Steps**

1. Clone the repo
```
git clone https://github.com/sagieinav/android-mono-task.git
```

2. Open the project in Android Studio

3. Set up Firebase
	- Create a Firebase project at https://console.firebase.google.com
	- Enable Authentication (Google sign-in) and Firestore
	- Download `google-services.json` and place it in the `app/` folder

4. Run on an emulator or physical device (API 26+)

<!-- USAGE -->
## Usage

**How to Use MonoTask:**

1. **Sign up or log in** with a Google account
2. **Create a workspace** and add your tasks with a title, priority, and optional details
3. **Start focusing**: the app picks your next task based on priority
4. **Complete the task** to earn XP and build your streak
5. **Check your stats** on the Statistics screen to review your productivity over time
6. **Invite friends** and follow each other's progress and activity


<!-- ROADMAP -->
## Roadmap

- [ ] Full onboarding flow for new users
- [ ] Drag & Drop in the kanban screen
- [ ] Sound effects
- [ ] Task filtering
- [ ] Offline support with local cache


<!-- LEARNING SOURCES -->
## Learning Sources
I've developed this app with Jetpack Compose, following all structural patterns that go with it.
As this was the first time I was exposed to Compose, I had to learn its fundamentals by myself, as well as learning lots of things on-the-fly.

For the fundamentals, I've watched the YouTube videos of Google's official course: [Jetpack Compose for Android Developers](https://developer.android.com/courses/jetpack-compose/course).

For enriching my knowledge further, I watched some YouTube videos of the excellent [Philipp Lackner](https://www.youtube.com/@PhilippLackner), along with learning from documentation, hands-on practice, and active conversation with LLM.


<!-- ASSETS AND CREDITS -->
## Assets and Credits

- **[Haze](https://github.com/chrisbanes/haze)** by Chris Banes: blur and glassmorphism effects used in the UI
- **[datetime-wheel-picker](https://github.com/darkokoa/datetime-wheel-picker)** by darkokoa: wheel-style date and time picker for task scheduling
- **[AwesomeUI](https://github.com/ArcaDone/AwesomeUI)** by Danilo Arcadipane: baseline of the statistics components
- **[Notion Club](https://www.figma.com/community/file/1146080946962518693)** by Zafar Ismatullaev: illustrations, used for empty states.
- **[Firebase](https://firebase.google.com)**: authentication (Google sign-in) and Firestore real-time database


<!-- CONTRIBUTORS -->
## Contributors

<div align="center">
  <a href="https://github.com/sagieinav/android-mono-task/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=sagieinav/android-mono-task" alt="contrib.rocks image" />
  </a>
  </br>
  Sagi Einav
</div>


## License

Distributed under the MIT License. See `LICENSE` for more information.
