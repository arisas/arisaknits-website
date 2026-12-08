---
title: 'ArisaMakes Row Counter Update 3.3: Repeat Row Setting Fix and Magic Numbers'

description: "Info on what's in the latest 3.3 update for the ArisaMakes Row Counter"

publishedAt: '2026-12-08T15:30:53.055Z'
---

Hello! Here are some more minor fixes for [ArisaMakes Row Counter](https://arisamakes.com/rowcounter/watchos/) in this 3.3 update. 

- fixed the repeat row settings value repeatAfterRow changing when switching views 
- fixed magic numbers for repeatCount (on counter) and repeatAfterRow (in settings) initial values
- updated minimum deployment target

You can download on the app on the Apple App Store [here](https://apps.apple.com/us/app/arisamakes-row-counter/id1598992914?itsct=apps_box_badge&itscg=30200)

## Fix: Repeat After Row Setting

This bug fix turned out to be a lot easier to fix than we realized due a small error in the code where we were using repeatCount instead of repeatAfterRow.

When leaving the counter and then coming back to it, the repeat row setting would visually change to the value of the "Repeat:" on the counter itself. The counter would still use the correct repeat row setting that was set despite the visual number change on the settings page. This is now fixed!

## Magic Numbers

I learned about magic numbers while working on a fix for the Repeat After Row setting.

We created repeatCountInitialValue and repeatAfterRowInitialValue to use anywhere that had repeatCount = 0 or repeatAfterRow = 0

Here's the code block in our Constants.swift file.

```
        /// The initial value of repeatCount.
        static let repeatCountInitialValue: Int = 0
        /// The initial value of repeatAfterRow.
        /// Also used to inidicate that repeatAfterRow is disabled.
        static let repeatAfterRowInitialValue: Int = 0
```
Burton helped explain what magic numbers are in our GitHub issue that I'll paste below.

A “magic value” is a string or number used in a program that is essential to its proper function but provides no context or explanation for why it is what it is. The best explanation is that it “magically” works.

Additional reading:

- [Magic Numbers (in programming)](https://dev.to/anthonyjdella/magic-numbers-in-programming-19h0) Anthony Dellavecchia
- [Replace Magic Number with Symbolic Constant](https://refactoring.guru/replace-magic-number-with-symbolic-constant) Refactoring Guru
- [What are “Magic Values”?](https://kyleshevlin.com/what-are-magic-values/) Kyle Shevlin
- [What are magic numbers and why do some consider them bad?](https://stackoverflow.com/questions/47882/what-are-magic-numbers-and-why-do-some-consider-them-bad) 
