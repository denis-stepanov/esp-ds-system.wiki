## DS_CAP_SYS_FS — File System

### Description
This capability adds support for a file system. For this to work, you need to enable file system in Arduino settings (`Tools` -> `Flash Size`). The following fields are implemented:

<table>
<tr>
<th>Field</th>
<th>Description</th>
<th>Default Value</th>
</tr>
<tr>
<td><code>fs::FS& System::fs</code></td>
<td>File System</td>
<td><code>LittleFS</code></td>
</tr>
</table>

The library provides just a wrapper around the file system object, `System::fs`. The file system used is [LittleFS](https://arduino-esp8266.readthedocs.io/en/latest/filesystem.html). It is possible to change to SPIFFS with manual one-line change in the library. LittleFS was observed to make controller more responsive in general, and is a recommended choice. The file system API is the native one of LittleFS or SPIFFS (they are compatible).

### Requires
* [ESP8266 Arduino Core](https://github.com/esp8266/Arduino) — file system implementation

### Cooperates With
* [[DS_CAP_WEBSERVER|DS_CAP_WEBSERVER]] — if web server is enabled, a favicon file `/favicon.png` will be automatically probed and served if present. Also, the "System Information" page will report file system type, size and usage percentage.

### Conflicts With
None.

### Usage
`MySystem.h`:

    #define DS_CAP_SYS_FS       // Enable file system

    #include "System.h"         // System global definitions


`sketch.ino`:

    #include "MySystem.h"

    using namespace ds;

    void setup() {
        System::begin();

        File my_file = System::fs.open("/hello.txt", "w");
        if(!my_file)
           return;
        my_file.println("Hello, world!");
        my_file.close();
    }

    void loop() {
    }

### Mandatory Calls
<table>
<tr>
<td><code>System::begin()</code></td>
<td>Required</td>
</tr>
<tr>
<td><code>System::update()</code></td>
<td>Not required</td>
</tr>
<table>

### Examples
* [fs](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/fs)

### Bugs
* Choice between LittleFS and SPIFFS should have been made user-configurable;
* If web server is enabled, compilation will emit a warning about SPIFFS deprecation, even if LittleFS is used (issue [#3](../issues/3)). This is because "System Information" page tries to probe file system type at runtime. This logic could have been improved by compile-time probing.

### Availability
Version 1.0 or later.

### See Also
None.