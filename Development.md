# Function list
_(Functions after 02.1)_
- `OnInit()` - Code on init ScriptShell
- `OnExecute(*full_command)` - Code on executing command
- `OnModuleList()` - Code on printing command `mt list`
- `PostInit()` - Code after init
- `OnExit()` - Code before exit with `-e`/`-exit`
- `OnRestart()` - Code before restarting with `-r`/`-restart`/`reload`
- `OnExecuteWin()` - Code before executing Windows command (yes, with `win`)
- `OnClearing()` - Code before clearing console

# Project types
- Module - Template of MT module
- Console - Basic console application template
- dev_multifile - Test of MultiFiling

# Let's go!
### Modules
1. Create new module with `mt new module {module-name} (path)`
2. Open "module.py" in directory
3. Make code!