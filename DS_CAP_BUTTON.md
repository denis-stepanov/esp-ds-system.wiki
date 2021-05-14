## DS_CAP_BUTTON — On-board Button

### Description
This capability adds support for an on-board button. It is a thin interface to [AceButton](https://github.com/bxparks/AceButton) for specific case of boards which come with a button on board, such as NodeMCU or WittyCloud. In principle, you could use it with an external button too, if you hook it up to ESP8266 GPIO0 in "active low" mode. The library initializes the button pin as `INPUT_PULLUP`. Pin number is determined by a macro `BUTTON_BUILTIN` (`0` by default); if your pin is different, set this macro in `MySystem.h`.

The following fields are implemented:

<table>
<tr>
<th>Field</th>
<th>Description</th>
<th>Default Value</th>
</tr>
<tr>
<td><code>ace_button::AceButton System::button</code></td>
<td>Builtin button</td>
<td><code>BUTTON_BUILTIN</code></td>
</tr>
<tr>
<td><code>void (*System::onButtonInit)()</code></td>
<td>User code to initialize button</td>
<td><code>nullptr</code></td>
</tr>
<tr>
<td><code>void (*System::onButtonPress)(ace_button::AceButton* button, uint8_t event_type, uint8_t button_state)</code></td>
<td>Hook to be called when button is operated</td>
<td><code>nullptr</code></td>
</tr>
</table>

`button` object provides direct access to AceButton API, should you need it. AceButton, by default, initializes button to respond on short key presses. If you need to override this, or to add some other modes, put your code in a function (say, `void myButtonInit()`) and assign it in your sketch to `onButtonInit` as follows:

    void (*System::onButtonInit)() = myButtonInit;

What the button will do is determined by the `onButtonPress` function. The function signature follows AceButton signature for this hook; check AceButton documentation for more details.

### Requires
* [AceButton](https://github.com/bxparks/AceButton) — button support implementation

### Cooperates With
* [[DS_CAP_WIFIMANAGER|DS_CAP_WIFIMANAGER]] — if Wi-Fi manager is enabled, button long press will trigger Wi-Fi manager.

### Conflicts With
None.

### Usage
`MySystem.h`:

    #define DS_CAP_BUTTON       // Enable button

    #include "System.h"         // System global definitions

`sketch.ino`:

    #include "MySystem.h"

    using namespace ds;
    using namespace ace_button;

    // Button event handler
    void myButtonEvent(AceButton* /* button */, uint8_t event_type, uint8_t /* button_state */) {
        if (event_type == AceButton::kEventPressed) {
            // ... React on button press
        }
    }
    void (*System::onButtonPress)(AceButton*, uint8_t, uint8_t) = myButtonEvent;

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

### Availability
Version 1.0 or later.

### See Also
None.