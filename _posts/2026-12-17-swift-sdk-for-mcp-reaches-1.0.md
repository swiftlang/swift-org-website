---
layout: new-layouts/post
published: true
date: 2026-12-17 13:00:00
title: 'The Official Swift SDK for MCP Reaches 1.0'
author: [jeanmatthieu, andreyvelich, varun06, dsp]
category: 'Developer Tools'
featured-image:
  url: '/assets/images/swift-sdk-for-mcp-reaches-1.0/swift-sdk-for-mcp@2x.png'
  alt: 'Graphic titled Swift SDK for MCP 1.0 showing a brief Swift code snippet that creates, configures, and runs an MCP server'
featured-image-dark:
  url: '/assets/images/swift-sdk-for-mcp-reaches-1.0/swift-sdk-for-mcp@2x.png'
  alt: 'Graphic titled Swift SDK for MCP 1.0 showing a brief Swift code snippet that creates, configures, and runs an MCP server'
---

_This guest blog post is written by maintainers of the Model Context Protocol and its Swift SDK._

The [Model Context Protocol](https://modelcontextprotocol.io) (MCP) is an open protocol that lets
applications built on large language models discover and call tools, read resources, and use prompts
that other programs provide. Coding agents, IDEs, and AI applications use it to connect a model to
the systems around it: a build tool, a database, a calendar, or your app.

Today, we've released version 1.0 of the [Swift SDK for MCP](https://github.com/modelcontextprotocol/swift-sdk),
the official Swift implementation of MCP. The SDK is open source, maintained by the community and
in collaboration with Apple. With it, you can write MCP servers that make your Swift code available
to any MCP client, and MCP clients that connect your app to any MCP server, on every Apple platform and on Linux.

The 1.0 release stabilizes the SDK's API and adds support for the latest MCP specification.
The MCP project has [named it a Tier 1 status](https://blog.modelcontextprotocol.io/posts/swift-sdk-tier-1/),
meaning it is now fully supported (including support for the new MCP features by the day it's released,
issue triage within 2 business days, and critical bug resolution within 7 days).
The Swift SDK for MCP scores 100% for both clients and servers
[on the official MCP conformance suite](https://github.com/modelcontextprotocol/conformance).

## Why Swift for MCP

An MCP server usually runs close to the data and systems it exposes, and an MCP client runs inside
the app that talks to the model. Swift is a good fit for both:

- **Swift concurrency throughout.** `Client`, `Server`, and every transport are actors, handlers
  are `async` closures, and the library builds with strict concurrency checking.
- **One codebase on every platform.** The SDK runs on macOS, iOS, iPadOS, tvOS, watchOS, visionOS,
  and Linux, including the static Linux SDK. The same server can run inside a Mac app over stdio or
  as a static Linux binary behind a load balancer.
- **Typed from end to end.** A tool's arguments can decode into your own `Decodable` type, and its result
  can be any `Encodable` value. Each MCP method is a Swift type with `Codable` parameters and results,
  and the client offers typed methods such as `listTools()` and `callTool(name:arguments:)`.

## Getting started

You'll need Swift 6.2.3 or later, which you can [install from swift.org](https://www.swift.org/install/). For Apple platforms, set your
minimum versions in `Package.swift` to macOS 15 and iOS 18 or later, for example `platforms: [.macOS("15.0"), .iOS("18.0")]`.

Add the package to your `Package.swift`:

```swift
.package(url: "https://github.com/modelcontextprotocol/swift-sdk.git", from: "1.0.0")
```

Then add the library to your target:

```swift
.product(name: "MCP", package: "swift-sdk")
```

Here is a complete server with one tool, running over stdio:

```swift
import MCP

let server = Server(name: "hello-server", version: "1.0.0")

await server.addTool(
    Tool(
        name: "greet",
        description: "Greets someone by name",
        inputSchema: [
            "type": "object",
            "properties": ["name": ["type": "string", "description": "Who to greet"]],
            "required": ["name"],
        ])
) {
    arguments, _ in
    let name = arguments["name"]?.stringValue ?? "world"
    return .text("Hello, \(name)!")
}

try await server.start(transport: StdioTransport())
try await server.waitUntilFinished()
```

`addTool` lists the tool in `tools/list`, routes `tools/call` to its handler, and turns on the server's
`tools` capability, so there is nothing else to declare. Build it, and any MCP host that launches
local servers, such as a coding agent or [the MCP Inspector](https://github.com/modelcontextprotocol/inspector),
can call `greet`.

On the other side, a client connects to a server and calls its tools:

```swift
import Foundation
import MCP

let client = Client(name: "my-app", version: "1.0.0")
let serverURL = URL(string: "http://localhost:8080/mcp")!
try await client.connect(transport: HTTPClientTransport(endpoint: serverURL))

let tools = try await client.listTools().tools
let result = try await client.callTool(name: "greet", arguments: ["name": "Swift"])
print(result.content.first?.textValue ?? "")
```

The [quick start](https://github.com/modelcontextprotocol/swift-sdk/blob/main/docs/quick_start.md)
walks through stdio and HTTP servers and clients, and the repository includes runnable examples.

## Highlights

### A high-level server API

Register each tool, prompt, resource, and completion, and the server handles listing, dispatch,
argument decoding, and capability declaration. A tool's arguments
can decode into a `Decodable` type, and its result can be an `Encodable` value. The server
sends that value as structured content and as JSON text:

```swift
import MCP

struct ForecastQuery: Decodable, Sendable {
    let city: String
    let days: Int
}

struct Forecast: Encodable, Sendable {
    let city: String
    let highs: [Double]
}

let forecastTool = Tool(
    name: "get_forecast",
    description: "Daily highs for a city",
    inputSchema: [
        "type": "object",
        "properties": [
            "city": ["type": "string"],
            "days": ["type": "integer", "minimum": 1, "maximum": 7],
        ],
        "required": ["city", "days"],
    ],
    annotations: [.readOnly]
)

await server.addTool(forecastTool, arguments: ForecastQuery.self, output: Forecast.self) {
    query, _ in
    guard (1...7).contains(query.days) else {
        throw MCPError.invalidParams("days must be between 1 and 7")
    }
    return Forecast(city: query.city, highs: (1...query.days).map { 18 + Double($0) })
}
```

When the arguments don't decode, the model gets a tool error it can correct, rather than a protocol error. Resources work the same way, including URI templates, whose variables arrive decoded:

```swift
try await server.addResourceTemplate(
    Resource.Template(
        uriTemplate: "file:///project/{+path}", name: "project-file",
        mimeType: "text/plain")
) { uri, variables, _ in
    [.text("Contents of \(variables["path"] ?? "")", uri: uri)]
}
```

Each `add` method returns a registration whose `remove()` takes the item away again. Adding or
removing one while the server runs sends the matching `list_changed` notification to connected clients,
in both specification revisions. When you need full control, `setHandler(for:_:)` still installs a handler for any MCP method.

On the client, timeouts and retries are opt-in settings: a per-request timeout that can reset when
progress arrives, and a retry policy with exponential backoff and `Retry-After` handling that,
by default, retries only methods that are safe to repeat.

### Stateless HTTP serving

`StatelessHTTPServerTransport` serves 2026-07-28 clients over HTTP without sessions. The HTTP
transports don't open sockets themselves: your HTTP server converts each request to an `HTTPRequest`,
passes it to the transport, and writes the response back, so the SDK fits into the server framework
you already use. The repository includes [a complete example](https://github.com/modelcontextprotocol/swift-sdk/blob/main/Examples/http-server/main.swift)
built on SwiftNIO that serves stateful sessions and stateless requests from one endpoint.

### Foundation Models

On macOS 26, iOS 26, iPadOS 26, and visionOS 26 and later, the SDK connects MCP to
the [Foundation Models framework](https://developer.apple.com/documentation/foundationmodels) in both directions.

A server can publish an existing `FoundationModels.Tool` unchanged. Its `@Generable` arguments become
the MCP input schema, so the same tool serves a local `LanguageModelSession` and remote MCP clients:

```swift
import FoundationModels

struct UVIndexTool: FoundationModels.Tool {
    let name = "get_uv_index"
    let description = "Today's UV index for a city"

    @Generable
    struct Arguments {
        @Guide(description: "City name")
        var city: String
    }

    func call(arguments: Arguments) async throws -> String {
        "The UV index in \(arguments.city) is 5."
    }
}

try await server.addTool(UVIndexTool(), annotations: [.readOnly])
```

`addTool` also takes a closure with `@Generable` argument and output types, so you can write a tool
for MCP clients with the same types you use with the on-device model. A client can hand a server's
tools to the on-device model, with an approval callback that runs before each call the model makes:

```swift
let tools = try await client.listLanguageModelTools {
    tool, arguments in await askUserToApprove(tool, arguments)
}
let session = LanguageModelSession(
    tools: tools,
    instructions: "Answer weather questions with the tools.")
let response = try await session.respond(to: "How strong is the sun in Zürich today?")
```

The SDK gates this integration with `#if canImport(FoundationModels)` and availability checks, so adopting it doesn't raise your app's deployment target.
[The `FoundationModelsExample` target](https://github.com/modelcontextprotocol/swift-sdk/tree/main/Examples/foundation-models)
shows one set of tools used by an on-device `LanguageModelSession` and by external MCP clients against the same data.

### More of the protocol

1.0 also implements:

- **Skills**, served by a server and loaded by a client that verifies their size, digest, and frontmatter.
- **MCP Apps**, interactive `ui://` views that servers provide for their tools and that clients read with their Content Security Policy.
- **Server Cards**, a document that describes a server, served next to its endpoint and fetched and checked by clients.
- **Tasks**, for long-running tool calls that a client can poll, update, and cancel,
  in both the 2025-11-25 form and the 2026-07-28 tasks extension.
- **Multi round-trip requests**, where a server asks the client for input, such as an elicitation,
  by returning a result instead of sending a request, and the client retries with the answer.
- **Authorization** for `HTTPClientTransport`, including OAuth 2.1 with discovery and dynamic client registration,
  client credentials and JSON Web Token (JWT) bearer grants, enterprise-managed authorization, and Demonstrating Proof of Possession (DPoP)-bound tokens.

[The roadmap](https://github.com/modelcontextprotocol/swift-sdk/blob/main/ROADMAP.md) lists each
Specification Enhancement Proposal (SEP) the SDK implements, with its API.

## What's next

Next, we're adding [the MCP Events extension](https://modelcontextprotocol.io/seps/3415-events-extension),
so agents can react to things like a new email or a push to a repo. We're also adding support
[for MCP Apps](https://modelcontextprotocol.io/seps/1865-mcp-apps-interactive-user-interfaces-for-mcp)
in MCP clients, so they can show interactive interfaces alongside the model's response.

The next MCP specification is expected on March 30, 2027, and we plan to support it on release day.
[The Swift SDK roadmap](https://github.com/modelcontextprotocol/swift-sdk/blob/main/ROADMAP.md#planned)
tracks this work and what remains for each item.

## Give us your feedback

If something doesn't work the way you expect, let us know in our
[issue tracker](https://github.com/modelcontextprotocol/swift-sdk/issues). And if you'd like to
help out, the [contribution guide](https://github.com/modelcontextprotocol/swift-sdk/blob/main/CONTRIBUTING.md)
is a good place to start.

## Acknowledgments

The Swift SDK for MCP is maintained by [Jean-Matthieu Schaffhauser](https://github.com/jeanmatthieu),
[Andrey Velichkevich](https://github.com/andreyvelich), [Varun Kumar](https://github.com/varun06),
[Can Arik](https://github.com/canarik), and [Akhil Choran Balan](https://github.com/akhilcb),
together with the broader MCP community. Huge shout-out to everyone who made this release possible!

Special thanks to [Mattt](https://github.com/mattt), who started the project in February of 2025,
and to [Ehsan Azish](https://github.com/EhsanAzish80) for his great contributions to the 1.0 release.
Thanks also to former maintainers [Carl Peaslee](https://github.com/carlpeaslee),
[Maksym Mova](https://github.com/movetz), and [Stephen Tallent](https://github.com/stallent), to
[Dave MacLachlan](https://github.com/dmaclach) and [Anuj Yamdagni](https://github.com/AnujYamdagni)
for their help with performance investigations, and to [Felix Weinberger](https://github.com/felixweinberger)
and [Paul Carleton](https://github.com/pcarleton) for reviewing the Tier 1 assessment.
