# Introduction

`Logicytics.py` is a comprehensive tool designed to streamline and automate various tasks related 
to software development, system management, and data processing. 
It offers a wide range of functionalities through command-line flags, 
allowing users to customize their experience according to their needs.

# Flags

## General Usage

Flags are command-line arguments that modify the behaviour of the `Logicytics.py` script.
They provide a flexible way to execute specific parts of the program or alter its default behaviour.
To use a flag, include it after the script name when running it from the command line, 
preceded by two hyphens (`--`). For example:

```bash
cd Logicytics/CODE
python Logicytics.py --help
```

This command would run help menu of Logicytics.

## Specific Flags

```bash
Logicytics.py [-h] [--default] [--threaded] [--modded] [--depth] [--nopy] [--vulnscan-ai] 
                    [--minimal] [--performance-check] [--debug] [--backup]
                     [--update] [--dev] [--reboot] [--shutdown] [--webhook] [--restore]
```

<details>
  <summary>Click to expand for the Flag Explanation</summary>
<table>
  <tr>
    <th>Flag</th>
    <th>Description</th>
    <th>Additional Info</th>
  </tr>
  <tr>
    <td><strong>-h, --help</strong></td>
    <td>Show this help message and exit</td>
    <td></td>
  </tr>
  <tr>
    <td><strong>--default</strong></td>
    <td>Runs Logicytics with its default settings and scripts</td>
    <td>Recommended for most users</td>
  </tr>
  <tr>
    <td><strong>--threaded</strong></td>
    <td>Runs Logicytics using threads, where it runs in parallel, with default settings</td>
    <td>Recommended for some users</td>
  </tr>
  <tr>
    <td><strong>--modded</strong></td>
    <td>Runs the normal Logicytics, as well as any file in the MODS directory</td>
    <td>Used for custom scripts as well as default ones</td>
  </tr>
  <tr>
    <td><strong>--depth</strong></td>
    <td>Runs all default scripts in threading mode, useful for large code and data-heavy operations</td>
    <td>Will take a long time</td>
  </tr>
  <tr>
    <td><strong>--nopy</strong></td>
    <td>Runs Logicytics using all non-Python scripts</td>
    <td>Use if the device doesn't have Python installed; may be outdated</td>
  </tr>
  <tr>
    <td><strong>--vulnscan-ai</strong></td>
    <td>Run's Logicytics new Sensitive data Detection AI, its a new feature that will detect any files
                       that are out of the ordinary, and logs their path. Runs threaded</td>
    <td>Still in beta, and takes hours to finish, only runs vulnscan</td>
  </tr>
  <tr>
    <td><strong>--minimal</strong></td>
    <td>Runs Logicytics in minimal mode with only essential scraping</td>
    <td>Quick scripts only</td>
  </tr>
  <tr>
    <td><strong>--performance-check</strong></td>
    <td>Run's Logicytics default while testing its performance and time, this then shows a table with
                       the file names and time to executed.</td>
    <td>Generates a special log file for performance reporting, Still in beta</td>
  </tr>
  <tr>
    <td><strong>--debug</strong></td>
    <td>Runs the debugger, checking for issues or warnings</td>
    <td>Generates a special log file for bug reporting</td>
  </tr>
  <tr>
    <td><strong>--backup</strong></td>
    <td>Backs up Logicytics files to the ACCESS/BACKUPS directory</td>
    <td>Use on your own device only</td>
  </tr>
  <tr>
    <td><strong>--update</strong></td>
    <td>Updates Logicytics from GitHub if downloaded via git</td>
    <td>Use on your own device only</td>
  </tr>
  <tr>
    <td><strong>--dev</strong></td>
    <td>Runs Logicytics in developer mode</td>
    <td>For those registering contributions; use on your own device</td>
  </tr>
  <tr>
    <td><strong>--reboot</strong></td>
    <td>Executes a flag to reboot the device afterward</td>
    <td></td>
  </tr>
  <tr>
    <td><strong>--shutdown</strong></td>
    <td>Executes a flag to shut down the device afterward</td>
    <td></td>
  </tr>
  <tr>
    <td><strong>--webhook</strong></td>
    <td>Executes a flag to send a zip file via webhook</td>
    <td>Not yet implemented</td>
  </tr>
  <tr>
    <td><strong>--restore</strong></td>
    <td>Restores Logicytics files from the ACCESS/BACKUPS directory</td>
    <td>Not yet implemented</td>
  </tr>
</table>
</details>

## Flags Compatibility and Restrictions
Standalone System flags (cannot be combined with others - Are part of the System tools of Logicytics):
- **--backup**
- **--restore**
- **--update**
- **--dev**
- **--debug**

