### Quality – How Well
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Quality%201.png)![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Quality%202.png)

_What is this chart?_

Quality is measured as the percentage of completed work that is marked as bug work item type. The number of bugs completed each week is divided by the total count of completed items that same week.

_What is the intended behaviour?_

Help teams continuously triage and complete bug work items at a consistent rate. Try and drive to keep the percentage level (and low!) without deferring bugs.

_How is it gamed?_ 

Bugs are entered as PBIs/User Stories (seen by growing throughput, but lowering customer satisfaction and complaints)

_When overdriven, what can it lead to?_ 

Responsiveness metric may increase for bug work item types. The number of open defects may grow (and thus work item age for these items will increase) if PBI/User Story work is done in preference.

### Productivity – How Much
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Productivity%201.png)![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Productivity%202.png)

_What is this chart?_ 

Productivity is measured as the number of completed PBIs/User Stories and Bugs per week, commonly referred to as Throughput. The chart counts how many items were finished each calendar week, helping see the trend over time.

_What is the intended behaviour?_ 

Help teams find what level of throughput per week is consistently achievable and to find ways to increase this over time by improving their processes.

_How is it gamed?_ 

Throughput can be increased by breaking down items into smaller pieces (may not be a bad thing – so long as they are vertically slicing!). Teams could also prematurely sign-off work only to have bugs reported later (seen by increase in defect percentage in quality chart).

_When overdriven, what can it lead to?_ 

Quality metric goes up (wrong direction!) as more bugs are reported. Predictability may move down into more orange bars (starting more than finishing).

### Responsiveness – How Fast
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Responsiveness%201.png)![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Responsiveness%202.png)

_What is this chart?_ 

Responsiveness is measured as the average cycle time for all items completed in the same week. Cycle time is calculated from a work item first entering an In Progress state to entering a Completed state.

_What is the intended behaviour?_ 

Help teams understand the cycle time for completing items, and to look for ways to reduce the time (and variability) by eliminating unnecessary steps and waste.

_How is it gamed?_ 

Only fast simple work is started (seen by initial increasing productivity only to regress later). Premature sign off of items as finished (seen by growing bug counts)

_When overdriven, what can it lead to?_

Quality metric goes up as more defects are reported due to premature completion. Predictability chart has higher peaks as more work completes but then work starts on more bugs that are opened.

### Predictability – How Repeatable
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Predictability%201.png)![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Predictability%202.png)

_What is this chart?_

Predictability is measured as net flow per week. The dashboard counts how many items were finished and subtracts how many items were started for the same calendar week creating a positive bar (blue) if more is finished than started, or a negative bar (orange) if more items were started than finished.

_What is the intended behaviour?_

Stop starting, start finishing. Help teams focus on finishing something in-progress (or helping someone on the team finish something) before starting something new. Aim for getting close to zero consistently (meaning we finish as many things as we start).

_How is it gamed?_ 

Teams can prematurely sign-off work only to have bugs reported later (seen by increase in quality chart). Teams can slow down starting new work (seen by a decrease in productivity chart).

_When overdriven, what can it lead to?_ 

Quality metric goes up as more defects are reported due to premature completion.