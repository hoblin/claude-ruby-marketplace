---
name: write-tests
description: "Write a test. Use it every time you are about to write or change a test, in any language or framework: a new test file, a test added to an existing one, a test changed to pass again. Use it when auditing a test suite."
---

**A test describes a feature of our application: what it does, in the terms of its business logic.** The description comes first and the code follows it. From then on the test keeps the feature to its description: its job is not to prove the feature works today but to catch the next change that breaks it.

Everything a test is follows from that. It describes our feature, so it describes our code only. A dependency's behaviour is not our feature: its interfaces change rarely, and when they do, the pull request that updates it is where that change is checked. A test that guards a dependency runs on every CI run to catch what happens once per upgrade. Nor is the absence of something: a test that it stays absent describes nothing.

It describes what the feature does, not how it is built, so it looks from outside, through the interface the feature's callers use, and a refactor that keeps the behaviour leaves it green.

And so it fails when the feature no longer does what it describes, and for no other reason. A failure that isn't a broken feature is a false alarm: it costs whoever merges next and teaches the team to distrust red.

## Sandi Metz: "The Magic Tricks of Testing"

**A unit test looks at its object from outside, along its edge.** An object has an inside and an outside, and its behaviour is only what crosses the edge and matters to the rest of the application: what it answers when asked, the change it makes when told, and the commands it sends to others. What stays inside, its private methods and the questions it asks its collaborators, is how it is built, and a test that looks there fixes the implementation in place.

Each fact is proved in one place: in the test of the object that owns it. An answer is asserted where it is given, and a command's effect in the test of the object that carries it out. The object that sends a command proves only that it sent it, and trusts the receiver, whose own test proves the effect. Proving that effect again from the sender repeats the receiver's test and ties the sender to code it doesn't own.

## Antipatterns

None of these describes a feature of our application. Deleting one leaves no gap: a gap is a feature no test describes, and it is closed by a test that describes that feature.

A test of the framework or a gem describes the dependency, not our feature. We trust a dependency's documented interface and build on it, without checking that it does what it declares; the dependency tests its own code. Ours would run on every CI run to catch what only an upgrade can change, and the upgrade's pull request is where that is checked. Delete those.

A test of the implementation asserts how the code reaches its result instead of the result: the path it takes, the steps it makes, the state it keeps inside, anything visible only from within. It describes how the feature is built, not what it does. It fails when the code is reshaped and the feature still works, so every refactor turns it red, and it stays green when the feature breaks in a way the pinned path didn't foresee. Delete those.

A test that opens the application's own files as text and asserts what they contain checks what the code says instead of what the program does. Delete those.

A test that asserts something is absent describes nothing the application does. Delete those. A test asserts an action: a rule that forbids something acts by refusing, returning an error or showing less, and its test describes that action.

A test that computes its expected value instead of stating it repeats the code's logic and can't catch that logic being wrong. Delete those. A test asserts against a fixed value written in it.

A test of code written to run once describes a run that has already happened: nothing it does can regress afterwards. Delete those.
