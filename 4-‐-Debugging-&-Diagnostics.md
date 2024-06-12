## Methods

#### 1. Live Feedback
During the execution of a program, live feedback provides immediate insights into the application's behaviour. This feature is crucial for identifying issues early in the development process. It might include outputting logs to the console or real-time analysis of performance metrics.

#### 2. Crash Reports
Crash reports are generated when a program encounters a critical error that causes it to terminate unexpectedly. These reports typically include:

- **Title**: A brief summary of the incident.
- **Process that Crashed**: The specific component or module that encountered the error.
- **Error Message from Logger**: Detailed text describing the nature of the error.
- **Error Type** (Exception Rule Type): The category of the error, such as a segmentation fault or null pointer exception.
- **Error Code**: The code number assigned to this crash.
- **Raw Error** (if available): Unprocessed data related to the error, which can be invaluable for diagnosing complex issues.

The naming format `ProcessName-ProcessFunction-Error-ProcessLanguage` uses a structured approach to organizing and retrieving error codes, facilitating easier identification and resolution of issues.

#### 3. Debug Mode
Debug mode enhances the live feedback mechanism by providing more detailed information during runtime. This involves inspecting variable values at specific points. Debug mode offers extra insight to the main program to aid developers in understanding how their code is executing.

#### 4. Debugger
The debugger component is a powerful tool for analysing the state of a program at various points in time. It checks for file integrity, updates, and file structure, ensuring that the codebase is consistent and up-to-date. Additionally, it can analyse the operating system and other external factors that might affect the application's behaviour. Debuggers are essential for diagnosing subtle bugs that are difficult to reproduce consistently.

## Error Code Structuring

* Process Name: A generic pre-set value given.
* Process Function: Full function name
* Error: Basic error message given a preset
* Language: File abbreviation type (eg; py, css, html)

### Error Codes

Use these as codes when you want to call up `Crash_Reporter.py` (for the `error.temp` file)

```markdown
Arithmetic Errors = AE
Buffer Errors = BE
Lookup Errors = LE
Memory Errors = ME
Name Errors = NE
Reference Errors = RFE
Syntax Errors = SNE
System Errors = SYE
Type Error = TE
Value Error = VE
Overflow Error = OE
Recursion Error = RCE
Runtime Error = RNE
Attribute Error = AE
EOF Error = EE
Import Error = IPE
Module Not Found Error = MNF
Unbound Local Error = ULE
Indentation Error = IDE
Tab Error = TE
Key Error = KE
Index Error = IDX
Stop Iteration = SI
Generator Exit = GNE
System Exit = SE
OS Error = OSE
Environment Error = EVE
IO Error = IOE
Not A Directory Error = NAD
Permission Error = PE
File Not Found Error = FNF
Blocking IO Error = BIE
Broken Pipe Error = BPE
Child Process Error = CPE
Connection Error = CE
Timeout Error = TE
HTTP Error = HTP
URL Error = URL
Other Generic Error = OGE
```

## Conclusion
The "Logicytics" toolset appears to be a comprehensive suite for debugging and error checking, offering a range of features to assist developers in identifying and resolving issues efficiently. By leveraging live feedback, detailed crash reports, enhanced debug modes, and thorough debugger capabilities, developers can significantly improve the quality and reliability of their applications.