# Using the question projects

The projects require .NET SDK 11.0.100-rc.1.26425.128 (.NET 11 RC1). On first use, run the following from this directory in a Windows terminal:

```powershell
./setup.cmd
```

This learning package contains all 160 questions shown by the exam system: 120 foundation questions and 40 advanced questions. The project directories, `.csproj` names, and assembly names Q01–Q160 match the numbers displayed in the exam. Original question IDs remain in each question's README, the index, and the `original_id` field in `manifest.json`. Original method names and comments in the question code are unchanged. Questions and explanations are in Chinese.

The script prepares a project-local SDK and runtime, installs the VS Code user edition and the C#, C# Dev Kit, and ILSpy extensions if missing, restores dependencies for all 160 projects, and builds and runs a separate environment check. Setup succeeds only when it exits with code 0 and prints `PASS: environment ready`. It can be rerun and reuses an existing SDK, editor, and extensions. It does not run questions, check answers, or modify question source or statements.

Alternatively, use PowerShell directly:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
./setup.ps1
```

Administrator privileges are not required. The script uses Microsoft's official installation entry point to prepare the pinned SDK and runtime under `.tools/dotnet11`; if VS Code is missing, it installs it for the current user. On Windows, use `./setup.cmd -ExistingSdkRoot <existing-sdk-directory>` to reuse an SDK of the same version, or `./setup.cmd -OpenCode` to open this folder after a successful setup. Initial downloads require access to Microsoft's download site and the VS Code Marketplace. If setup fails, inspect the error, correct its cause, and retry.

On Linux and macOS, `bash setup.sh` prepares only the local SDK and runtime; install VS Code and recommended extensions separately. The SDK and local tools are not committed to version control. The projects use C# 14 with nullable reference types and implicit usings enabled, and warnings treated as errors. Additional usings are in each question's source.

In VS Code, choose **File → Open Folder** and select this directory. After setup, open a new terminal; if the folder was already open, use `Developer: Reload Window` so the language service can rediscover the SDK. The normal file tree shows the question source files; `C# Project Details` shows project groups and dependencies.

Each question's README contains the statement and options. Edit its `Example.cs`. With a question's source open, Ctrl+Shift+B builds that question in Debug by default and F5 starts debugging. Release is also available in the configuration list. To choose a question and build configuration, use `Tasks: Run Task` → `Exam: run question` in the command palette.

Run from this directory:

```sh
dotnet run --project Q04 -c Debug
dotnet run --project Q117 -c Release
```

`dotnet --version` in the terminal should show the pinned SDK version. If an external terminal still selects an older system `dotnet`, use `.tools/dotnet11/dotnet.exe` on Windows or `.tools/dotnet11/dotnet` on Linux/macOS directly. The build tasks and F5 explicitly use the local SDK and runtime; the system environment for other projects is unchanged.

Follow any environment or configuration specified by an individual question. Eleven questions retain intentional compilation errors; building them reports those errors until they are modified. Building the entire solution with `dotnet build CSharpExam.slnx` also reports those errors; the other questions can be built separately.

Programs print actual observations; they do not compare expected answers or assign scores. Predict the result, run the program, and then change one input and observe again. A single output from a concurrency or engineering-contract example does not prove behavior under all conditions.

For example, displayed exam question 4 corresponds to `Q04/Q04.csproj` (original question Q124); question 117 corresponds to `Q117/Q117.csproj` (original question Q237, which specifies Release).

After building, load `Q04/bin/Debug/net11.0/Q04.dll` in ILSpy to inspect decompiled C# and IL; reload after editing and rebuilding. `bin/` and `obj/` are local build artifacts and are not committed to version control.
