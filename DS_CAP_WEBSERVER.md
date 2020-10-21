## DS_CAP_WEBSERVER — Web Server

### Description
This capability adds support for a web server. The following fields are implemented:

<table>
<tr>
<th>Field</th>
<th>Description</th>
<th>Default Value</th>
</tr>
<tr>
<td><code>System::web_server</code></td>
<td>Web server</td>
<td>(empty)</td>
</tr>
<tr>
<td><code>System::web_page</code></td>
<td>Web page buffer</td>
<td>(empty)</td>
</tr>
</table>

Web server is implemented by [ESP8266WebServer](https://github.com/esp8266/Arduino/tree/master/libraries/ESP8266WebServer) Arduino Core class. The `web_server` is web server instance which gives you full access to the native API. To construct web pages (one at a time), a dedicated buffer `web_page` could be used. `web_page` has a preallocated buffer of 2048 bytes, meaning you can use `+=` operator efficiently as long as you stay below 2 kB page size. Exceeding it will not result in an error, but `web_page` will claim more memory.

The following methods are available:

    void System::pushHTMLHeader(const String& title = "", const String& head_user = "", bool redirect = false);  // Add standard header to the web page
    void System::pushHTMLFooter();                   // Add standard footer to the web page
    void System::sendWebPage();                      // Send a web page
    void (*System::registerWebPages)();              // Hook for registering user-supplied pages

Similarly to the native API, each web page is provided using dedicated function with `void func()` signature. Within the function, a typical page construction process looks as follows:

1. create page header with the help of `pushHTMLHeader()` function;
2. add your own content using `web_page += ...` construct;
3. add page footer with the help of `pushHTMLFooter()` function;
4. send the resulting web page with the help of `sendWebPage()` function.

See the complete example in the Usage section below.

Web server will automatically serve a "System Information" page on `/about` URL.

### Requires
* [[DS_CAP_SYS_NETWORK|DS_CAP_SYS_NETWORK]] — network capability
* [ESP8266 Arduino Core](https://github.com/esp8266/Arduino) - web server implementation

### Cooperates With
* [[DS_CAP_APP_LOG|DS_CAP_APP_LOG]] — if application log is enabled, additional page `/log` will be activated to browse the log.
* [[DS_CAP_SYS_FS|DS_CAP_SYS_FS]] — if file system is enabled, a favicon file `/favicon.png` will be automatically probed and served if present.
* [[DS_CAP_WIFIMANAGER|DS_CAP_WIFIMANAGER]] — since Wi-Fi manager brings its own web server, the existing web server will shut down for the time that the manager is active, in order to avoid conflict.

Many capabilities, when enabled, contribute status lines to the "System Information" page.

### Conflicts With
None.

### Usage

    #include "MySystem.h"

    using namespace ds;

    // Home page
    void serveRoot() {
        System::pushHTMLHeader("My Home Page");
        System::web_page += "<p>Hello, world!</p>";
        System::pushHTMLFooter();
        System::sendWebPage();
    }

    // Let web server know we have a page to serve
    void registerPages() {
        System::web_server.on("/", serveRoot);
        // .. more pages
    }
    void (*System::registerWebPages)() = registerPages;
    
    void setup() {
        System::begin();
    }

    void loop() {
        System::update();
    }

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
* [webserver](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/webserver)
* [app_log_web](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/app_log_web)

### Bugs
* No default root page is provided. This might change in future.

### See Also
None.