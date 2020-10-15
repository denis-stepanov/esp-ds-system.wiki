## DS_CAP_APP_ID — Application Log and Log Browser

### Description
This capability adds support for an application log stored on a file system. Application log, as opposed to syslog, is designed to report events of importance for end user (like the fact that a door was open), not internals like the fact that controller time was synchronized, or some debug output.

The following user-settable parameters are supported:

<table>
<tr>
<th>Field</th>
<th>Description</th>
<th>Default Value</th>
</tr>
<tr>
<td><code>System::app_log_size_max</code></td>
<td>Maximum size of the log (B)</td>
<td>1048576</td>
</tr>
</table>

The file system used is LittleFS. It is possible to change to SPIFFS with manual one-line change in the library. LittleFS was observed to make controller more responsive in general, and is a recommended choice.

The log is implemented as a pair of files named `/applog.txt` and `/applog2.txt`. `/applog.txt` is the log currently being written; `/applog2.txt` is an older rotated copy. The log file is allowed to grow up to `System::app_log_size_max / 2` bytes; after that it gets rotated. Setting `System::app_log_size_max` to `0` at run-time stops the logging.

It is usually not a good practice to fill up the file system, so some space on disk (50 kiB) is reserved. This also permits storing some small files along with the log, such as a configuration file, or a `favicon` for the web server. The reserved space value is harcoded in the library, and may be changed manually before compilation.

To avoid overhead on file opening and closing, the currently written log is held constantly open; `flush()` is executed every time a new line is written in the log. Some guidelines discourage this practice, however, no specific problem was observed with either SPIFFS or LittleFS.

Currently open file handle is available as `File System::app_log`; however, care should be taken if manipulating it directly, as it may confuse the rest of the logger logic.

There is only one method available to write to the log, which takes a `String` object:

    bool System::appLogWriteLn(const String& line, bool copy_to_syslog = false);

This method will prefix the log entry with [[time|DS_CAP_SYS_TIME]] (if enabled), add a newline and write it to the file. Set `copy_to_syslog` to `true` to send the same line to syslog. Direct writes to the log, like `System::app_log.println(...)`, are possible, but discouraged, since log rotation logic will not work correctly (this may change in future). You would also need to take care of timestamping yourself.

One important feature of this capability is a built-in log browser (requires [[web server|DS_CAP_WEBSERVER]] to be turned on). The browser shows the latest entries by default and allows navigation to earlier records. Logs are displayed by small pages of a size which more or less conveniently fits smartphone screen. Rotated part of the log is transparently supported.

### Implemented With
Built-in.

Requires:
* [[DS_CAP_SYS_FS|DS_CAP_SYS_FS]] — file system support

### Cooperates With
* [[DS_CAP_WEBSERVER|DS_CAP_WEBSERVER]] — if web server is enabled, additional `/log` page will be served, providing web browsing of the log.

### Conflicts With
None.

### Usage

### Mandatory Calls
<table>
<tr>
<td><code>System::begin()</code></td>
<td>Required</td>
</tr>
<tr>
<td><code>System::update()</code></td>
<td>Required</td>
</tr>
<table>

### Examples
* [app_log_web](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/app_log_web)

### Bugs
* Maximum log file size is not strictly enforced, and may overshoot by a few bytes;
* Direct operations with the log file object may confuse the logger.

### See Also
* [[DS_CAP_SYS_LOG|DS_CAP_SYS_LOG]]