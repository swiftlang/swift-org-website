---
layout: new-layouts/post
published: true
date: 2026-12-18 9:00:00
title: "What's new in Swift: December 2026 Edition"
author: [mihai-chiorean, davelester]
category: "Digest"
---

Welcome to "What's new in Swift," a curated digest of releases, videos, and discussions in the Swift project and community.

To start things off, our guest contributor shares the story of building a real-time object detector in Swift, and how it compares to an earlier version written in Python:

> Hi, I'm Mihai. Earlier this year I blogged about running Swift on an NVIDIA Jetson for AI inference, and I've been running it ever since.
>
> It started with a simple problem: I park my motorcycle on the street and wanted to know if anyone was messing with it or riding off with it. I have a $20 Wi-Fi camera in my window, pointed at the bike. A Swift app on a Jetson Orin Nano running Linux reads the camera's video stream and runs a DeepStream pipeline that decodes it and runs object detection on every frame.
>
> The initial version of this project was written in Python, and I wanted to see how Swift would handle the same job. Swift's C interoperability lets a small C shim pass bounding boxes and tracking IDs to Swift, which exposes them as an AsyncStream.
>
> In my [April comparison](https://mihaichiorean.com/blog/hard-part-of-swift-on-jetson/) of the two versions, both kept up with the camera at about 21 frames per second. The difference showed up elsewhere: the Swift process used about half as much CPU and about 15% less memory. On a board where 8 GB is shared between the CPU and the models, every megabyte Swift doesn't use is a megabyte the model can.
>
> Since then, my kids bumped the camera. The detector could still find the bike, but the zone I'd drawn around its parking spot now pointed at the wrong patch of street. So the detector now checks a few stable landmarks in the image and adjusts for small shifts. It tells me when the camera has moved, and I can move or redraw the zones in an iOS app I built. The detector and the app share a Swift package with the zone types and validation code.
>
> I wrote about the camera shifts and the iPhone app in [Swift on Jetson, seven months later](https://mihaichiorean.com/blog/swift-on-jetson-seven-months-later/). The [detector source](https://github.com/mihai-chiorean/deepstream-swift-detector) is on GitHub.
>
> &mdash; Mihai Chiorean

Now on to other news about Swift:

## 🎥 Videos to watch
* [Vapor 5 is actually here](https://www.youtube.com/watch?v=rBDD70jV2EY). Tim Condon explains why Vapor 5 waited on new features like noncopyable types, which turn mistakes such as leaving a connection open into compile errors. Since Vapor adopted `Sendable`, it hasn't had a single data race crash report.
* [Getting physical: Using Swift for 3D printing](https://www.youtube.com/watch?v=R8ZMJGliYyQ) Eric Bariaux live-codes printable parts in Swift with [Cadova](https://www.cadova.org), from a drill bit organizer to custom tags. Because the 3D models are Swift code, you can diff them, branch them and keep them in Git.
* Speaking of the community-developed Cadova project, they've uploaded a new [getting started tutorial](https://www.youtube.com/watch?v=1PL_vc61Kmc) to take you from an empty package to a printable model on macOS, Linux, or Windows, with a live preview in VS Code.

## 🌍 Around the ecosystem
* The official [Swift SDK for the Model Context Protocol](https://github.com/modelcontextprotocol/swift-sdk/releases/tag/1.0.0-rc.1) has reached its first 1.0 release candidate, passing all client and server conformance tests. It runs on Apple platforms and Linux, and can expose Foundation Models tools as MCP tools.
* The widely used [mimalloc memory allocator now supports Swift](https://forums.swift.org/t/microsoft-mimalloc-swift-support-scalable-and-fast-memory-allocations/91269) and can be added to a project as a regular SwiftPM dependency. On Linux, it can use less memory and handle multithreaded workloads better than the default allocator.
* What does it take to ship a Swift app on Android? The Germ team [wrote up how they rebuilt their messaging app](https://mark-germ.leaflet.pub/3n2ky4sjjgc25) around a shared Swift core, with native UI on each platform. The post covers porting their remaining C++ and Rust dependencies to Swift, and how they handled concurrency differences between iOS and Android.
* The [Swift for Wasm](https://forums.swift.org/t/swift-for-wasm-november-2026-updates/91230) and [SwiftPM](https://forums.swift.org/t/whats-new-in-swiftpm-nov-2026/90908) teams each posted a recap of their November work, including a look at SwiftPM features coming in Swift 6.5.

## 📦 New package releases
* New Codable has a new home. The experimental successor to `Codable` now lives in its own repository, [swift-serialization](https://forums.swift.org/t/new-codable-now-lives-in-swift-serialization/91400). Built on just the standard library, it's designed to work everywhere Swift runs, including Embedded Swift. Early numbers from the community are promising, with rough benchmarks showing 20–40% faster decoding in Vapor after a simple switch.
* [Ada Engine](https://forums.swift.org/t/ada-engine-a-swift-game-engine-got-a-new-release-1-1-0/91657), a game engine written in Swift, released version 1.1.0 with global illumination, meshlet rendering, animation tools, and a collaborative mode for editing a scene together. It runs on platforms including Windows, Linux, Android, and the web.
* Many cross-platform packages use swift-log for their logging, but on Apple platforms those messages haven't appeared alongside the rest of your app's logs. The new [swift-log-oslog](https://forums.swift.org/t/announcement-swift-log-oslog-oslog-integration-for-swift-log/90838) package, now in alpha, sends them to Apple's unified logging system, so logs from your dependencies show up in Xcode and the Console app, with control over which values are redacted as private.
* [package-benchmark](https://forums.swift.org/t/ordo-one-benchmark-swift-6-language-mode-and-actor-isolated-benchmarks/91509), Ordo One's benchmarking tool, now builds in Swift 6 language mode and runs async benchmarks on the actor they declare. That fixes deadlocks in `@MainActor` benchmarks.


## 🧬 Swift Evolution
The Swift project adds new language features through the [Swift Evolution process](https://www.swift.org/swift-evolution/). These are some of the proposals recently accepted for a future Swift release.

**Recently accepted:**
- [SE-0569](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0569-move-toplevelencoder-and-topleveldecoder-to-the-stdlib.md) Move `TopLevelEncoder` and `TopLevelDecoder` to the standard library - These protocols let libraries work with any encoder, whether JSON, property lists, or a third-party format, but they've lived in Combine, which is only available on Apple platforms. Now part of the standard library, they're available on every platform Swift supports, including Linux, Windows, Android, and WebAssembly.
- [SE-0568](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0568-task-cancellation-scopes.md) Task Cancellation Scopes - In Swift, cancelling a task cancels all of its work, so stopping just one part, like when a connection closes or a deadline passes, has required moving that work into a separate task. `withTaskCancellationScope` lets you cancel just that part directly, so servers no longer need to create extra tasks for every request they handle.
- [SE-0560](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0560-swiftpm-build-configuration-conditional-target-dependencies.md) Build configuration conditionals for target dependencies - Some dependencies only belong in certain builds, like a debug menu you use during development or a crash reporter you only want in production. SwiftPM can now include a dependency based on whether you're building for debug or release. Build settings already supported this, and dependencies now do too.
- [SE-0566](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0566-infer-result-builder-generics.md) Infer generic arguments of result builder attributes - Result builders let you build up a value from a simple list of statements, the technique behind APIs like RegexBuilder and SwiftUI views. You can also write your own, including generic ones that work with any type, but until now you've had to spell out that type each time you use it. Swift will now infer it from context, so `@ArrayBuilder<String>` can be written as `@ArrayBuilder`.

**Recently accepted with modifications:**
- [SE-0567](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0567-relaxed-floating-point-operators.md) Relaxed floating-point operators - Performance-critical math, like summing a large array of numbers, can get much faster without rewriting it by hand. New opt-in operators like `&+` and `&*` let the compiler reorder floating-point operations, in code that doesn't need identical results on every machine. In the proposal's example, a loop goes from processing one number at a time to sixteen.
- [SE-0558](https://github.com/swiftlang/swift-evolution/blob/main/proposals/0558-mutablespan-bulk-updates.md) Bulk update operations for `MutableSpan` and `MutableRawSpan` - Spans give you safe, direct access to memory, but copying data into one meant writing a loop that updates each element individually. New methods like `destination.updateAll(copying: source)` do it in a single call, using faster bulk memory operations.