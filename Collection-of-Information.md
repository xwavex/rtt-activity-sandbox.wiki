Welcome to the rtt-activity-sandbox collection of information!

# Test Suites
Using the following test cases grouped in test suites, I am going to examine the behavior of Orocos' Activities and execution semantics in comparison to the official docs and hope to fill in the missing pieces.

## Test Suite: Message Processing

### Test Case 1: Can a component receive incoming messages while in ```updateHook()```?


## Test Suite: Activity Semantics

### Test Case 1: All Components are triggered independently?

What happpens if a Master sequentially triggers the execution of multiple components, while each component has its own activity with frequency = 0 ?
* Do the components execute in sequence?
* How are the messages received?

### Test Case 2: All Components are triggred as slaves of the Master?
What happpens if a Master sequentially triggers the execution of multiple components, while each component has a SlaveActivity tied to the Master's Activity?
* Do the components execute in sequence?
* How are the messages received?
