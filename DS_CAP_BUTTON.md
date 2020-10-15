## DS_CAP_Button — On-board Button

### Description
This capability adds support for an on-board button. It is a thin interface to [AceButton](https://github.com/bxparks/AceButton) for specific case of boards which come with a button on board, such as NodeMCU or WittyCloud. In principle, you could use it with an external button too, if you hook it up to ESP8266 GPIO0 in "active low" mode. The library initializes the button pin as `INPUT_PULLUP`.

The library provides the following methods:

      ace_button::AceButton button;   // Builtin button on pin BUTTON_BUILTIN (0 by default)
      void (*onButtonInit)();         // User code to initialize button
      void (*onButtonPress)(ace_button::AceButton* button, uint8_t event_type, uint8_t button_state); // Hook to be called when button is operated

`button` object provides direct access to AceButton API, should you need it. By design, AceButton library leaves button initialization to user. In this library, the button by default is initialized to respond on long press of 5 seconds. If you need to override this, or add some other modes, put your code in a function (say, `void myButtonInit()`) and assign it in your sketch to `onButtonInit` as follows:

    void (*System::onButtonInit)() = myButtonInit;

What the button will do is determined by the `onButtonPress` function. The function signature follows AceButton signature for this hook; check AceButton documentation for more details.

### Requires
* [AceButton](https://github.com/bxparks/AceButton)

### Cooperates With
* [[DS_CAP_WIFIMANAGER|DS_CAP_WIFIMANAGER]] — if Wi-Fi manager is enabled, long press on a button will trigger Wi-Fi manager.

### Conflicts With
None.

### Usage

    #include "MySystem.h"

    using namespace ds;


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

Note that AceButton library puts pretty strict limits on how often `System::update()` must be called in order for button to work reliably. Avoid any blocking code in your `loop()` when using a button.

### Examples
* [button](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/button)
* [wifimanager_button](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/wifimanager_button)

### Bugs
None.

### See Also
None.