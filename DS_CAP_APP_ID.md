## DS_CAP_APP_ID — Application Identification

### Description
This capability adds support for application identification. The following fields are implemented:

<table>
<tr>
<th>Field</th>
<th>Description</th>
<th>Default Value</th>
</tr>
<tr>
<td><code>const char *System::app_name</code></td>
<td>Application Name</td>
<td><code>My Program</code></td>
</tr>
<tr>
<td><code>const char *System::app_version</code></td>
<td>Application Version</td>
<td><code>0.1</code></td>
</tr>
<tr>
<td><code>const char *System::app_build</code></td>
<td>Application Build</td>
<td><code>__DATE__ " " __TIME__</code> (e.g., <code>Sep 22 2020 22:40:48</code>)</td>
</tr>
<tr>
<td><code>const char *System::app_url</code></td>
<td>Application Web Site</td>
<td>(empty)</td>
</tr>
</table>

### Requires
None.

### Cooperates With
* [[DS_CAP_APP_LOG|DS_CAP_APP_LOG]] && [[DS_CAP_SYS_TIME|DS_CAP_SYS_TIME]] — if both application log and time are enabled, application identification will be logged on startup. Example:

        2020/10/10 17:08:30: Started ESP8266 DS Mailbox Automation; Local Module v1.8.1, build Sep 22 2020 22:40:48

* [[DS_CAP_SYS_LOG_HW|DS_CAP_SYS_LOG_HW]] — if syslog is enabled, application identification will be printed on startup.

* [[DS_CAP_WEBSERVER|DS_CAP_WEBSERVER]] — if web server is enabled, its "System Information" page will include "Program" line with application identification.

### Conflicts With
None.

### Usage

`MySystem.h`:

    #define DS_CAP_APP_ID       // Enable application identification

    #include "System.h"         // System global definitions

`sketch.ino`:

    #include "MySystem.h"

    using namespace ds;

    const char *System::app_name    = "Pi Calculator";
    const char *System::app_version = "3.14.159";
    const char *System::app_url     = "http://www.pi314.net/";

    void setup() {
    }

    void loop() {
    }

### Mandatory Calls
<table>
<tr>
<td><code>System::begin()</code></td>
<td>Not required</td>
</tr>
<tr>
<td><code>System::update()</code></td>
<td>Not required</td>
</tr>
<table>

### Examples
* [app_id](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/app_id)

### Bugs
* It should be possible to print application identification in application log when the time capability is not active (issue [#2](../issues/2));
* Default build string `__DATE__ " " __TIME__` will be compiled in `System.o` on first compilation. In absence of modifications to `System.cpp` or its dependencies, the file will not be recompiled. This means, if you only change your `.ino`, the build string will not change. The workaround to this is to set `app_build` from your sketch explicitly, or just restart the Arduino IDE in order to force complete recompilation of the sketch.

### Availability
Version 1.0 or later.

### See Also
None.