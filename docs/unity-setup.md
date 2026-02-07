# Unity Setup Guide (MathQuest MVP)

## Unity Version
- **Unity LTS** (2022.3 or newer).
- Template: **2D (URP optional)**.

## Project Structure
```
Assets/
  Scenes/
    Boot.unity
    MainMenu.unity
    LessonCounting.unity
    LessonAddition.unity
  Scripts/
    Core/
      GameState.cs
      ProgressTracker.cs
    Lessons/
      CountingLessonController.cs
      AdditionLessonController.cs
    UI/
      XPBarView.cs
      StreakView.cs
      BadgePopup.cs
  Prefabs/
    UI/
    Lesson/
  Art/
  Audio/
```

## Scene Responsibilities
- **Boot**: Initializes game state, loads progress.
- **MainMenu**: Shows lessons, XP, streak, badges.
- **LessonCounting**: Counting flow.
- **LessonAddition**: Addition flow.

## Minimal Data Model
- `GameState`
  - `int xp`
  - `int streak`
  - `List<string> badges`
  - `Dictionary<string, bool> lessonCompletion`

## Accessibility Defaults
- Minimum tap size: **48px**.
- High-contrast palette.
- Option toggle: **No time pressure**.
- Audio on by default.

## Implementation Checklist
- [ ] Create scenes and wire navigation.
- [ ] Build XP + streak HUD.
- [ ] Implement counting lesson flow.
- [ ] Implement addition lesson flow.
- [ ] Add completion screen with rewards.
- [ ] Save progress (PlayerPrefs or JSON).
