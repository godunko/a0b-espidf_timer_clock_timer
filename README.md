# ESP-IDF/Ada

## A0B Clock and Timer Support Using ESP-IDF Timer

Provides low-level support for the **A0B Time** and **A0B Timer** modules
using the ESP-IDF `esp_timer` API.

Timer callbacks run in the ESP-IDF timer task. Dispatching callbacks in task
context can introduce more latency than dispatching them in interrupt context,
but allows callbacks to call ESP-IDF APIs intended for task context directly,
without deferring those calls to another task.

The ESP-IDF timer task has a relatively high default priority (`22`), allowing
it to preempt lower-priority tasks and begin processing callbacks promptly
after the interrupt handler returns. Callback execution can still be delayed
by higher-priority tasks or by other callbacks running in the timer task.

The ESP-IDF timer task is a foreign thread from the Ada runtime's perspective.
Reserve a secondary stack for it using the binder switches when building the
Ada partition. See the [ESP-IDF GNAT Runtime notes on secondary stacks](../espidf_gnat_runtime/README.md#secondary-stacks)
for details.
