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

To use Logs with its special settings, just add a `log = Log()` line of code with any of the following parameters in dictionary format:
```python
from logicytics import log, DEBUG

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
from logicytics import log
```

> `Log()` is the default settings, you can change it to your liking - Using `{"log_level": DEBUG}` etc.

### Text based logging
If for some reason you need to log something, but can't hardcode the log type, 
and may use a string for that purpose, then use the following line:

```python
from logicytics import Log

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

log.newline()
```

> [!NOTE]
> This can work with the above two features, and doesn't actually need DEBUG to be true,
> it creates a new line with separators for both the terminal AND log file,

### Log Decorator
Any function can use this new decorator, by using the following code:

```python
from logicytics import Log

@log.function
def main()
    pass # Place logic here

main()
```

When this is run, it logs the time it started and ended and outputs its speed/time taken in debug mode, this makes it very easy to debug code later, and find which segments need optimisation

An example of how it works can be seen in `_MOD_SKELETON.py`

Although this will fail and not work if you don't follow its proper initialisation:

- The function must be a main function, not a side-function - as in, `do_this` can use this decorator, while `__do_this_part` shouldn't as it help's the function `do_this` continue its work, `Don't use the decorators for helper functions`.
- It must be the last decorator, so if there is more than 1 decorator, the line order, it should be last.

Example of a **don't** script:
```python
# DONT: Used a wild import, this is not advised
from logicytics import *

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
> Check out `_MOD_SKELETON.py` to see the **Do's** in coding.

## Custom Libraries

Many custom libraries are used to reduce redundancy - they are more of a local python file that is imported.
They are `.py` files inside the module `logicytics` (aka the directory `CODE/logicytics`)

They hold very powerful and useful values, to learn more about their documentation,

### Global Variables

<table>
  <tr>
    <th>Variable Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>DEBUG</td>
    <td>Value from config.ini - DEBUG on or off (str) to convert to bool use `debug = DEBUG == "DEBUG"`</td>
  </tr>
  <tr>
    <td>VERSION</td>
    <td>The current version of the local project</td>
  </tr>
  <tr>
    <td>CURRENT_FILES</td>
    <td>You may ignore this as they can't help you develop anything, its used by the debugger to check if your files are intact</td>
  </tr>
  <tr>
    <td>CONFIG</td>
    <td>Very useful, CONFIG is already a variable configurated with the config.ini file, so use it as you use `config`, `CONFIG.read()` for example</td>
  </tr>
</table>


### Custom Classes and Functions

> [!NOTE]  
> These do not have the custom `log.function` decorator, and so will not produce the debug logs for them
>
> Only functions that are useful for development is shown here

| Name                         | Use Case                                                                              | Description                                                                                                                                                                                                                                                                                                                      | Parameters and Returns                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|------------------------------|---------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `Check.admin()`              | Checks if the current user has administrative privileges.                             | This static method uses the `ctypes.windll.shell32.IsUserAnAdmin()` function to check if the current user has administrator rights on a Windows system.                                                                                                                                                                          | **Parameters:** None <br> **Returns:** `bool` - `True` if the user is an admin, `False` otherwise.                                                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `Check.execution_policy()`   | Verifies if the PowerShell execution policy is set to "unrestricted".                 | This method runs a PowerShell command using `subprocess.run()` to check the system's PowerShell execution policy. If the policy is set to "unrestricted". The method includes error handling for timeouts and subprocess errors. Requires PowerShell to be installed and available.                                              | **Parameters:** None <br> **Returns:** `bool` - `True` if execution policy is unrestricted, `False` otherwise.                                                                                                                                                                                                                                                                                                                                                                                                                                                |
| `Check.uac()`                | Checks if User Account Control (UAC) is enabled on the system.                        | Uses a PowerShell command to check the registry value of the `EnableLUA` key, which indicates whether UAC is enabled. This function relies on the `Execute.command()` method to run the PowerShell command.                                                                                                                      | **Parameters:** None <br> **Returns:** `bool` - `True` if UAC is enabled, `False` otherwise.                                                                                                                                                                                                                                                                                                                                                                                                                                                                  |
| `Execute.script()`           | Executes a script file based on its extension (Python or PowerShell).                 | This class method handles the execution of Python (`.py`) and PowerShell (`.ps1`) scripts. For Python scripts, it runs them directly. For PowerShell scripts, it first unblocks the file and then executes it, returning a list of message-ID pairs. The method raises potential subprocess-related exceptions during execution. | **Parameters:** <br> `script_path` (str): Path to the script file to be executed. <br> **Returns:** `list[list[str, str]]` (PowerShell scripts) or `None` (Python scripts).                                                                                                                                                                                                                                                                                                                                                                                   |
| `Execute.command()`          | Runs a command in a subprocess and returns the output as a string.                    | This static method runs a command using `subprocess.run()` and captures its output. It returns the output as a string.                                                                                                                                                                                                           | **Parameters:** <br> `command` (str): The command to be executed. <br> **Returns:** `str` - The output of the command as a string.                                                                                                                                                                                                                                                                                                                                                                                                                            |
| `FileManagement.open_file()` | Opens a file with its default application in a cross-platform manner.                 | This static method opens a file using the default application for that file type, with an optional flag to use the full file path.                                                                                                                                                                                               | **Parameters:** <br> `file` (str): The path to the file to be opened. <br> `use_full_path` (bool, optional): Whether to use the full path of the file or not. Default is `False`. <br> **Returns:** `None` (File opened or error message if any).                                                                                                                                                                                                                                                                                                             |
| `Get.list_of_files()`        | Retrieves a list of files in a directory, with filters for extensions and exclusions. | This static method returns a list of file paths from a directory, with optional filters                                                                                                                                                                                                                                          | **Parameters:** <br> `directory` (str): Path of the directory to search for files. <br> `only_extensions` (list[str], optional): List of file extensions to filter. Default is `None`. <br> `append_file_list` (list[str], optional): List to append found files to. Default is `None`. <br> `exclude_files` (list[str], optional): List of files to exclude. Default is `None`. <br> `exclude_extensions` (list[str], optional): List of extensions to exclude. Default is `None`. <br> **Returns:** `list[str]` - List of file paths matching the criteria. |

> [!IMPORTANT]
> The `Execute.script(script_path)` is finicky with it's return statements for logging, and so using it as follows 
> `log.execution(Execute.script(script_path))` is best practise

> [!TIP]  
>  We have omitted the `Logger.py` documentation as its from the repo [AlgoPy](https://github.com/DefinetlyNotAI/AlgoPy), 
check it out to understand more on the custom logging mechanism - Here is the direct [documentation of the class Log](https://github.com/DefinetlyNotAI/AlgoPy/blob/b72d92a047096fe99be385d81b8d5cf1fefa093b/algopy.py#L126).
This project has made many modifications on it though, these modification can be found [here](https://github.com/DefinetlyNotAI/Logicytics/wiki/6-Code-tips-and-tricks#custom-log-class).

### Custom Exceptions

A new exception added was `ObjectLoadError`,
You can use this exception to show an error occurred with loading an object, Its very broad and suits many use cases.

> [!NOTE]
> It is still _experimental_ and may still be removed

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