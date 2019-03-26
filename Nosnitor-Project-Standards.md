![Nosnitor ProjectStandards](https://github.com/Nosnitor/nosnitor.github.io/blob/master/Media/ProjectStandards-Title.png?raw=true)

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

## Usage

Add the ProjectStandards package to your project and the applicable code analysis ruleset will automatically be applied when code analysis is run.

The ruleset that is applied is determined based on the following conditions:

1. Defined by UseTestProjectStandards variable in the project file. For example, in a TestProject.csproj:
	```
	<PropertyGroup>
		<UseTestProjectStandards>True</UseTestProjectStandards>
	</PropertyGroup>
	```

	If set, this value will override all other conditions.

2. Defined by test project type.

	The project definition contians elements that indicate that the project is a test project. The following elements are used:

	* ProjectTypeGuids contains Test project type (3AC096D0-A1C2-E12C-1390-A8335801FDAB).
	* TestProjectType is defined.
	* IsCodedUITest is true.

3. Default to Nosnitor.ruleset.

	If none of the other conditions are met, the Nosnitor.ruleset file will be used.