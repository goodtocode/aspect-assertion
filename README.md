## .NET support policy

- `.NET 11` is the primary/current development and validation target.
- Libraries publish compatibility assets for the current .NET release plus the two previous LTS releases supported by this policy. Today that is `net11.0`, `net10.0`, and `net8.0`.
- When the current .NET release is LTS, publish only the current LTS and the previous LTS.
- When support rolls forward, retire the oldest TFM in the next major package release after consumer-impact review and CI consumer validation.
- `net8.0` is retained as legacy LTS compatibility; it is no longer Microsoft-serviced, so new applications must not deploy on .NET 8.
- Package dependency groups are aligned to each TFM's Microsoft major version. Net10/Net8 consumers are never required to absorb .NET 11 dependencies merely because the package author develops with the current SDK.

# Goodtocode.Assertion

Fluent Assertion aspect-oriented library for modern .NET.

[![NuGet CI/CD](https://github.com/goodtocode/aspect-assertion/actions/workflows/gtc-assertion-nuget.yml/badge.svg)](https://github.com/goodtocode/aspect-assertion/actions/workflows/gtc-assertion-nuget.yml)
## Compatibility and support

| Target framework | Package support | Test coverage |
| --- | --- | --- |
| `net8.0` | Supported | Every CI run |
| `net10.0` | Supported | Every CI run |
| `net11.0` | Supported | Every CI run |

Only the latest published package version receives fixes. The repository development toolchain is pinned to .NET SDK 11.0.101 in `global.json`; CI also installs the .NET 8 and .NET 10 SDKs used to validate consumers. See [SUPPORT.md](SUPPORT.md) for the support process and [SECURITY.md](SECURITY.md) for private vulnerability reporting.

Goodtocode.Assertion is a .NET library providing fluent assertion and validation utilities for C# projects. It enables developers to write expressive, readable, and maintainable assertions for business logic, unit tests, and runtime validation. The library is designed for extensibility and can be integrated into any modern .NET project.

## Features
- Fluent assertion syntax for clear, readable code
- Customizable assertion rules and exception handling
- Assertion scopes for grouping related checks
- Lightweight, dependency-free, and compatible with modern .NET
- Designed for use in both production code and unit tests

## Quick-Start Steps
1. Clone this repository
   ```
   git clone https://github.com/goodtocode/aspect-assertion.git
   ```
2. Install .NET SDK (latest recommended)
   ```
   winget install Microsoft.DotNet.SDK --silent
   ```
3. Build the solution
   ```
   cd src
   dotnet build Goodtocode.Assertion.sln
   ```
4. Run tests
   ```
   cd Goodtocode.Assertion.Tests
   dotnet test
   ```

## Install Prerequisites
- [.NET SDK (latest)](https://dotnet.microsoft.com/en-us/download)
- Visual Studio (latest) or VS Code

## Top Use Case Examples

### 1. Basic Assertion Scope
```csharp
using Goodtocode.Assertion;

int value = 5;
AssertionScope.Begin()
	.Assert(() => value > 0, "Value must be positive.")
	.Assert(() => value < 10, "Value must be less than 10.")
	.End();
```

### 2. Validating Object Properties
```csharp
using Goodtocode.Assertion;

var user = new User { Name = "Alice", Age = 30 };
AssertionScope.Begin()
	.Assert(() => !string.IsNullOrWhiteSpace(user.Name), "Name is required.")
	.Assert(() => user.Age >= 18, "User must be an adult.")
	.End();
```

### 3. Custom Validator for Business Logic
```csharp
using Goodtocode.Assertion;

public class GetMyUsersPaginatedQueryValidator : Validator<GetMyUsersPaginatedQuery>
{
	public GetMyUsersPaginatedQueryValidator()
	{
		RuleFor(v => v.StartDate).NotEmpty()
			.When(v => v.EndDate != null)
			.LessThanOrEqualTo(v => v.EndDate);

		RuleFor(v => v.EndDate)
			.NotEmpty()
			.When(v => v.StartDate != null)
			.GreaterThanOrEqualTo(v => v.StartDate);

		RuleFor(x => x.PageNumber).NotEqual(0);
		RuleFor(x => x.PageSize).NotEqual(0);
	}
}
```

### 4. Unit Test Assertion
```csharp
using Goodtocode.Assertion;
using Microsoft.VisualStudio.TestTools.UnitTesting;

[TestClass]
public class AssertionTests
{
	[TestMethod]
	public void Should_Throw_When_Assertion_Fails()
	{
		Assert.ThrowsException<AssertionFailedException>(() =>
			AssertionScope.Begin()
				.Assert(() => false, "This should fail.")
				.End());
	}
}
```

## Technologies
- [C# .NET](https://docs.microsoft.com/en-us/dotnet/csharp/)
- [Supported .NET runtimes](https://dotnet.microsoft.com/en-us/download/dotnet)

## Version History


| Version | Date        | Release Notes                                    |
|---------|-------------|--------------------------------------------------|
| 1.1.28  | 2026-Jan-20 | NuGet (semver) instead of file version.		   |
| 1.0.0   | 2026-Jan-19 | Initial release                                  |

## License

This project is licensed with the [MIT license](https://mit-license.org/).

## Contact
- [GitHub Repo](https://github.com/goodtocode/aspect-assertion)
- [@goodtocode](https://twitter.com/goodtocode)
