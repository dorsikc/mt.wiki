# Function list
_(Functions >= 1vr)_
- (REMOVED) `OnInit()` - Code on init ScriptShell
- `OnExecute(*full_command)` - Code on executing command
- `OnModuleList()` - Code on printing command `mt list`
- (REMOVED) `PostInit()` - Code after init
- (REMOVED) `OnExit()` - Code before exit with `-e`/`-exit`
- `OnRestart()` - Code before restarting with `-r`/`-restart`/`reload`
- `OnExecuteWin()` - Code before executing Windows command (yes, with `win`)
- `OnClearing()` - Code before clearing console

# Project types
Using: `mt new {project type} {name} (path)`
- `project Module` - Template of MT module
- `project Console` - Basic console application template
- `project dev_multifile` - Test of MultiFiling
- `project dev_command` - Test of commands on creating project
- `dotnet <something>` - Creating a new .NET project

# Let's go!
### Modules
1. Create new module with `mt new module {module-name} (path)`
2. Open "module.py" in directory
3. Make code!

### Example of new command
```
def OnExecute(*s: list):
    MT.HelpMessage["mt test"] = "My command!"

    if len(s) > 1:
        if s[1] == "test":
            print("Test executed")
            return "break"
```