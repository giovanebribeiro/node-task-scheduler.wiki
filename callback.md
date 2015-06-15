# Callback parameters and exit codes
The callback function can have 2 parameters:
- The error object, and
- The exit code

But, the parameters are not required. So, the following callback formats are allowed:
- callback()
- callback(err)
- callback(null, exitCode);

The exit code can be any integer number, but the range from 90 to 99 are reserved. Some reserved exit codes are not used, but you may have problems if you use. The reserved exit codes are:

- **90** = Loop task ends.
- **91** = Unknown exit code. If you not specified an exit code, the framework will put this one. And the loop continues.
- **92** = Negative delay. When the delay to next task execution is negative. The task is not executed and the loop continues.
- **93** = Not used.
- **94** = Not used.
- **95** = Not used.
- **96** = Not used.
- **97** = Not used.
- **98** = Not used.
- **99** = Not used.

**Important:** Be careful when use low exit codes. It may conflict with node process exit codes. Check [here](https://nodejs.org/api/process.html#process_exit_codes) for details.
