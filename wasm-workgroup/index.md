---
layout: page
title: WebAssembly Workgroup
---

The WebAssembly workgroup is a team that promotes the use of Swift for developing applications and libraries that run on WebAssembly, both in web browsers and in other WebAssembly runtimes.

## Charter

The main goal of the WebAssembly workgroup is to maintain and improve WebAssembly as an officially supported platform for the Swift language.

The WebAssembly workgroup will:

* Improve and maintain WebAssembly support in the official Swift distribution, including the [Swift SDKs for WebAssembly](/documentation/articles/wasm-getting-started.html).
* Improve and maintain support for compilation modes and optimizations relevant to WebAssembly in the Swift toolchain, including Embedded Swift.
* Pursue the long-term directions outlined in the [vision for WebAssembly support in Swift](https://github.com/swiftlang/swift-evolution/blob/main/visions/webassembly.md).
* Recommend enhancements to core Swift packages such as Foundation to work better on WebAssembly.
* Work with the Platform Steering Group on the support tier of WebAssembly and the requirements that come with it.
* Determine the range of supported WebAssembly targets, WebAssembly and WASI proposals for Swift integration.
* Identify and recommend best practices for interoperating between Swift and JavaScript or other host environments, and for shipping Swift code in web applications and other WebAssembly hosts.
* Improve and maintain support for debugging, crash reporting, and profiling Swift code compiled to WebAssembly.
* Improve and maintain support for WebAssembly-specific tooling.
* Improve and maintain compilation modes and optimizations relevant to WebAssembly in the Swift toolchain, including Embedded Swift.

## Communication

The Swift WebAssembly workgroup uses the [Swift for WebAssembly forum](https://forums.swift.org/c/platform/swift-for-webassembly/71) for general discussions. It can also be contacted privately by messaging [@wasm-workgroup](https://forums.swift.org/g/wasm-workgroup) on the Swift Forums.

## Membership

Membership in the WebAssembly workgroup is contribution-based and expected to evolve over time. Adding new members is subject to a vote by the existing members and requires unanimous agreement. Members communicate with each other over regular video calls and on the Swift forums.

If you'd like to join the workgroup, send a message to [@wasm-workgroup](https://forums.swift.org/new-message?groupname=wasm-workgroup) on the Forums and you will be invited to the next available group meeting to discuss it. See [Community Participation](#community-participation) for examples of ways to contribute and demonstrate your interest to the group.

Inactive members that do not participate for three consecutive months will be contacted to confirm their desire to stay with the group. After no activity for six months, they will be removed from the group.

The WebAssembly workgroup adheres to the Swift code of conduct. If community members have any concerns about the adherence of the workgroup or one of its members to the code of conduct, they should contact a member of the Swift Core Team.

The Platform Steering Group selects one member of the WebAssembly workgroup as the chair. The chair has no special authority over the workgroup, but they are responsible for ensuring its smooth functioning, including by:

* organizing and leading regular meetings,
* ensuring that the workgroup communicates effectively with the community, and
* coordinating meetings between workgroup representatives and other Swift workgroups or teams when necessary.

Where the workgroup is uncertain of or unable to agree on the way forward, members may raise issues to the relevant Steering Group(s) for consideration. Significant decisions should be made following the usual Swift Evolution process to allow for community participation and Steering Group oversight.

The current members of the WebAssembly workgroup are:

{% assign people = site.data['wasm-workgroup'].members | sort: "name" %}
<ul>
{% for person in people %}
<li>{{ person.name }}
{%- if person.affiliation -%}
, {{ person.affiliation }}
{% endif %}
{% if person.handle %}
(<a href="https://forums.swift.org/u/{{person.handle}}/summary">@{{person.handle}}</a>)
{% endif %}
</li>
{% endfor %}
</ul>

## Meetings

The WebAssembly workgroup meets 1st Tuesday of every month at 13:15 GMT.

Workgroup meetings are meant for open discussion and any Swift community member may attend by sending a message to [@wasm-workgroup](https://forums.swift.org/new-message?groupname=wasm-workgroup) beforehand to request an invite.

## Community Participation

Everyone is welcome to contribute in the following ways:

* Participating in design discussions.
* Asking or answering questions on the forums.
* Reporting or triaging bugs.
* Submitting pull requests to any of the WebAssembly support library projects.
* Discussing ideas on the Swift Forums. You can create new topics in the [Swift for WebAssembly](https://forums.swift.org/c/platform/swift-for-webassembly/71) category, or add the wasm tag to any topic.
* Developing new tools to aid the WebAssembly experience or improve existing ones.
* Providing feedback to the members of the WebAssembly workgroup directly by sending a message to [@wasm-workgroup](https://forums.swift.org/new-message?groupname=wasm-workgroup) on the Forums. The workgroup chair brings outstanding issues and topics to the workgroup to discuss during regular meetings. The workgroup decides the actions for the issues.
* Joining the WebAssembly workgroup’s regular video meetings. Send a message to [@wasm-workgroup](https://forums.swift.org/new-message?groupname=wasm-workgroup) to request access.
