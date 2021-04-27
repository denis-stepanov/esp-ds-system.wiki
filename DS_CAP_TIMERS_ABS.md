## DS_CAP_TIMERS_ABS — Absolute timer support

### Description
This capability adds support for absolute timers; that is, timers that fire at a given time. For this to work, the controller should have enabled [[notion of time|DS_CAP_SYS_TIME]].

The following methods, complementary to [[generic timer methods|DS_CAP_TIMERS]], are available:

```
TimerAbsolute::TimerAbsolute(const String action = "undefined", const uint8_t hour = 0, const uint8_t minute = 0, const uint8_t second = 0,
  const timer_dow_t dow = TIMER_DOW_ANY, const bool armed = true, const bool recurrent = true, const bool transient = false,
  const int id = -1);                                    // Constructor
uint8_t TimerAbsolute::getHour() const;                  // Return hour setting
void TimerAbsolute::setHour(const uint8_t new_hour);     // Set hour setting
uint8_t TimerAbsolute::getMinute() const;                // Return minute setting
void TimerAbsolute::setMinute(const uint8_t new_minute); // Set minute setting
uint8_t TimerAbsolute::getSecond() const;                // Return second setting
void TimerAbsolute::setSecond(const uint8_t new_second); // Set second setting
int8_t TimerAbsolute::getDayOfWeek() const;              // Get day of week setting
void TimerAbsolute::setDayOfWeek(const int8_t new_dow);  // Set day of week setting
```

One can also compare absolute timers among themselves and with `struct tm` value containing absolute time.

Absolute timer precision is one second, even if time can be specified with much more precision. This is deliberate choice, as most of the user-visible timer actions do not need higher precision.

Day of week is defined as one of `TIMER_DOW_SUNDAY`, `TIMER_DOW_MONDAY`, `TIMER_DOW_TUESDAY`, `TIMER_DOW_WEDNESDAY`, `TIMER_DOW_THURSDAY`, `TIMER_DOW_FRIDAY`, `TIMER_DOW_SATURDAY`. It is not possible to have one timer firing on several designated days; create multiple timers for this. `TIMER_DOW_ANY` is a default and will instruct timer to fire every day.

The following `ds::System` fields are implemented:

<table>
<tr>
<th>Field</th>
<th>Description</th>
<th>Default Value</th>
</tr>
<tr>
<td><code>bool abs_timers_active</code></td>
<td>True if absolute time-based timers should be served</td>
<td><code>true</code></td>
</tr>
<tr>
<td><code>std::forward_list<TimerAbsolute *> timers</code></td>
<td>List of timers</td>
<td>(empty)</td>
</tr>
<tr>
<td><code>void (*System::timerHandler)(const TimerAbsolute*)</code></td>
<td>Timer handler</td>
<td><code>nullptr</code></td>
</tr>
</table>

The list of timers is implemented as forward list. To add timer to the list, use FIXME. If you want timers to be called in the order of addition, call `timers.reverse()` after filling the list. Note that the list stores pointers to timers which must be globally accessible; it is programmer's responsibility to make sure that the timer objects are either defined statically, or allocated on a heap.

The following `ds::System` methods are provided:

```
TimerAbsolute* System::getTimerAbsByID(const int id);     // Return absolute timer with a matching ID
```

### Requires
* [[DS_CAP_TIMERS|DS_CAP_TIMERS]]
* [[DS_CAP_SYS_TIME|DS_CAP_SYS_TIME]]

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
<td>Required</td>
</tr>
<table>

### Examples
* [timers_abs](https://github.com/denis-stepanov/esp-ds-system/tree/master/examples/timers_abs)

### Bugs
None.

### See Also
* [[DS_CAP_TIMERS_ABS|DS_CAP_TIMERS_ABS]]
* [[DS_CAP_TIMERS_SOLAR|DS_CAP_TIMERS_SOLAR]]
* [[DS_CAP_TIMERS_COUNT_ABS|DS_CAP_TIMERS_COUNT_ABS]]