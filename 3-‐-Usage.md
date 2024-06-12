## Introduction

`Logicytics.py` is a comprehensive tool designed to streamline and automate various tasks related to software development, system management, and data processing. It offers a wide range of functionalities through command-line flags, allowing users to customize their experience according to their needs.

### Flags

#### General Usage

Flags are command-line arguments that modify the behaviour of the `Logicytics.py` script. They provide a flexible way to execute specific parts of the program or alter its default behaviour. To use a flag, include it after the script name when running it from the command line, preceded by two hyphens (`--`). For example:

```bash
.\Logicytics.py --setup
```

This command would run the setup process before executing the main functionality of Logicytics.

#### Specific Flags

- **--legacy**: Executes only the legacy scripts from the last stable version (v1). This is useful for maintaining compatibility with older systems or for testing purposes.
  
- **--unzip-extra**: Unzips all extra files located in the `EXTRA` directory. Be cautious, as this might trigger antivirus software due to the nature of third-party files.

- **--backup**: Creates a backup of all files in the `CODE` directory, zipping them into a new `BACKUP` directory. This ensures data safety during modifications or updates.

- **--restore**: Restores all files from the `BACKUP` directory, reverting changes made since the last backup.

- **--update**: Updates the script from the latest stable version available on GitHub. Ensure you have a stable internet connection for this operation.

- **--debug**: Displays all variables and lists in the main project with a `DEBUG` tag, aiding in debugging and development processes.

- **--extra**: Opens a menu for accessing files within the `EXTRA` directory. Use with caution, as these files may contain third-party tools or scripts.

- **--onlypy**: Runs only the Python scripts and those required for their execution, ignoring other components.

- **--setup-only**: Runs all prerequisite checks and installations then exits, preparing the environment for future executions.

- **--setup**: Combines the actions of `--setup-only` with the main functionality of Logicytics.

- **--minimum**: Executes the most basic functions, avoiding external APIs or files, and focusing on quick programs.

- **--only-native**: Utilizes only native scripting languages (PowerShell and Batch) along with cleanup and setup scripts.

- **--debugger-only**: Launches the debugger and then terminates, useful for troubleshooting issues.

- **--debugger**: Similar to `--debugger-only`, but continues with the main Logicytics functionality after debugging.

- **--run**: Executes Logicytics with default settings, suitable for standard usage.

- **--mini-log**: Generates minimal logging output, reducing verbosity for quicker execution or silent environments.

- **--silent**: Suppresses all logging output, making the script run quietly.

- **--shutdown**: After completion, removes the disk and shuts down the entire system.

- **--reboot**: Completes the task and then reboots the system.

- **--bios**: Performs a reboot with BIOS-level instructions, typically for advanced troubleshooting or configuration.

- **--mods**: Runs every file in the CODE directory, useful for testing out locally developed scripts.

- **--dev**: Runs scripts that are only used for development purposes. These are for contributors only, these include registering new files, etc.
        
#### Flag Compatibility

Some flags are mutually exclusive, meaning they cannot be used together. For instance, using both `--mini-log` and `--silent` simultaneously would result in an error, as both aim to control logging behaviour. Always ensure that your chosen flags are compatible to avoid conflicts.

Certainly Let's incorporate the specified flag compatibility notes and the restriction on the number of run flags into the expanded guide on using `Logicytics.py`.

### Flags Compatibility and Restrictions

In addition to the detailed descriptions of each flag, it's important to note certain restrictions and compatibilities among them to ensure smooth and effective usage of the script.

#### Non-Compatible Flags

Several pairs of flags are incompatible, meaning they cannot be used together in a single execution. These pairs include:

