# How to Contribute

Contributing to open-source projects is a rewarding way to give back to the community while enhancing your skills. Here's how you can get started:

1. **Fork the Repository**: Visit the project's GitHub page and click on the 'Fork' button at the top right corner. This creates a copy of the repository in your GitHub account.
2. **Clone the Repository**: Clone the forked repository to your local machine using Git. Open your terminal or command prompt and run:
   ```bash
   git clone https://github.com/DefinetlyNotAI/Logicytics.git
   ```
3. **Create a New Branch**: It's good practice to create a new branch for your changes. This keeps the main branch clean and makes merging easier. Run:
   ```bash
   git checkout -b feature/your-feature-description
   ```
   Replace `your-feature-description` with your feature description.

4. **Make Your Changes**: Navigate through the files and make your contributions. Remember to adhere to the project's coding standards and practices outlined below.

5. **Commit Your Changes**: After making your changes, stage them for commit. Then, commit with a meaningful message:
   ```bash
   git add.
   git commit -m "Your descriptive commit message"
   ```

6. **Push Your Changes**: Push your committed changes to your forked repository on GitHub:
   ```bash
   git push origin feature/your-feature-description
   ```

7. **Open a Pull Request (PR)**: Go to your forked repository on GitHub, switch to your feature branch, and click 'New pull request'. Fill out the form, describing your changes and why they should be included. Submit the PR for review.

# Contributors

Contributors play a vital role in the growth and success of open-source projects. They come in various forms, each contributing uniquely:

## Functionality Adders

These contributors introduce new features and functionalities to the project. Their work expands the capabilities of the software, often requiring deep understanding and innovative thinking.

## Code Cleaners

Code cleaners focus on improving the existing codebase. They ensure the code is efficient, readable, and adheres to best practices. This might involve refactoring, optimizing performance, or simplifying complex logic.

## QoL Enhancers

Quality of Life (QoL) enhancers improve the usability and enjoyment of the software without necessarily adding new features. This could include UI improvements, documentation updates, or bug fixes that significantly impact user experience.

## Bug Hunters

Bug Hunters find and fix bugs whatever there sizes are. This could include breaking changes to simple bug fixes that may or may not significantly impact user experience.

# Basic Code Practices

When contributing code, it's crucial to maintain consistency and readability. Here are some key practices:

- **Coding Style**: Align your code with the project's established coding style. This might involve consistent indentation, naming conventions, and more.
- **Docstrings and Comments**: Include comprehensive docstrings for functions and classes, explaining their purpose, parameters, and return values. Use comments sparingly to explain why certain decisions were made.
- **Functions and Modularity**: Break down your code into reusable functions and modules. This enhances readability and maintainability.

# File Adding

When adding new files to the project, consider the following guidelines:

- **Language Preference**: Prefer Python, Batch, or PowerShell for compatibility and ease of maintenance. However, if another language is necessary, ensure it's well-documented and easily maintainable and is then translated to an `EXE`.

- **File Naming and Organization**: Follow the project's directory structure and naming conventions. Organize files logically to facilitate easy navigation and understanding.

- **Follow model files**: The `TEST.py` and `MOD_EXAMPLE.py` show how you should structure your code - use it

# Coding Rules and Tips

## Custom scripts

<details>
  <summary>Click to expand for the niche mechanisms</summary>

