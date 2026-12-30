# C# Migration Exam System

A browser-based C# self-assessment system for developers familiar with C++ or Python. The exam combines 120 foundation questions with 40 advanced questions and provides scoring and explanations after submission. An optional multi-user service saves accounts, drafts, and results.

**Language:** The questions, explanations, learning materials, and exam interface are in Chinese. The exercises are independently authored and are not an official Microsoft exam.

The questions, answers, explanations, and scoring code are public. This repository is intended for learning and self-assessment, not confidential examinations.

## Clone and prepare

Install Git and [Python](https://www.python.org/downloads/) 3.12 or later. On Windows, you can also install the Python Launcher. On Linux and macOS, `python3` must refer to Python 3.12 or later.

```sh
git clone https://github.com/ximicpp/csharp-exam-system.git
cd csharp-exam-system
```

Run the following commands from the repository root unless a section says otherwise. Windows examples use PowerShell. If the Python Launcher is unavailable, use `python` from your PATH in place of `py -3`, and check its version with `python --version`.

## Take the exam locally

The local edition uses only the Python standard library; it does not require .NET or additional Python packages.

Windows PowerShell:

```powershell
py -3 --version
py -3 scripts/quiz.py exam
```

Linux and macOS:

```sh
python3 --version
python3 scripts/quiz.py exam
```

Keep the terminal running and open `http://127.0.0.1:8765/`. Press Ctrl+C to stop the server. Add `--no-browser` to prevent the browser from opening automatically, or use `--port 8766` and visit that port if the default port is in use. Drafts are stored in the current browser; reports are saved in `artifacts/quiz-reports/`. Clearing browser data or deleting the reports removes the corresponding records.

## One C# project per question

The [question index](exam-projects/README.md) contains Q01–Q160, matching the exam's displayed numbering. Each question has a standalone project, its statement, editable source code, and VS Code configuration. Eleven questions deliberately retain their original compilation errors; building the complete solution reports these errors, but other projects can be run individually.

From the repository root, enter `exam-projects`. On Windows PowerShell:

```powershell
cd exam-projects
./setup.cmd
./.tools/dotnet11/dotnet.exe run --project Q04
./.tools/dotnet11/dotnet.exe run --project Q117 -c Release
```

Q04 should print `-2,-1`, and Q117 should print `release`; both commands should exit with code 0. Windows setup downloads the pinned .NET 11 RC1 SDK and installs VS Code and the recommended extensions if missing. Setup succeeds when it exits with code 0 and prints `PASS: environment ready`. Ensure network access and disk space are available. The setup script configures its child process, so use the SDK path shown above in an external terminal rather than relying on the system `dotnet`.

Linux and macOS:

```sh
cd exam-projects
bash setup.sh
./.tools/dotnet11/dotnet run --project Q04
./.tools/dotnet11/dotnet run --project Q117 -c Release
```

The script installs the pinned SDK and runtime and prints `PASS: .NET 11 SDK and runtime ready` on success. Install VS Code and the [recommended extensions](exam-projects/.vscode/extensions.json) separately; they include C#, C# Dev Kit, and ILSpy. On any platform, open the **`exam-projects` folder** in VS Code, open a question's `Example.cs`, press Ctrl+Shift+B to build the current question, and press F5 to debug it. Run `cd ..` afterwards to return to the repository root. The projects show actual program behavior; they do not score answers or include an answer key.

## Multi-user service

The multi-user service requires Flask and Waitress. Run the commands below from the repository root; the virtual environment and runtime data are not committed to Git.

Windows PowerShell:

```powershell
py -3 -m venv .venv
./.venv/Scripts/python.exe -m pip install --require-hashes -r scripts/team-requirements.lock
./.venv/Scripts/python.exe scripts/quiz_team.py add-user admin --name Administrator --admin
./.venv/Scripts/python.exe scripts/quiz_team.py serve
```

Linux and macOS:

```sh
python3 -m venv .venv
./.venv/bin/python -m pip install --require-hashes -r scripts/team-requirements.lock
./.venv/bin/python scripts/quiz_team.py add-user admin --name Administrator --admin
./.venv/bin/python scripts/quiz_team.py serve
```

If Linux cannot create a virtual environment, install the venv support package matching your Python version and retry.

When creating the administrator, enter the same 12–128 character password twice; input is hidden. Once `PASS: created admin admin` appears, start the service, keep the terminal running, and open `http://127.0.0.1:8768/`. After signing in, use the results/accounts section to create learner accounts. Initial passwords are shown only once and must be shared separately; learners change them at first login. Press Ctrl+C to stop the service.

The default database is `artifacts/quiz-team/team.sqlite3` and is not synchronized by Git. Create a consistent online backup with the command below; the destination must not already exist:

```powershell
./.venv/Scripts/python.exe scripts/quiz_team.py backup artifacts/quiz-team/backup.sqlite3
```

On Linux or macOS, use `./.venv/bin/python` instead. Keep backups in a controlled location.

### Optional: roster-based passwordless login

Copy `data/quiz-team-roster.example.json` to `data/quiz-team-roster.json` and replace the sample entries with your roster. Keep each person's `id` stable. The actual roster is ignored by Git. Stop the service and append `--roster data/quiz-team-roster.json` to the `serve` command above. The roster is loaded at startup, so restart after changes. In roster mode, administrators cannot create password-based learner accounts through the website. Names are self-reported and can be impersonated; this is not identity authentication.

### Optional: Windows LAN deployment

First prepare the virtual environment, dependencies, and roster for the multi-user service. The deployment database is separate from the local verification database. Replace the example IP below with the server's own private IPv4 address:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
./scripts/quiz_team_windows.ps1 -Action Prepare -Address 192.168.1.20
./scripts/quiz_team_windows.ps1 -Action Start
./scripts/quiz_team_windows.ps1 -Action Status
```

`Prepare` downloads and verifies Caddy and creates configuration, a database, and `initial-admin.json` under the current user's `CSharpQuizPublic-data` directory. The file contains a randomly generated administrator password; protect it accordingly. Other computers can use `http://192.168.1.20:8080/`, replacing the address with the server's actual IP.

From an **administrator PowerShell** running as the same deployment user, run `./scripts/quiz_team_windows.ps1 -Action Firewall` from the repository root to open the web port to the local subnet on domain/private network profiles, then test access from another machine. For startup and failure recovery, run `./scripts/quiz_team_windows.ps1 -Action InstallTask` from an administrator PowerShell. If elevation uses a different Windows account, pass `-DataDirectory` pointing to the deployment user's actual data directory. `-Action Stop` stops the service; `-Action DefaultAdmin` generates a new random administrator password and invalidates existing administrator sessions.

Default HTTP is unencrypted, and roster names do not verify identity. Do not expose the default configuration directly to the internet. Production deployments should use HTTPS, trusted authentication, access controls, and database backups.

## Question bank and verification

Question data is under `exercises/quiz/`, and C# examples are under `tests/Quiz.Checks/`. The [complete question bank](docs/quiz/question-bank.md) includes answers. The accompanying chapters provide background for the explanations; the full course project mentioned in those chapters is not included in this repository.

After installing the multi-user dependencies, run the Python regression checks from the repository root. On Windows, use `./.venv/Scripts/python.exe -m unittest discover -s tests -p "quiz_*checks.py"`; on Linux or macOS, use `./.venv/bin/python -m unittest discover -s tests -p "quiz_*checks.py"`. Use the same virtual environment to run `scripts/quiz.py render` and regenerate the question-bank documentation.

`scripts/quiz.py check` invokes `dotnet` from PATH. That installation must provide both the .NET 11 RC1 SDK pinned in the root `global.json` and the .NET 10 runtime. The question-project setup only guarantees the .NET 11 runtime, so it is not sufficient on its own for this check.

Browser UI regression checks also require Node.js 18+ and npm. From the repository root, run the following on Windows PowerShell:

```powershell
npm.cmd install --prefix .tools/ui-tests jsdom@26.1.0
$env:PYTHON = (Resolve-Path ./.venv/Scripts/python.exe).Path
node --test tests/quiz_ui_checks.cjs tests/quiz_team_ui_checks.cjs
```

On Linux or macOS:

```sh
npm install --prefix .tools/ui-tests jsdom@26.1.0
PYTHON="$PWD/.venv/bin/python" node --test tests/quiz_ui_checks.cjs tests/quiz_team_ui_checks.cjs
```

Do not commit results, reports, real rosters, passwords, or deployment data to the repository.