Unique flags (cannot be combined with each other, but can be used with sub-action flags):
- **--default**
- **--minimal**
- **--extra**
- **--nopy**
- **--modded**
- **--threaded**
- **--depth**
- **--vulnscan-ai**
- **--performance-check**

Sub-action flags (cannot be used alone, must be paired with another flag):
- **--webhook**
- **--reboot**
- **--shutdown**

Choosing multiple incompatible flags will result in an error, 
emphasizing the need for specificity in how you wish to execute the script.

Understanding the nuances of flag compatibility 
and the strict requirement for a single run flag is crucial
for effectively leveraging the full potential of `Logicytics.py`. 
By carefully selecting the appropriate flags based on your current needs and ensuring compatibility,
you can tailor the script's behaviour to fit your specific requirements,
whether for development, debugging, system management, or data processing tasks.

## Flag Suggestion System (Version 3.2.0+)

The Flag.py module has introduced a revamped feature to enhance the user experience by guiding them when incorrect flags are inputted. This system follows a structured three-step process:

### **Step 1: Difflib Matching**

- The system evaluates the incorrect input using the `difflib` library to identify the closest matching flag.
- If a match is found with an accuracy above the default threshold (30%), a "Did you mean" suggestion is provided with the corrected flag.
- If the accuracy falls below the threshold, the process moves to Step 2.

### **Step 2: Flag Description Matching**

- Users are prompted to describe their intended action.
- Using a `Sentence Transformer` model, the system matches the user-provided description with the predefined flag descriptions.
- If a suitable match is found with an accuracy above the threshold (default 30%), the corresponding flag is suggested.
- If no match meets the threshold, the process advances to Step 3.

### **Step 3: Historical Context Matching** *(Experimental)*

- If history tracking is enabled, the system reviews previous user actions.
- It uses cosine similarity to compare the current description with past descriptions to find a match.
- If a match is identified, the system suggests the flag, highlighting the specific historical context used for the recommendation.
- If accuracy remains below the threshold (default 30%) or no relevant match is found, the system declares the flag "Invalid" and displays the `Logicytics` help menu.

---

This multi-step approach ensures a smoother and more intuitive experience for users, particularly those unfamiliar with flag usage.

# File Structure

The `Logicytics` project is organized into several directories, each serving a distinct purpose:

- **ACCESS**: If the software is used, these are generated; Contains the BACKUP zips, DATA zips, The DATA zips hashes AND the logs of both the main code and the debugger.

- **CODE**: Houses the core codebase, including the wrapper, system executables, and all source code files and the custom libraries.

- **MODS**: Features third-party tools or scripts that extend the functionality of Logicytics.

<details>
  <summary>Click to expand for projects structure</summary>

```
/Logicytics
├─── /ACCESS # Generates after execution #
│    ├─── /BACKUP
│    │    └─── # Contains the backups of the project in case of restoration later on #
│    ├─── /DATA
│    │    ├─── /Hashes
│    │    │    └─── # Contains the hashes of the zipped files #
│    │    └─── /Zip
│    │         └─── # Contains the zipped extracted data - Sorted by time as well #
│    └─── /LOGS
│         ├─── /DEBUG
│         │    └─── # Contains your debug logs #
│         ├─── /PERFORMANCE
│         │    └─── # Contains your performance logs #
│         └─── # Contains your normal logs #
├─── /CODE
│    ├─── /logicytics [You may ignore this, includes libraries custom to Logicytics]
│    ├─── /SysInternal_Suite
│    │    ├─── # SYS INTERNAL EXE - ZIPPED #
│    │    └─── # You may add your .sys.ignore file here to not use the EXE/unzip it #
│    ├─── /VulnScan
│    │    ├─── /tools [Includes a bunch of tools to help train the models]
│    │    ├─── /v2-deprecated [Includes model trainer and generator, v2 deprecated]
│    │    ├─── /v3 [Includes model trainer and generator, v3]
│    │    └─── # Contains the actual vectorizer and model file's #
│    └─── # THE ACTUAL CODE #
└─── /MODS
     └─── # Contains the mods for the project [You can add your own mods here] #

```

</details>

# Access Directory

The `ACCESS` directory is crucial for monitoring the progress and results of Logicytics operations.

The `LOGS` subdirectory contains the most recent debugger logs, 
which can be invaluable for diagnosing issues or understanding the behaviour of the script. 

The `DATA` subdirectory holds all compressed files produced by Logicytics as well as hashes, 

Finally, the subdirectory `BACKUP` has the backups required, 
providing a centralized location for managing these resources.

By thoroughly understanding and utilizing these sections and flags, 
users can maximize the efficiency and effectiveness of `Logicytics.py`,
tailoring its capabilities to meet their specific needs and workflows.
