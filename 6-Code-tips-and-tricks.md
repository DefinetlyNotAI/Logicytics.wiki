# Logicytics Coding Tips
Here are some additional tips to help you write clean, efficient, and maintainable code for Logicytics,
These include some already made custom libraries, some special GLOBAL variables 
and some special functions that can be used to make your life easier.

## Custom scripts

> [!TIP]
> The file `_MOD_SKELETON.py` describe the use cases as well, [check it out](https://github.com/DefinetlyNotAI/Logicytics/blob/main/MODS/_MOD_SKELETON.py)!

### Custom LOG class
For more professionals who can understand how the project wrapper actually works,
you may utilise special mechanism's

To use Logs with its special settings, just modify the `log = Log()` line of code with any of the following parameters in dictionary format:
```python
from logicytics import *

if __name__ == "__main__":
    log = Log({
        "filename": "../ACCESS/LOGS/Logicytics.log", # Specifies the path to the log file.
        "use_colorlog": True, # A Boolean indicating whether to use colored logging output - Keep it `True`.
        "log_level": DEBUG, # Sets the logging level. Better leave it as the `DEBUG` variable.
        "debug_color": "cyan", # Color for debug messages.
        "info_color": "green", # Color for info messages.
        "warning_color": "yellow", # Color for warning messages.
        "error_color": "red", # Color for error messages.
        "critical_color": "red", # Color for critical messages.
        "exception_color": "red", # Color for exception messages.
        "colorlog_fmt_parameters": "%(log_color)s%(levelname)-8s%(reset)s %(blue)s%(message)s", # Format string for colored log messages.
        "truncate_message": True, # A Boolean indicating whether to implement/use truncation (~150) or not (raw message)
    })
```

Always use the `log` object to log messages, instead of using `print()` directly.
Use the following format:
```python
from logicytics import Log

if __name__ == "__main__":
    log = Log()
```
Where `Log()` is the default settings, you can change it to your liking - Using `{"log_level": DEBUG}` etc.

### Text based logging
If for some reason you need to log something, but cant hardcode the log type, 
and may use a string for that purpose, then use the following line:

```python
from logicytics import Log

if __name__ == "__main__":
    log = Log()

log.string("MESSAGE", "LOG_TYPE")
```

Replace `MESSAGE` with the text to actually be logged
Replace `LOG_TYPE` with the following available strings:

```md
"INFO": log.info
"WARNING": log.warning
"ERROR": log.error
"CRITICAL": log.critical
Anything Else: log.debug
```

> [!TIP]
> Its case insensitive, and understands minor shortcuts (like `crit` for `critical`!)

> [!CAUTION] 
> If the value `LOG_TYPE` is incorrect, it gives a `Internal` error message. Won't produce a crash though!

### Create Line Separation in log
To create a new line on the log being generated, use the following code:

```python
from logicytics import Log

if __name__ == "__main__":
    log = Log()

log.newline()
```

This can work with the above two features, and doesn't actually need DEBUG to be true,

> [!NOTE]
> This creates a new line with separators for both the terminal AND log file,

### Log Decorator
Any function can use this new decorator, by using the following code:

```python
from logicytics import Log

if __name__ == "__main__":
    log = Log()

@log.function
def main()
    pass # Place logic here

main()
```

When this is run, it logs the time it started and ended and outputs its speed/time taken in debug mode, this makes it very easy to debug code later, and find which segments need optimisation

An example of how it works can be seen in `_MOD_SKELETON.py`

Although this will fail and not work if you don't follow its proper initialisation:

- It must initialised `log` properly
- The function must be a main function, not a side-function - as in, `do_this` can use this decorator, while `__do_this_part` shouldn't as it help's the function `do_this` continue
- It must be the last decorator, so if there is more than 1 decorator, the line order, it should be last (i.e it should execute the function first)

Example of a **don't**:
```python
# DONT: Used a wild import, this is not advised
from logicytics import *

# DONT: Failed to initialise log in the beginning of the script

class Main:
    @log.function
    @classmethod  # The classmethod surpasses the log.function, this is not allowed, as then log.function doesn't get a callable method, this should switch order.
    def main(cls):
        return cls.__main_helper()

    @staticmethod
    @log.function  # This is a side-function, it is intended to not execute by itself, so it shouldn't have the decorator
    def __main_helper():
        return "Example of helper"

main()
```

> [!TIP]
> Do use this as it really will help in debugging and optimisation's in the long run.

## Custom Libraries

Many custom libraries are used to reduce redundancy - they are more of a local python file that is imported.
The always start with the prefix `__lib_` and are `.py` files inside the module `logicytics`

They hold very powerful and useful values, to learn more about their documentation,

### Global Variables

<table>
  <tr>
    <th>Variable Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>DEBUG</td>
    <td>Value from config.ini - DEBUG on or off (bool)</td>
  </tr>
  <tr>
    <td>VERSION</td>
    <td>The current version of the local project</td>
  </tr>
  <tr>
    <td>CURRENT_FILES</td>
    <td>You may ignore this as they can't help you develop anything, its used by the debugger to check if your files are intact</td>
  </tr>
</table>


#### Custom Classes and Functions

> [!NOTE]  
> These do not have the custom `log.function` decorator, and so will not produce the debug logs for them

> [!NOTE]  
> Only functions that are useful for development is shown here

| Class.Method_Name                             | Description                                                                                                                                          | Argument use case                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FileManagement.open_file(file, use_full_path) | <p>Opens a file or folder in default application, usually read mode, does not execute it</p>                                                         | <p>`file: str` -> Relative or complete path must be used, if no file extension is given it will consider it as a directory <br> `use_full_path: bool` -> If the file variable is a full static path, place True, defaults to False </p>                                                                                                                                                                                                                                                                                                                                                                       |
| Actions.unzip(zip_path)                       | <p>Unzips a ZIP file given simply</p>                                                                                                                | <p>`zip_path: str` -> Relative or complete path must be used, file extension should be `.zip` - Not really recommended to use - </p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Actions.run_command(command)                  | <p>Runs a command and auto parses, decodes and returns the command’s value, useful to execute shell commands - Don't use this for file execution</p> | <p>`command: str` -> Must be complete command like what you type on the shell itself </p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Execute.script(script_path)                   | <p>Executes the script and returns all its output, auto-parses and decodes and attempts unblocking scripts</p>                                       | <p>`script_path: str` -> Only the file name or the dynamic file name and its path from the CODE directory, don't use full paths or full code.<br> **`Returns`**: `list[list[str]] or None` -> If it's Python, it automatically returns None; if not, it returns the output in a 2D list, to auto parse the logging. After executing this, use `Log().execute_log_parse(OUTPUT_OF_THIS_FUNCTION)` to actually get the log printed out in console etc, Although it must use the [conventional printing rule's #6a](https://github.com/DefinetlyNotAI/Logicytics/wiki/6-Coding-Standards#6b-log-printing-rules)</p> |
| Check.uac()                                   | <p>Checks if the UAC is disabled or not -> bool</p>                                                                                                  | <p>N/A </p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Check.admin()                                 | <p>Checks if running as admin or not -> bool</p>                                                                                                     | <p>N/A </p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

> [!IMPORTANT]
> The `Execute.script(script_path)` is finicky with it's return statements for logging, and so I advice using it as follows `Log().parse_execution(Execute.script(script_path))`

> [!WARNING]
> The reason `Actions.unzip(zip_path)` is unrecommended is because it may unzip files it shouldn't, and hasn't been tested outside its use-case

> [!TIP]  
>  We have omitted the `__lib_log.py` documentation as its from the repo [AlgoPy](https://github.com/DefinetlyNotAI/AlgoPy), 
check it out to understand more on the custom logging mechanism - Here is the direct [documentation of the class Log](https://github.com/DefinetlyNotAI/AlgoPy/blob/b72d92a047096fe99be385d81b8d5cf1fefa093b/algopy.py#L126).
This project has made minor modifications on it though, these minor modification can be found [here](https://github.com/DefinetlyNotAI/Logicytics/wiki/6-Code-tips-and-tricks#custom-log-class).

# Credits

Acknowledge your contributions appropriately in the `CREDITS.md` file. 
Use the following template when asked to add your contributions in the PR:

```markdown
### File-Created/CONTRIBUTION by MAIN-Username
What you did, created, removed, refactored, fixed, or discovered.
- [Your GitHub Username](https://github.com/YourGitHubLink)
- [Your GitHub Username](https://github.com/YourGitHubLink) etc...
```

This ensures proper attribution and recognition for your efforts.

> [!TIP]
> This is also found in the PR template!

---

By following these guidelines and practices, 
you can effectively contribute to open-source projects, 
enhancing both your skills and the broader community's knowledge and tools.

---