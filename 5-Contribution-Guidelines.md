---

# Logicytics Contributors

Contributors are essential to the growth and success of open-source projects like Logicytics.
They come in various forms, each contributing uniquely to enhance the tool's capabilities and user experience.

## Types of Contributors

### 1. Functionality Adders

These contributors introduce new features and functionalities to Logicytics. 
Their contributions often require:

- Deep understanding of the project's architecture
- Innovative thinking to expand software capabilities
- Usually, Collaboration with existing team members to integrate new features seamlessly

Examples of contributions from Functionality Adders might include:

- Implementing new data collection modules
- Developing advanced analysis tools
- Integrating Logicytics with other popular forensic software
- Adding MODS to the project

### 2. Code Cleaners

Code cleaners focus on improving the existing Logicytics codebase. Their contributions typically involve:

- Refactoring complex code structures
- Optimizing performance-critical sections
- Ensuring adherence to Python best practices and coding standards

Code Cleaners play a crucial role in maintaining Logicytics' efficiency and maintainability over time.

### 3. QoL Enhancers

Quality of Life (QoL) enhancers focus on improving the usability and enjoyment of Logicytics 
without necessarily adding new features. Their contributions might include:

- Basic Improvements to enhance user experience
- Streamlining workflows within the application
- Maintaining a clean and intuitive GitHub repository

QoL Enhancers contribute significantly to making Logicytics more accessible and effective for its users.

### 4. Bug Fixers

Bug fixers focus on identifying and resolving issues within the Logicytics codebase. 
Their contributions are crucial for:

- Maintaining stability and reliability of the tool
- Improving overall user experience by eliminating frustrating errors
- Ensuring compatibility across different Windows versions (mostly 10 and 11) and hardware configurations
- Fixes that significantly impact overall performance or stability

### 5. Documentation Specialists

Documentation specialists focus on creating and updating comprehensive documentation for Logicytics. 
Their contributions include:

- Writing clear, concise user guides
- Updating the project's README and wiki pages on every major or minor release
- Maintaining up-to-date release notes and changelogs

Good documentation is essential for onboarding new users and facilitating collaboration among contributors.

> [!NOTE]
> Contributors may fall into multiple categories based on their contributions 
(Most likely QoL Enhancers), they also may not fall into any.

### 6. Community Supporters

Community supporters contribute by engaging with other users and potential contributors. 
Their activities might include:

- Answering questions on GitHub issues or forums.
- Providing support through issues.

Community supporters help build and sustain interest in the project, 
attracting new contributors and users.

> [!NOTE]
> Contributors may fall into multiple categories based on their contributions, they also may not fall into any.

## Contribution Tips

Logicytics welcomes contributions from individuals with various skill levels and backgrounds. To contribute:

1. Fork the repository on GitHub
2. Choose an area you'd like to contribute to (new feature, bug fix, etc.)
3. Make your changes and commit them
4. Open a pull request describing your contribution
5. Engage with the review process and address any feedback

Remember to follow the project's contributing guidelines and code of conduct when making contributions.

