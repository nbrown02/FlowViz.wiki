Here you'll find explanations of the key charts within FlowViz and how to use them, as well as answers to questions I typically get asked. Please reach out if you think something is missing or would like to contribute.

## Dashboard Page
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

## Forecast Page

### When will it be done?
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/WWIBD%201.png)

_What is this chart?_ 

Based on the number of items to forecast (drop down), what is the percentage likelihood of completion in number of weeks. 

The chart runs 10,000 simulations of different scenarios using the historical throughput data of the last 12 weeks (controlled via the input data range filter). The output is a distribution of these simulations in number of weeks to complete, with percentiles of likelihood. As well as this, the throughput stability percentage is shown (aim to keep this below 25%).

The current backlog size number is based on the number of items (PBI/User Stories & Bugs) in the backlog that are not in a Removed or Completed state.

_What is the intended behaviour?_ 

Software development is complex. Traditional estimation from teams normally produces a single result and does not produce a likelihood of meeting that result. More often than not the result presented is only 50% likely due to dividing the remaining work by the average. This means the odds of that result are a coin-toss. This method allows the reader/customer/client to choose the amount of risk they wish to sign-up to, in particular if they want to deliver ‘everything’.

![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/WWIBD%202.png)

_How is it misused?_ 

Only using it at the beginning of the project/product development. It should be continually inspected as part of your product/project progress. Another common mistake is not throwing away ‘old data’, which is something you should do if context/domain/team size changes. Use this chart to see if ‘everything’ is needed and re-prioritise scope.

### What will we get? 
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/WWWG%201.png)

_What is this chart?_ 

Based on the number of weeks to forecast (drop down), what is the percentage likelihood of completion in number of items. 

The chart runs 10,000 simulations of different scenarios using the historical throughput data of the last 12 weeks (controlled via the input data range filter). The output is a distribution of these simulations in number of items forecast to be delivered, with percentiles of likelihood. As well as this, the throughput stability percentage is shown (aim to keep this below 25%).

_What is the intended behaviour?_ 

Software development is complex. Traditional estimation from teams normally produces a single result and does not produce a likelihood of meeting that result. More often than not the result presented is only 50% likely due to dividing the remaining work by the average. This means the odds of that result are a coin-toss. This method allows the reader/customer/client to choose the amount of risk they wish to sign-up to, in particular if they have expectations that differ from both the team and what the data shows.

![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/WWWG%202.png)

_How is it misused?_ 

Only using it at the beginning of the project/product development. It should be continually inspected as part of your product/project progress. Another common mistake is not throwing away ‘old data’, which is something you should do if context/domain/team size changes. Use this chart to see if re-prioritisation is needed, or if we
should focus on slicing items.

## WIP Page

### Work Item Age
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/WWIBD%201.png)

_What is this chart?_ 

This chart shows the days in progress so far (aka age) for any items that are in-progress, ranked from the highest (oldest) work item age on the left, to the lowest (youngest) work item age on the right. Hovering on a bar reveals the work item title, with the average age for all the in-progress items displayed.

_What is the intended behaviour?_ 

Stop starting, start finishing! Focus on the oldest age work items and trying to finish those, rather than starting new work. Maybe these are blocked, forgotten about or are the kind of work of work that means they simply will take a long time (look to minimise these types of items!). Potentially incorporate it into your daily scrums/standups to check on the flow of work. 

![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/WWIBD%202.png)

### Stale Work
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/WWIBD%201.png)

_What is this chart?_ 

This chart shows the number of days since any in-progress (state of Committed, Active, Pending or Resolved) item was last updated.

_What is the intended behaviour?_ 

Identify work that has not be touched for a while and so decide if it needs to be unblocked, is worth keeping in the backlog or if it needs to remain in the current iteration. The oldest, most stale work items will appear from left to right. 

### Average Work In Progress (WIP) Per Week
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/WWIBD%201.png)

_What is this chart?_ 

