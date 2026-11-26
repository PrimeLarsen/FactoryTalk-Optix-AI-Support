# Setup: Optix Studio + Git + VS Code (one time per machine)

Goal: a Git repository that both Optix Studio and VS Code can work in, with Copilot assist on the C# side.

## Prerequisites

- FactoryTalk Optix Studio (Standard edition is enough; built-in Git and GitHub/GitLab integration are included)
- A GitHub account
- VS Code
- .NET SDK 8.0
- GitHub Copilot (there is a free tier with limits; paid tiers are faster)

## Step 1: Turn on version control in Optix Studio

1. Recent Optix versions use version control for every project by default, and pick up an existing Git installation automatically.
2. In the title bar: **FactoryTalk Optix Studio > Options > Version control**.
3. Fill in **User Name** and **User Email** (this is the name shown next to commits), then **Save**.
4. **Critical rule:** the project name and the repository name must match exactly. Allowed characters: letters, digits, periods, dashes, underscores. Choose the name once and never rename it.

## Step 2: Connect a remote repository

1. Create an **empty GitHub repository named exactly like your Optix project**.
2. In Studio, add a user identity for the provider (Options > Version control) and authenticate.
3. Make the first **Commit** and **Push** from the Studio toolbar. The status bar shows pending changes, commits to push and commits to pull.

## Step 3: Prepare VS Code

1. Install VS Code.
2. Install **.NET SDK 8.0** (required for NetLogic IntelliSense from Optix 1.4.0 onwards).
3. In VS Code, install these extensions:
   - **C#** (```ms-dotnettools.csharp```)
   - **GitHub Copilot** and **GitHub Copilot Chat** (sign in with your GitHub account)
4. In Studio: **Options > Preferred code editor > Visual Studio Code**.

### VS Code orientation (if you are new to it)

- **Extensions** (Ctrl+Shift+X): the "app store" for editor tools.
- **Source Control** (Ctrl+Shift+G): the Git UI. Stage, commit, pull, push. It is the same Git Studio uses; there is only one repository.
- **Explorer** (Ctrl+Shift+E): your files. Your Optix project is just a folder of text files.
- **Integrated terminal** (Ctrl+`): a command line without leaving the editor.
- **Copilot suggestions** appear as gray text while typing; press Tab to accept. Copilot Chat is the chat icon in the sidebar.

## Step 4: Open the project as a .NET solution

1. In the Studio main toolbar: **Open .NET Solution**. VS Code opens the generated solution containing all NetLogic projects, with IntelliSense against the real Optix API.
2. Alternatively: File > Open Folder on the project folder. Same repo, same Git.

## Step 5: Debugging (optional, but try it once)

- **Runtime NetLogic:** set breakpoints in VS Code, debug **FTOptixRuntime**, then press Run in Studio (use the Emulator target).
- **Design-time NetLogic:** debug **FTOptixStudio**, then right-click the NetLogic in Studio to invoke the method.
- NetLogic errors always show in the Studio log panel: runtime errors in the target tab (e.g. Emulator Output), design-time errors in the Output tab. Even without debugging, this is your first stop when something misbehaves.

## A starter .gitignore for Optix repos

Drop this in the project repo root as a starting point:

```git
# Editor and build noise
.vs/
bin/
obj/
*.user

# Local runtime artifacts and logs (adjust to your setup)
*.log
RuntimeFiles/LocalStores/
```

Review it against your project layout before committing the result.

## Troubleshooting

- **Studio will not sync:** check project name vs repository name first. Nine times out of ten, that is it.
- **No IntelliSense in VS Code:** verify .NET SDK 8.0 is installed and the C# extension is active for the opened solution.
- **C# extension misbehaving with NetLogic:** older Rockwell documentation suggests downgrading the C# extension to 2.4.4 if the newest version fails; try current versions first.
- **Merge conflicts:** see ```docs/02-daily-workflow.md```.
