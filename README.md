# Kill The Cockroach

A quick tap game for Apple Watch, made for children's watches. Tap the cockroach 5 to 7 times
(the target changes each round) before the 10-second timer runs out.

Privacy policy: https://syntheastudio.com/kill-the-cockroach/privacy.html

## Platform

watchOS 11.6 or later. Watch-only app, no iPhone companion.

## Features

- A cockroach that jumps to a new spot on the screen, with 15 looks and random backgrounds.
- Score and countdown shown at the bottom; the round resets by itself.
- Haptics for a win or a miss, and one of seven celebrations on a win: balloons, confetti, fireworks, heart burst, rainbow wave, sparkle, starburst.
- No accounts, no network, no location, no data collection.

## Architecture

SwiftUI, Swift 5. A small single-screen game: `ContentView` holds the round state, `GameTimer`
(`ObservableObject` with `@Published timeRemaining`) runs the countdown, and each celebration is its
own view in `Animations/`. No BaseKit and no packages.

## Structure

```
Kill The Cockroach Watch App/
  Kill_The_CockroachApp.swift   entry point
  ContentView.swift             the game: target, score, timer, haptics, celebration pick
  GameTimer.swift               countdown
  Animations/                   Balloon, Confetti, Fireworks, HeartBurst, RainbowWave, Sparkle, Starburst (+ StarShape)
  Assets.xcassets               cockroach and background images, app icon
Privacy Policy                  policy text (published on the site)
```

## Build and run

Open `Kill The Cockroach.xcodeproj` in Xcode 26 or later and run the **Kill The Cockroach Watch App**
scheme on an Apple Watch simulator or a paired watch.
