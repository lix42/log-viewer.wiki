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

High-level architecture
![image](https://github.com/user-attachments/assets/fc014edf-2e6a-4316-bb1d-03804b49e655)

## Controller

The Controller should send out requests, check if there is an update from the local storage, parse the data from the streaming response or the local storage data, and feed/update the data to the UI layer.

It could be put into a hook.

## Local cache

To achieve better performance, we can leverage a local storage-based cache. We should take care of a few things:
* How can stale data be detected? We need to double-check the response. If we cannot tell the version of the server response at the very beginning of the response, we may not use a local storage-based cache.
* Even with local storage, the huge data may still block the UI update. So, we have to save the data in chunks and use a scheduler (requestIdleCallback or similar) to read it piece by piece.

## LogList

Given the huge amount of data, we definitely need a visualization list. However, implementing it requires a detailed design.

## Timeline

There should be a controller to decide the range, both the time and the count, based on the coming data.

We also need a UI viewer to render the chart. To keep it simple, we may keep using the HTML elements to render it.

Must consider A11Y and responsive design.
