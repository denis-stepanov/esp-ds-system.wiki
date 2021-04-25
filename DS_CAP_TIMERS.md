## DS_CAP_TIMERS — Timer Support

### Description
This capability add support for timers, used to execute certain actions in future. The way to define future event is determined by timer type. Grossly, there are two ways of designating future time: absolute (when system has notion of system time and can be programmed for a future timestamp) and relative (when system does not have notion of time but can be programmed for some time in future using some time counting technique relative to the original time point). The library supports several timer types:

* [[Absolute timer|DS_CAP_TIMERS_ABS]] — fires at a given time in future
* [[Solar timer|DS_CAP_TIMERS_SOLAR]] — fires at sun-related event (sunrise or sunset)
* [[Countdown timer (absolute)|DS_CAP_TIMERS_COUNT_ABS]] — fires after some time period from now (implemented via absolute time)
* [[Countdown timer (ticker)|DS_CAP_TIMERS_COUNT_TICK]] — fires after some time period from now (implemented via `Ticker` function)

Timer actions are specified using a string called "action". When timer event fires, the library calls a user-defined callback function, which can check the timer "action" property in order to decide which code to execute.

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

Marking timer as transient will render it unusable (destroy) after firing once. This normally only has meaning in the context of collection of timers, in which case the timer will be deleted from collection.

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