### Custom LOG mechanism
For more professional's who can understand how the project wrapper actually works, you may utilise the `CUSTOM.LOG.MECHANISM`
By adding:
```python
open("CUSTOM.LOG.MECHANISM", "w").close()
```
after your imports BUT before `from __lib_class.py import *`, the preconfigured log() setup is discarded - and will follow your files modding sector (File is checked only in the CODE directory).
This removes the issue of double logging - which makes the code log twice or more due to more than one config, this file disables the previous configuration - Do note, if a new log configuration doesn't exist, errors may ensue, especially if you don't remove the file afterward, so make sure to remove the file after execution of the whole script is complete (end of the line):
```python
os.remove("CUSTOM.LOG.MECHANISM")
```
The above file when present allows you to define your own `Log` class from `__lib_class.py` - Example usage:
```python
from __lib_class.py import *
log = Log(
        filename=pathlib.Path("../ACCESS/LOGS/Logicytics.log"),
        err_filename=None,
        use_colorlog=True,
        debug=False,
        debug_color="cyan",
        info_color="green",
        warning_color="yellow",
        error_color="red",
        critical_color="red",
        colorlog_fmt_parameters="%(log_color)s%(levelname)-8s%(reset)s %(blue)s%(message)s",)
log_funcs = {
    "INFO": log.info,
    "WARNING": log.warning,
    "ERROR": log.error,
    "CRITICAL": log.critical,
    None: log.debug,
}
```
In there its pretty simple to modify the parameters:
```md
filename (str, optional): The name of the log File. Defaults to "Server.log". 
use_colorlog (bool, optional): Whether to use colorlog. Defaults to True. 
debug (bool, optional): Whether to use the DEBUG level. Defaults to False (which uses the INFO level).
debug_color (str, optional): The color of the DEBUG level. Defaults to "cyan". 
info_color (str, optional): The color of the info level. Defaults to "green".
warning_color (str, optional): The color of the warning level. Defaults to "yellow". 
error_color (str, optional): The color of the error level. Defaults to "red". 
critical_color (str, optional): The color of the critical level. Defaults to "red".
colorlog_fmt_parameters (str, optional): The format of the log message. Defaults to "%(log_color)s%(levelname)-8s%(reset)s %(blue)s%(message)s".
```
Best parameters to actually use/modify are `filename` (Must use "../ACCESS/LOGS/" as a prefix to the log, then NAME.log), `debug`, and any of the colors to match your preferences.

Best to do the following:
```python
open("CUSTOM.LOG.MECHANISM", "w").close()
# ANY OTHER IMPORTS
from __lib_class import *
log = Log(# PUT YOUR CUSTOM PARAMS IN HERE #)
log_funcs = {
    "INFO": log.info,
    "WARNING": log.warning,
    "ERROR": log.error,
    "CRITICAL": log.critical,
    None: log.debug,
}


# BUNCH OF CODE

os.remove("CUSTOM.LOG.MECHANISM")
```

### Text based logging
If for some reason you need to log something, but cant hardcode the log type, and must use a string for that purpose, then use the following line:
```python
from __lib_class import *
log_funcs = {
    "INFO": log.info,
    "WARNING": log.warning,
    "ERROR": log.error,
    "CRITICAL": log.critical,
    None: log.debug,
}

log_funcs.get("YOUR_LOG_STRING", log.debug)("\n".join("YOUR_TEXT").replace('\n', ''))
```
Replace `YOUR_TEXT` with the text to actually be logged
Replace `YOUR_LOG_STRING` with the following strings:
```md
"INFO": log.info
"WARNING": log.warning
"ERROR": log.error
"CRITICAL": log.critical
Else: log.debug
```
If a value is incorrect, it defaults to `debug` which won't log it into the `.log` and may not show on the console if `DEBUG` variable in the `config.json` file is set to false

Now, to use this feature with the previous feature you will get a `NameError`, to remove this name error, do the following:
```python
open("CUSTOM.LOG.MECHANISM", "w").close()
# ANY OTHER IMPORTS
from __lib_class import *
log = Log(# PUT YOUR CUSTOM PARAMS IN HERE #)
log_funcs = {
    "INFO": log.info,
    "WARNING": log.warning,
    "ERROR": log.error,
    "CRITICAL": log.critical,
    None: log.debug,
}

# BUNCH OF CODE

os.remove("CUSTOM.LOG.MECHANISM")
```
This way you redefined the log_funcs dictionary using the updated log standard made using the other mechanism, you only have to do this if you keep getting a `NameError` and:-
- Cant seem to find or fix it
- Originates from the `__lib_class.py` file passing onto your file, and by turning `debug` in the `config.json` file, it shows a `NameError - Passing on`

**NOTE**: This does not support `CRITICAL` logs, it will crash or bug out - refrain from using them

The file `_MOD_SKELETON.py` describe the use cases better, check it out - (Under the MODS directory)

</details>

## Custom Libraries

Many custom libraries are used to reduce redundancy - they are more of a local python file that is imported.
The always start with the prefix `__lib_` and are `.py` files

