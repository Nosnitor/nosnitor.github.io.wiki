![Nosnitor ProjectStandards](https://github.com/Nosnitor/nosnitor.github.io/blob/master/Media/ProjectStandards-Title.png?raw=true)

[Nosnitor Corporation](https://www.rcsit.com)

[![Build Status](https://nosnitor.visualstudio.com/ProjectStandards/_apis/build/status/ProjectStandards-CI?branchName=master)](https://nosnitor.visualstudio.com/ProjectStandards/_build/latest?definitionId=55&branchName=master)
[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=ProjectStandards&metric=alert_status)](https://sonarcloud.io/dashboard?id=ProjectStandards)
[![Coverage](https://sonarcloud.io/api/project_badges/measure?project=ProjectStandards&metric=coverage)](https://sonarcloud.io/dashboard?id=ProjectStandards)
[![Release badge](https://nosnitor.vsrm.visualstudio.com/_apis/public/Release/badge/67c00d63-d092-4492-933e-408490523d91/1/4)](https://nosnitor.vsrm.visualstudio.com/_apis/public/Release/badge/67c00d63-d092-4492-933e-408490523d91/1/4)
[![Nosnitor.ProjectStandards package at NuGet.org](https://nosnitor.feeds.visualstudio.com/_apis/public/Packaging/Feeds/ce90d72e-2e21-479e-a251-735363b85cb7/Packages/91a3f939-ef7d-46bd-9dec-1580737ae2bc/Badge)](https://www.nuget.org/packages/Nosnitor.ProjectStandards)

## About Nosnitor ProjectStandards
The ProjectStandards project packages Visual Studio/FxCop Code Analysis rulesets for use by applications into NuGet package(s). The following rulesets are included:

| Ruleset | Description |
|:---|:---|
| [Nosnitor.ruleset](../../Source/ProjectStandards/Nosnitor.ProjectStandards/Rulesets/Nosnitor.ruleset)                         | The primary code analysis ruleset used by Nosnitor applications.    |
| [Nosnitor.TestProject.ruleset](../../Source/ProjectStandards/Nosnitor.ProjectStandards/Rulesets/Nosnitor.TestProject.ruleset) | The primary code analysis ruleset used by Nosnitor test assemblies. |

More information can be found on the [ProjectStandards Wiki](https://nosnitor.visualstudio.com/ProjectStandards/_wiki?pagePath=%2FNosnitor.ProjectStandards-Wiki).

## Install
Add the [ProjectStandards NuGet package](https://www.nuget.org/packages/Nosnitor.ProjectStandards) to your project.

## Usage

### Code Analysis

The following is the default behavior for how the code analysis ruleset is applied:

##### Standard Project
Ruleset: Nosnitor

A standard Visual Studio project file.

##### Test Project
Ruleset: Nosnitor.TestProject

A project with any of the following attributes:
 * ProjectTypeGuids contains Test project type (3AC096D0-A1C2-E12C-1390-A8335801FDAB)
 * TestProjectType is defined
 * IsCodedUITest is true

#### Customizing code analysis behavior

The default behavior can be overridden by using the UseTestProjectStandards property in the project file.

If true, the Nostnitor.TestProject ruleset will be used.

For example:
```
<PropertyGroup>
	<UseTestProjectStandards>True</UseTestProjectStandards>
</PropertyGroup>
```

If set, this value will override all other conditions.

## Contributing

Developers contributing to other Nosnitor projects are encouraged to contributing to the ProjectStandards project if need be.

### Developer environment

#### Requirements

* Powershell v3+
* Visual Studio Enterprise 2017

### Building and Testing

The project can be built using the following command from the root of the project:

    .\Build.ps1

Automated testing can be executed by using the following command from the root of the project:

    .\Test.ps1

## License

Licensed under the Apache License, Version 2.0 (the "License");
you may not use this file except in compliance with the License.
You may obtain a copy of the License at

[http://www.apache.org/licenses/LICENSE-2.0](http://www.apache.org/licenses/LICENSE-2.0)

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.