Contributors who wish to register their contributions properly should use the `--dev` flag 
when running Logicytics. 
This ensures proper attribution and tracking of contributions within the project's ecosystem.
Then just follow the instructions [below](#how-to-contribute) to get more specific details.

## How to Contribute

Contributing to open-source projects is a rewarding way to give back to the community
while enhancing your skills. Here's how you can get started:

1. **Fork the Repository**: Visit the project's GitHub page and click on the 'Fork' button in the top right corner. This creates a copy of the repository in your GitHub account.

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

---

# Logicytics Coding Tips
Here are some additional tips to help you write clean, efficient, and maintainable code for Logicytics,
These include some already made custom libraries, some special GLOBAL variables 
and some special functions that can be used to make your life easier.

## Custom scripts

### Custom LOG class
For more professionals who can understand how the project wrapper actually works,
you may utilise special mechanism's

To use Logs with its special settings, just modify the `log = Log()` line of code with any of the following parameters in dictionary format:
```python
from __lib_class import *

if __name__ == "__main__":
    log = Log({
        "filename": "../ACCESS/LOGS/Logicytics.log", # Specifies the path to the log file.
        "use_colorlog": True, # A boolean indicating whether to use colored logging output - Keep it `True`.
        "log_level": DEBUG, # Sets the logging level. Better leave it as the `DEBUG` variable.
        "debug_color": "cyan", # Color for debug messages.
        "info_color": "green", # Color for info messages.
        "warning_color": "yellow", # Color for warning messages.
        "error_color": "red", # Color for error messages.
        "critical_color": "red", # Color for critical messages.
        "exception_color": "red", # Color for exception messages.
        "colorlog_fmt_parameters": "%(log_color)s%(levelname)-8s%(reset)s %(blue)s%(message)s", # Format string for colored log messages.
    })
```

Always use the `log` object to log messages, instead of using `print()` directly.
Use the following format:
```python
from __lib_class import *

if __name__ == "__main__":
    log = Log()
```
Where `Log()` is the default settings, you can change it to your liking - Using `{"log_level": DEBUG}` etc.

### Text based logging
If for some reason you need to log something, but cant hardcode the log type, 
and must use a string for that purpose, then use the following line:

```python
from __lib_class import *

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

> [!WARNING] 
> If the value `LOG_TYPE` is incorrect, it defaults to `info`. Might give a `Internal` 
warning message.

The file `_MOD_SKELETON.py` describe the use cases better, [check it out](https://github.com/DefinetlyNotAI/Logicytics/blob/main/MODS/_MOD_SKELETON.py)!

> [!CAUTION]
> Rarely does this produce `NameError` when used with [custom log classes](#custom-log-class),
but not enough tests were made to verify that. If you encounter this bug, please report it

### Create Line Separation in log
To create a new line on the log being generated, use the following code:

```python
from __lib_class import *

if __name__ == "__main__":
    log = Log()

log.newline()
```

This can work with the above two features, and doesn't actually need DEBUG to be true, 
> [!TIP]
> This creates a new line with separators for both the terminal AND log file,

## Custom Libraries

Many custom libraries are used to reduce redundancy - they are more of a local python file that is imported.
The always start with the prefix `__lib_` and are `.py` files

They hold very powerful and useful values, to learn more about their documentation, click expand:

### Library `Class`

#### Global Variables and Dictionaries

<table>
  <tr>
    <th>Variable Name</th>
    <th>Description</th>
  </tr>
  <tr>
    <td>DEBUG</td>
    <td>Value from config.json - DEBUG on or off (bool)</td>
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
> Only functions that are useful for development is shown here

| Class.Method_Name                             | Description                                                                                                                                          | Argument use case                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |
|-----------------------------------------------|------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| FileManagement.open_file(file, use_full_path) | <p>Opens a file or folder in default application, usually read mode, does not execute it</p>                                                         | <p>`file: str` -> Relative or complete path must be used, if no file extension is given it will consider it as a directory <br> `use_full_path: bool` -> If the file variable is a full static path, place True, defaults to False </p>                                                                                                                                                                                                                                                                                                                                                                       |
| Actions.unzip(zip_path)                       | <p>Unzips a ZIP file given simply</p>                                                                                                                | <p>`zip_path: str` -> Relative or complete path must be used, file extension should be `.zip` - Not really recommended to use - </p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                          |
| Actions.run_command(command)                  | <p>Runs a command and auto parses, decodes and returns the command’s value, useful to execute shell commands - Don't use this for file execution</p> | <p>`command: str` -> Must be complete command like what you type on the shell itself </p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Execute.script(script_path)                   | <p>Executes the script and returns all its output, auto-parses and decodes and attempts unblocking scripts</p>                                       | <p>`script_path: str` -> Only the file name or the dynamic file name and its path from the CODE directory, don't use full paths or full code.<br> **`Returns`**: `list[list[str]] or None` -> If it's Python, it automatically returns None; if not, it returns the output in a 2D list, to autoparse the logging. After executing this, use `Log().execute_log_parse(OUTPUT_OF_THIS_FUNCTION)` to actually get the log printed out in console etc, Although it must use the [conventional printing rule #6a](https://github.com/DefinetlyNotAI/Logicytics/wiki/6-Coding-Standards#6b-log-printing-rules)</p> |
| Check.uac()                                   | <p>Checks if the UAC is disabled or not -> bool</p>                                                                                                  | <p>N/A </p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |
| Check.admin()                                 | <p>Checks if running as admin or not -> bool</p>                                                                                                     | <p>N/A </p>                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                   |

> [!IMPORTANT]
> The `Execute.script(script_path)` is finicky, and so I advice using it as follows `Log().execute_log_parse(Execute.script(script_path))`

> [!WARNING]
> The reason Actions.unzip(zip_path) is unrecommended is because it may unzip files it shouldn't, and hasnt been tested outside its use-case

> [!NOTE]  
>  We have omitted the `__lib_log.py` documentation as its from the repo [AlgoPy](https://github.com/DefinetlyNotAI/AlgoPy), 
check it out to understand more on the custom logging mechanism - Here is the direct [documentation of the class Log](https://github.com/DefinetlyNotAI/AlgoPy/blob/b72d92a047096fe99be385d81b8d5cf1fefa093b/algopy.py#L126).
This project has made minor modifications on it though.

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

---

By following these guidelines and practices, 
you can effectively contribute to open-source projects, 
enhancing both your skills and the broader community's knowledge and tools.

---