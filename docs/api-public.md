# Public API Reference

All symbols below are exported directly from `tutorial_sdk`. Low-level
container backend interfaces (`ContainerBackend`, `DockerCliBackend`,
`DockerSdkBackend`, `get_backend`, `LogCallback`, `BackendName`) are
importable from `tutorial_sdk.backend` (see
[Container Backends](architecture.md#container-backends)).

## Project Orchestration

::: tutorial_sdk.TutorialProject
::: tutorial_sdk.LocalBuilder

## Specification Models

::: tutorial_sdk.TutorialSpec
::: tutorial_sdk.AuthorSpec
::: tutorial_sdk.RuntimeSpec
::: tutorial_sdk.DependencySpec
::: tutorial_sdk.ContentSpec
::: tutorial_sdk.BuildSpec
::: tutorial_sdk.DockerfileSections
::: tutorial_sdk.ValidationSpec
::: tutorial_sdk.EntrypointSpec

## Operation Results & Reports

::: tutorial_sdk.ResolutionResult
::: tutorial_sdk.ValidationReport
::: tutorial_sdk.ValidationCheck
::: tutorial_sdk.BuildResult
::: tutorial_sdk.RunResult

## Diagnostics

::: tutorial_sdk.diagnose
::: tutorial_sdk.DoctorReport
::: tutorial_sdk.BackendStatus
::: tutorial_sdk.Selection

## Exceptions

::: tutorial_sdk.TutorialSdkError
::: tutorial_sdk.ConfigError
::: tutorial_sdk.BuildError
::: tutorial_sdk.ValidationError
::: tutorial_sdk.ScaffoldError
::: tutorial_sdk.BackendError
::: tutorial_sdk.BackendUnavailableError
