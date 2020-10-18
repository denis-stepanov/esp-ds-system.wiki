## DS_CAP_SYS_NETWORK — Networking (Wi-Fi)

### Description
This capability adds support for wireless networking.

The following fields are implemented:

<table>
<tr>
<th>Field</th>
<th>Description</th>
<th>Default Value</th>
</tr>
<tr>
<td><code>const char *System::hostname</code></td>
<td>Hostname</td>
<td><code>espDS</code></td>
</tr>
<tr>
<td><code>const char *System::wifi_ssid</code></td>
<td>SSID of the network to connect to</td>
<td>(empty)</td>
</tr>
<tr>
<td><code>const char *System::wifi_pass</code></td>
<td>Password of the network to connect to</td>
<td>(empty)</td>
</tr>
<tr>
<td><code>const char* System::time_server</code></td>
<td>Time server to use for time synchronization</td>
<td><code>pool.ntp.org</code></td>
</tr>
</table>

The capability implements the following methods:

      void connectNetwork(                     // Connect to a known network
        JLed *led = nullptr                    // LED, if defined, can be used to signal connection progress
      );
      bool networkIsConnected();               // Return true if network connected
      String getNetworkName();                 // Return network name
      String getNetworkDetails();              // Return network details
      String getLocalIPAddress();              // Return assigned IP address
      String getTimeServer();                  // Return NTP server name (possibly, overridden via DHCP)

if Wi-Fi manager is enabled, `wifi_ssid` and `wifi_pass` fields become unavailable.

[[System LED|DS_CAP_SYS_LED]], if enabled, will glow on startup while the network is being connected. Network connection timeout is 20 s. If connection was unsuccesful, LED will blink three times. Upon successful connection, LED is turned off and can be used for other tasks.

### Requires
* [ESP8266 Arduino Core](https://github.com/esp8266/Arduino) — networking implementation

### Cooperates With
* [[DS_CAP_SYS_LOG|DS_CAP_SYS_LOG]] — if syslog is enabled, network connection process and result are reflected in syslog. The assigned IP address will be logged;
* [[DS_CAP_SYS_LED|DS_CAP_SYS_LED]] — if system LED is enabled, it will be used to indicate Wi-Fi connection process;
* [[DS_CAP_SYS_TIME|DS_CAP_SYS_TIME]] — if time is enabled, it will be automatically synchronized via NTP;
* [[DS_CAP_WEBSERVER|DS_CAP_WEBSERVER]] — if web server is enabled, its `System Configuration` page will include information on network name, details and received IP-address. If time is enabled, NTP server name will be equally included;
* [[DS_CAP_WIFIMANAGER|DS_CAP_WIFIMANAGER]] — if Wi-Fi manager is enabled, on startup the network will connect using previously stored credentials, and Wi-Fi manager can be used to alter them.

### Conflicts With
None.

### Usage

    #include "MySystem.h"

    using namespace ds;

    // Set network parameters
    const char *System::wifi_ssid = "mySSID";             // Network SSID
    const char *System::wifi_pass = "myPassword";         // Network password

    void setup() {
         System::begin();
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
* [network](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/network)
* [wifimanager](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/wifimanager)

### Bugs
* Network reconnection (e.g., if access point goes down) is not specifically monitored and will not be signalled with LED;
* In ESP8266 several time servers could be configured, but `getTimeServer()` will return only the first one used.

### See Also
None.