- `('mini_log', 'silent')`: Both flags attempt to control the logging output, making them mutually exclusive.
- `('shutdown', 'silent')`: Using both flags would conflict with the intention to suppress or display shutdown/reboot messages.
- `('shutdown', 'reboot')`: These flags serve similar purposes and cannot be combined.
- `('shutdown', 'bios')`: Similar to the above, these flags are intended for different outcomes and cannot be mixed.
- `('reboot', 'silent')`: Combining these would contradict the intent to either silently reboot or explicitly show reboot messages.
- `('reboot', 'bios')`: Again, these flags lead to conflicting outcomes and thus cannot be used together.
- `('bios', 'silent')`: Mixing these would prevent the display of BIOS-level instructions while attempting silence.
- `('debug', 'silent')`: Debugging and silencing are opposing actions, hence they cannot coexist.
- `('debug', 'mini_log')`: Similar to the debug and silent flags, combining debug with mini-log contradicts the intent to reduce verbosity.
- `('dev', 'silent'): Mixing these would prevent the display of DEV-level instructions while attempting silence.
- `('dev', 'mini_log'): Mixing these would prevent the display of DEV-level instructions while attempting partial silence.


#### Run Flags Restriction

Only one run flag is permitted per execution. This means you must choose exactly one option from the following list when intending to start the script:

- `onlypy`
- `setup_only`
- `setup`
- `minimum`
- `only_native`
- `debugger_only`
- `debugger`
- `run`
- `legacy`
- `unzip_extra`
- `backup`
- `restore`
- `update`
- `extra`
- `mods`
- `dev`

Choosing multiple run flags will result in an error, emphasizing the need for specificity in how you wish to execute the script.

Understanding the nuances of flag compatibility and the strict requirement for a single run flag is crucial for effectively leveraging the full potential of `Logicytics.py`. By carefully selecting the appropriate flags based on your current needs and ensuring compatibility, you can tailor the script's behaviour to fit your specific requirements, whether for development, debugging, system management, or data processing tasks.

### File Structure

The `Logicytics` project is organized into several directories, each serving a distinct purpose:

- **ACCESS**: If the software is used, these are generated; Contains the `DATA` and `LOGS` directories. `DATA` holds all `.zip` files generated by the program, while `LOGS` stores the latest debugger logs.

- **CODE**: Houses the core codebase, including logos, system executables, and all source code files.

- **EXTRA**: Features third-party tools or scripts that extend the functionality of Logicytics.

- **SYSTEM**: Stores system-related files necessary for the operation of Logicytics.

- **WEB**: Stores all the required html and CSS files for the GitHub pages.

- **BACKUP**: If the software is used, these are generated; Contains replica of your local code.

```
/Logicytics
├───/ACCESS
│   ├───/DATA
│   │   └───"After Using the software, all ZIP files are generated here"
│   │
│   └───/LOGS
│       └───"After Using the software, all MD logs are generated here"
│
├───/CODE
│   ├───/logo
│   │   └───"ASCII art txt logo files"
│   │
│   ├───/sys
│   │   └───"EXE files for the sysinternal suite"
│   │
│   └───"All main code that runs this project
│
├───/EXTRA
│   └───"Extra Zipped file with extra features"
│
├───/SYSTEM
│   └───"System Files Including the API keys and ToS agreement"
│
├───/WEB
│   ├───/images
│   │   └───"Images used by the GitHub Page Website"
│   │
│   ├───/intlTellnput
│   │   └───"More GitHub Pages Code and Documents"
│   │
│   └───"Basic GitHub Pages Code and Documents"
│
└───"Documents, and basic Root files that are required"
```

### Access Directory

The `ACCESS` directory is crucial for monitoring the progress and results of Logicytics operations. The `LOGS` subdirectory contains the most recent debugger logs, which can be invaluable for diagnosing issues or understanding the behaviour of the script. The `DATA` subdirectory holds all compressed files produced by Logicytics, such as backups or downloads, providing a centralized location for managing these resources.

By thoroughly understanding and utilizing these sections and flags, users can maximize the efficiency and effectiveness of `Logicytics.py`, tailoring its capabilities to meet their specific needs and workflows.