# Requirements

## Functional Requirements

1. Log File Retrieval

* The application must fetch log data from a given URL in NDJSON format.
* Log entries should be displayed as soon as they are received, without waiting for the entire file to download.

2. Log Entry Display

* Display log entries in a table format with two columns:
  * Timestamp: Display _time property formatted in ISO 8601.
  * Log Event: Display the full event as single-line JSON.

3. Expandable Rows

* Each log entry should be expandable/collapsible.
* When expanded, the log entry should be formatted as multiline JSON, with each property on a new line.

## Non-Functional Requirements

1. Performance

* Minimize external dependencies to improve loading time.

2. Scalability

* Efficiently handle large log files by rendering entries progressively.
* Avoid memory-intensive operations that may degrade performance.

# Architecture

Ideally, we need a full-stack architecture. There should be a service to deal with the raw data. The backend service should do the following:
* Read the whole log, cache the result, and provide pagination API.
* Parse the data and organize the logs in buckets by time, so we can render the timeline without dealing with the whole data at the front end.
* Index the data and prepare it for searching and filtering.

Given the time limitation, we'll use a frontend only solution to solve this problem for now.

High-level architecture
![image](https://github.com/user-attachments/assets/686a4be8-83d1-4908-974a-ce12bd2d4fa4)


## Controller

The Controller should send requests, check for updates from the local storage, parse the data from the streaming response or the local storage, and feed/update the data to the UI layer.

It could be put into a hook.

## Data store

We should deal with the downloaded data and put them into a store. The data store will be the source of the truth for the list view and the time line view.

~To achieve better performance, we can leverage a local storage-based cache. We should take care of a few things:
* How can stale data be detected? We need to double-check the response. If we cannot tell the version of the server response at the very beginning, we may not use a local storage-based cache.
* Even with local storage, the huge data may still block the UI update. So, we have to save the data in chunks and use a scheduler (requestIdleCallback or similar) to read it piece by piece.~

## LogList

Given the huge amount of data, we definitely need a visualization list. However, implementing it requires a detailed design.

## Timeline

There should be a controller to decide the range, both the time and the count, based on the coming data.

We also need a UI viewer to render the chart. To keep it simple, we can use HTML elements to render it.

Must consider A11Y and responsive design.

# Data model

## Sting list vs Object list

The list view shows the string as the item content. This implies that the ListItem component can take the raw string as a prop and render it. This approach has a little performance benefit because we'll move JSON parsing into the ListItem component. If we use a virtualization list, we may not need to render the whole list but just a part of it. So, the items out of the screen need not parse the string.

However, there are two reasons that we should not use the raw strings in the global data store:
* Looking closer at the example UI, the string rendered in the list is not the raw string. It converts the property `_time` to `time`, and its value is an ISO string, not a number. So it means the `ListItem` component should not render the raw string directly. (Although we'll still have the performance benefit from lazy parsing JSON string)
* More importantly, the `TimeLine` component needs the `time` property of every log. So to render the `TimeLine`, we need to parse all the logs, even if they are not in the current viewpoint.
* If we want to add a searching/filtering ability, we also need to use the object list option.

*To be noted, if we have the backed service described before, then the string list in the global store may have the performance benefit since the lazy parsing.*

## Log ID

Unfortunately, there is no ID for each log entry in the response. If we can control the source, we should definitely add the ID. 

For now, we could use `${etag}-${index}` as the ID

## First rendering

There are a few processes on the critical rendering path. Aside from the standard ones (e.g., loading JS), there is a data flow along this path.
![image](https://github.com/user-attachments/assets/d9d4d698-c8b5-4e4a-bde0-b8a1950c532f)
To optimize the initial rendering, we must run these steps concurrently and execute the later steps as early as possible.

We can leverage streaming responses to read the data even before data fetching is completed. Is there anything else we can do?

In modern React, calling `setData` doesn’t necessarily trigger rendering immediately, especially if the state change originates from a low-priority task, such as data fetching. In our case, since we'll continue reading the stream and updating the state, React may not initiate rendering right away.

To avoid this, we can wait a brief moment after setting the data so that React can render the existing parts.

Similarly, we might encounter the same issue when parsing the downloaded data. In this scenario, after the first chunk of data is parsed, we can utilize `requestIdleCallback` (or a polyfill) to parse the subsequent data.

These changes will optimize the initial rendering, but they may introduce two additional issues:
* It could lead to more UI updates after the first rendering.
* It may delay the final completion time.

For the first issue, we can use React transitions (useDeferredValue) to reduce re-renders, which may cancel a pending rendering when a new state update is ready.

Regarding the second issue, it may actually affect updates on the timeline component. Therefore, we should consider a smarter approach to delay decoding. We might need more experience to enhance the user experience.

