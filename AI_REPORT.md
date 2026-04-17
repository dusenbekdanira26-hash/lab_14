# AI_REPORT — Lab 14

**Student Name:** ____________________  
**Date:** 17.04.2026  
**Tool Used:** Claude (Anthropic)

---

## Prompts Used

1. "Жасап бер Lab 14 толық React Native проект — task1 FlatList contacts screen, task2 Registration form with keyboard avoiding, типтермен, mock data-мен, README-мен"

---

## How the Code Was Verified

- Carefully reviewed each generated file against the lab rubric requirements line by line
- Confirmed `getItemLayout`, `useCallback`, `windowSize`, `maxToRenderPerBatch`, `removeClippedSubviews` are all present (Lab 14.1 performance rubric)
- Confirmed `KeyboardAvoidingView` uses `Platform.OS` check for `ios`/`android` behavior (Lab 14.2 keyboard rubric)
- Confirmed `keyboardType="email-address"`, `autoCapitalize="none"`, `secureTextEntry={true}` are present (Lab 14.2 input configuration rubric)
- Confirmed regex validation updates state on every keystroke without blocking re-renders
- Confirmed `ListEmptyComponent` was added (not in original spec but improves UX)
- Added `elevation: 6` to button styles for Android shadow support (original only had iOS shadow props)
- Added `keyboardShouldPersistTaps="handled"` to ScrollView to prevent keyboard dismissing when tapping the submit button on Android

## What Was Modified from AI Output

- Added Kazakh names to `mockData.ts` instead of generic "User Number N" names — makes the UI look more realistic for ALMAU context
- Added `ErrorState` TypeScript interface in `RegistrationScreen.tsx` for cleaner type safety
- Extracted `validatePassword` as a separate helper function for readability

## What I Learned

- `getItemLayout` eliminates async measurement in FlatList — items with fixed height can have their scroll positions calculated as `offset = height × index`
- `behavior="padding"` vs `behavior="height"` for `KeyboardAvoidingView` depends on platform because iOS and Android handle the software keyboard differently at the OS level
- `useCallback` on `renderItem` is critical for FlatList performance — without it, every parent state change forces a full list re-render
