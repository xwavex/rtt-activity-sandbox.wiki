Welcome to the rtt-activity-sandbox collection of information!

# Test Suites
Using the following test cases grouped in test suites, I am going to examine the behavior of Orocos' Activities and execution semantics in comparison to the official docs and hope to fill in the missing pieces.

## Test Suite: Message Processing

### Test Case 1: Continuous message processing?
Can a component receive incoming messages while in ```updateHook()```?

## Test Suite: Activity Semantics

### Test Case 1: All Components are triggered independently

What happens if a Master sequentially triggers the execution of multiple components, while each component has its own activity with frequency = 0 ?
* Do the components execute in sequence?
* How are the messages received?

### Test Case 2: All Components are triggered as slaves of the Master

What happens if a Master sequentially triggers the execution of multiple components, while each component has a SlaveActivity tied to the Master's Activity?
#### Do the components execute in sequence?
They are executed in sequence as it can be seen in:
https://github.com/xwavex/rtt-activity-sandbox/blob/verify-sequential-ms-exeuction/scripts/results/verify-sequential-ms-exeuction.pdf

#### How are the messages received?
Messages (core-overarching) can be received by components within the ```updateHook()``` and not only at the beginning, as one could have assumed. Since the docs do not seem to be clear. There it is stated that messages are processed by the ```ExecutionEngine```, which first processes messages and then calls the ```updateHook()```:
https://github.com/xwavex/rtt-activity-sandbox/blob/verify-message-passing-ms/scripts/results/verify-message-passing-ms.pdf