<table id="osx-builds" class="downloads body-copy">
    <thead>
        <tr>
            <th class="download">Download</th>
        </tr>
    </thead>
    <tbody>
        {% for build in xcode_6_5_x_builds | offset:1 | limit:10 %}
            {% include_relative _old-snapshot.html build=build name="Xcode" platform_dir="xcode" branch_dir="swift-6.5.x-branch" %}
        {% endfor %}
    </tbody>
</table>