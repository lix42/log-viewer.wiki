# Requirements

* Giving a list of event items, each item has a `_time` property, the value of which is a timestamp.
* Render a 2D graph, where the y-axis is the count of events, and the x-axis is time.
* render vertical bar at the graph, to show the count at each time bucket.

# Goals

* Render the timeline graph
* Keep it simple, and get it done as soon as possible

# Non-goals

* Do not take user input to customize the scope
* No customization

# Data flow

Because there is no user input for the timeline, the component must decide the range of x/y axis by itself. We can do it based on the input data. Since the data will come in on time (because of streaming response and JSON parsing), we must update the calculation result on the data update. But first, let's figure out the initialization calculation.

1. Event count on every second, and record the min/max of the timestamps
```
{_time: number, ...rest}[] => {data: Map<number, number>([_time, count]), minTime: number, maxTime: number};
```
Time complexity `O(n)`, This is optional. If we don't change the bucket width. But this is good to have, and we can pay this cost.

2. Detect the count of bars and the width of each bar based on view size
  1. Measure component size with `getBoundingClientRect()`
  2. Component width - margin = viewWidth
  3. viewWidth / barWidth = count of bars
  4. (maxTime - minTime) / countBars = widthOfEachBar

3. Calculate the value of each bar and decide the min/max of the value
  1. Create backets as an array
  2. go through the Map of {time, count}
  3. index = (time - minTime) / barWidth
  4. buckets[index] += count

4. Decide the scope of the x/y axis
  1. The x axis should be a little wider than the min/max time. It may be minTime - barWidth to maxTime + barWidth
  2. The y axis could be 0 to max of buckets, or it could be 2/3 min of buckets to max of buckets. We may change it based on the diff between min and max. For example (max - min) / min > 0.2, then use zero as the baseline.

# UI rendering

Using canvas or vector graph to render the chart would have performance benefits or even more flexibility. However, there is a learning curve, and it will take extra time.

Given the time limit, I would use HTML elements to draw the graph.

![image](https://github.com/user-attachments/assets/f0a045a7-c5d7-424f-83cf-32690cc7c5d2)

# A11Y

Screen reader should read something like:
```
19:00 - 19:30: count 532
19:30 - 20:00: count 481
```