They hold very powerful and useful values, to learn more about their documentation, click expand:
<details>
  <summary>__lib_class.py</summary>

### Library `Class`

#### Global Variables and Dictionaries

<table border="1">
  <tr>
    <th>Variable Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>WEBHOOK</td>
    <td>WIP - The URL to send the zip files via when --webhook is called</td>
  </tr>
  <tr>
    <td>DEBUG</td>
    <td>Value from config.json - DEBUG on or off (bool)</td>
  </tr>
  <tr>
    <td>VERSION</td>
    <td>The current version of your files</td>
  </tr>
  <tr>
    <td>API_KEY, CURRENT_FILES</td>
    <td>You may ignore these as they cant help you develop anything</td>
  </tr>
  <tr>
    <td>log</td>
    <td>The whole log call mechanism - When called, it uses the DEBUG value to check if to show debug or not, as well as using default Log() setup</td>
  </tr>
  <tr>
    <td>log_func</td>
    <td>Allows a special use case of strings in calling log - View <a href="https://github.com/DefinetlyNotAI/Logicytics/wiki/2-‐-Contribution-Guidelines#custom-scripts">above notes</a></td>
  </tr>
</table>

#### Custom Classes and Functions

**NOTE**: Only functions that are useful for devlopment is shown here

<table border="1">
  <tr>
    <th>Class.Function Name</th>
    <th>Description</th>
    <th>Argument use case</th>
  </tr>
  <tr>
    <td>Actions().run_command(command)</td>
    <td>Runs a command and auto parses, decodes and returns the commands value, useful to execute shell commands - Don't use this for file execution</td>
    <td>command: str -> Must be complete command like what you type on the shell itself</td>
  </tr>
  <tr>
    <td>Execute().execute_script(script)</td>
    <td>Executes the script and takes care of logging all its output, and mitigating bugs and issues, auto-parses and decodes and unblocks scripts</td>
    <td>script: str -> Only the file name or the dynamic file name and its path from the CODE directory, don't use full path's or full code.</td>
  </tr>
  <tr>
    <td>Check().uac()</td>
    <td>Checks if the UAC is disabled or not -> bool</td>
    <td>N/A</td>
  </tr>
  <tr>
    <td>Check().admin()</td>
    <td>Checks if running as admin or not -> bool</td>
    <td>N/A</td>
  </tr>
</table>

</details>

**NOTE**: We have omitted the `__lib_log.py` documentation as its from the repo <a href="https://github.com/DefinetlyNotAI/AlgoPy">AlgoPy</a>, check it out to understand more on the custom logging mechanism - Here is the direct <a href="https://github.com/DefinetlyNotAI/AlgoPy/blob/b72d92a047096fe99be385d81b8d5cf1fefa093b/algopy.py#L126">documentation of the class Log</a>.

## Printing Rules

Consistent logging and output formatting are essential for debugging and monitoring. Here are the rules:

- **Python Users**: Utilize in built class `__lib_class.py` for coloured output and structured logging. Avoid using `print()` directly; reserve it for newline characters, use log.###() .
- **Other Languages**: Start messages with appropriate keywords (`INFO:`, `WARNING:`, `ERROR:`) followed by the message. For example, `"INFO: Your Message"`.

For Python, if using the CRITICAL method, make sure to adhere to the following extra points:
  - Filecode: First letter of the filename EXCEPT if the file starts with a `_`, then the first 2 letters are the FileCode
  - Errorcode: Place the following: U -> Unknown, G -> General (exception as e), P -> Privileges error, C -> Corruption, O -> OS errors, L -> Library Errors
  - Functioncode: X -> Unknown, # -> The first letter of the function, BA -> Base code as in not in a function, C# -> Class + First Function letter (You may also put CC# if its a nested class in a method), ## -> Nested functions

`Note that # is a replacement to the first letter of the function name`

# Credits

Acknowledge your contributions appropriately in the `CREDITS.md` file. Use the following template:

```markdown
### File-Created by Your-Username
What you did, created, removed, or refactored.
- [Your GitHub Username](Your GitHub Link)
```

This ensures proper attribution and recognition for your efforts.

By following these guidelines and practices, you can effectively contribute to open-source projects, enhancing both your skills and the broader community's knowledge and tools.