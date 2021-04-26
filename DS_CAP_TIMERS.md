## DS_CAP_TIMERS — Timer Support

### Description
This capability add support for timers, used to execute certain actions in future. The way to define future event is determined by the timer type. Grossly, there are two ways of designating future time: absolute — when system has notion of system time and can be programmed for a future timestamp — and relative — when system does not have notion of time but can be programmed for some point in future using some time counting technique relative to the original time point. The library supports several classes of timers:

* Absolute timer — fires at a given time in future
* Solar timer — fires on sun-related event (sunrise or sunset)
* Countdown timer — fires after some time period from now

Timer actions are specified using a string called "action". When a timer event fires, the library calls a user-defined callback function, which can check the timer "action" property in order to decide which code to execute.

This capability defines an abstract timer interface (`ds::Timer` class); in order to actually use a timer, user has to select one of the four timer implementations listed above. `ds::Timer` class has the following fields implemented:

<table>
<tr>
<th>Field</th>
<th>Type</th>
<th>Description</th>
<th>Default Value</th>
</tr>
<tr>
<td><code>id</code></td>
<td><code>int</code></td>
<td>Timer identifier (optional)</td>
<td><code>-1</code></td>
</tr>
<tr>
<td><code>type</code></td>
<td><code>ds::timer_type_t</code></td>
<td>Timer type</td>
<td>(none)</td>
</tr>
<tr>
<td><code>action</code></td>
<td><code>String</code></td>
<td>Timer action</td>
<td><code>"undefined"</code></td>
</tr>
<tr>
<td><code>armed</code></td>
<td><code>bool</code></td>
<td>True if timer is armed (will fire); false if ignored with no action</td>
<td><code>true</code></td>
</tr>
<tr>
<td><code>recurrent</code></td>
<td><code>bool</code></td>
<td>True if timer should be auto-rearmed after firing; false otherwise</td>
<td><code>true</code></td>
</tr>
<tr>
<td><code>transient</code></td>
<td><code>bool</code></td>
<td>True if timer should be disposed of after firing</td>
<td><code>false</code></td>
</tr>
</table>

Timer ID is not required for correct functioning of the library, but it could be useful to store some external identifier (e.g., an order of display on a web page).

Timer type could be one of the following constants:

<table>
<tr>
<th>Timer Type</th>
<th>Description</th>
</tr>
<tr>
<td><code>TIMER_ABSOLUTE</code></td>
<td>Timer fires at a given absolute time</td>
</tr>
<tr>
<td><code>TIMER_SUNRISE</code></td>
<td>Timer fires at sunrise</td>
</tr>
<tr>
<td><code>TIMER_SUNSET</code></td>
<td>Timer fires at sunset</td>
</tr>
<tr>
<td><code>TIMER_COUNTDOWN_ABS</code></td>
<td>Timer fires at some moment from now, counted via absolute time</td>
</tr>
<tr>
<td><code>TIMER_COUNTDOWN_TICK</code></td>
<td>Timer fires at some moment from now, counted via <code>Ticker</code> function</td>
</tr>
<tr>
<td><code>TIMER_INVALID</code></td>
<td>Unsupported timer type or misconfigured timer</td>
</tr>
</table>

Timers are declared invalid if incorrect or contradictory information is passed to a timer constructor. Invalid timers are ignored during processing.

Marking timer as transient will render it unusable (destroy) after firing once. This normally only has meaning in the context of collection of timers, in which case the timer will be excluded from collection.

To operate these fields, the following methods are implemented:

```
int Timer::getID() const;                      // Return timer identifier
void Timer::setID(const int new_id);           // Set timer identifier
timer_type_t Timer::getType() const;           // Get timer type
const String& Timer::getAction() const;        // Return timer action
void Timer::setAction(const String& new_action); // Set timer action
bool Timer::isArmed() const;                   // Return true if timer is armed
void Timer::arm();                             // Arm the timer (default)
void Timer::disarm();                          // Disarm the timer
bool Timer::isRecurrent() const;               // Return true if timer is recurrent
void Timer::repeatForever();                   // Make timer repetitive (default)
void Timer::repeatOnce();                      // Make timer a one-time shot
bool Timer::isTransient() const;               // Return true if timer is transient (i.e., will be dead after firing)
void Timer::keep();                            // Keep the timer around (default)
void Timer::forget();                          // Mark the timer for disposal
```
There is no public method to set timer type. Normally, timer type should be known by the time of timer construction. 

One can compare abstract timers. Two abstract timers are considered equal when their types, IDs and actions match.

### Requires
None.

### Cooperates With
None.

### Conflicts With
None.

### Usage
None. See the corresponding timer implementations.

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

Note that while this capability per se does not these calls, the underlying implementations, like [[absolute timer|DS_CAP_TIMERS_ABS]], would most likely need them to work correctly. Check their respective pages for details.

### Examples
* [timers_abs](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/timers_abs)
* [timers_solar](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/timers_solar)
* [timers_count_abs](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/timers_count_abs)
* [timers_count_tick](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/timers_count_tick)

### Bugs
None.

### See Also
* [[DS_CAP_TIMERS_ABS|DS_CAP_TIMERS_ABS]]
* [[DS_CAP_TIMERS_SOLAR|DS_CAP_TIMERS_SOLAR]]
* [[DS_CAP_TIMERS_COUNT_ABS|DS_CAP_TIMERS_COUNT_ABS]]
* [[DS_CAP_TIMERS_COUNT_TICK|DS_CAP_TIMERS_COUNT_TICK]]