This chart shows the average number of items that were in-progress (state of Committed, Active, Pending or Resolved) each week.

_What is the intended behaviour?_ 

Stop starting, start finishing! Focus on the trend and the direction it's heading in, ideally this should be downwards or flat over time (provided the number is not too high!). Compare this to your WIP limits on your columns and overall system (the sum of all the WIP limits on your board).

### Cumulative Flow
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/WWIBD%201.png)

_What is this chart?_ 

The Cumulative Flow chart summarises the behaviour of the system over time, highighting trends in the rates of the different states of work.

_What is the intended behaviour?_ 

Use this chart to highlight bottlenecks and delays that can help the team in making system level improvements. 


## FAQs

### How is lead time/cycle time calculated?
Lead time measures the total time elapsed from the creation of work items to their completion. Cycle time measures the time it takes for your team to complete work items once they begin actively working on them. 
The following diagram illustrates how lead time differs from cycle time in the context of Azure DevOps.

![](https://docs.microsoft.com/en-us/azure/devops/report/dashboards/_img/cycle-lead-time-concept-intro.png?view=azure-devops)

Lead time is calculated from work item creation to entering a completed state. Cycle time is calculated from a work item first entering an In Progress state to entering a Completed state.

### Why don’t you have velocity in this dashboard?
Velocity (sum of effort/story points) is a metric that is easily abused/gamed and, through my years as a practitioner, I’ve found it to be pretty useless as a metric. It forces teams to focus too much on ‘getting our points up’ or just artificially inflating estimates and thus ‘increase velocity’. Countless studies (including my own) have proven that there is little/no correlation in points estimation, and that it is no better than using count of items (otherwise known as Throughput). Plus, Senior Managers and Executives don’t want to hear about story points, they want a language that makes sense, not some obscure voodoo :) This dashboard is all centred on flow and transparency, in a language that is simpler to digest, hence why velocity is excluded.

### Can I add sprint/iteration data?
Sprint/iteration data is not included by default (Agile ≠ Scrum) within the dashboard, however the Iterations table can be added, like so: 

![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Iterations%20Data.png)

Once added you can then add a sprint/iteration filter to your charts.

### Can I add technical data?
Technical data (builds, releases, pipelines, etc.) is available in v3.0 of the Odata API. However, in their current format I’ve found it to be limited in the value it can bring. You can bring them in as additional tables if you wish (follow steps 1-6 for how to do this)

![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Technical%20Data.png)

However if you’re looking for things such as the DORA software delivery performance metrics (Lead time for changes, Deployment frequency, Time to restore service, Change failure rate) these are unfortunately not _currently_ available.

### But don’t we need lots of data for forecasting?
This isn’t actually true, and a common myth:
* With 5 samples we are confident that the median will fall inside the range of those 5 samples, so that already gives us an idea about our timing and we can make some simple projections
									_Actionable Agile Metrics For Predictability_

* With 11 samples we are confident that we know the whole range, as there is a 90% probability that every other sample will fall in that range (see the German Tank Problem). Knowing the range of possible values drastically reduces uncertainty
												_German Tank Problem_


### How can I add/remove/modify the percentiles?
To do this there is a slight hack/workaround needed!
1) Change the _Cycle Time (Calendar Days)_ under Y-Axis to be _Sum_ or _Count_
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Percentiles%201.png)

2) Go to the Analytics pane
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Percentiles%202.png)

3) Expand the percentiles section and modify as necessary
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Percentiles%203.png)

4) Go back to the chart layout/fields - change Sum or Count back to Don’t Summarise
![](https://raw.githubusercontent.com/nbrown02/FlowViz/main/Screenshots/Percentiles%204.png)

### How I do I change the forecasting inputs/outputs?
Changing the forecasting visuals is relatively simple to do. Reasons for this could be if you don’t have ‘enough’ data yet but have a reasonable amount, or if you need to "throw away" old data. Just change the 'Input data range' number for the number of weeks worth of data you do want to use. Watch the % stability though! 