# Datalayer at the Backend

This is the most important future work to address. We should implement a backend service to manage the data. It should do the following:
* Fetch the data.
* Index the data.
* Prepare the data for the timeline, such as calculating counts per 10 seconds, 1 minute, 10 minutes, 30 minutes, etc.
* Provide an API to return data with pagination.
* The API should include parameters for filtering.
* It should also offer an API for timeline data.
* The default timeline data can be returned with the event data on the first page.
* Poll data in the background and use WebSocket/SSE to notify the frontend.

# Improve the virtualization list resource usage

Currently, the app's most significant resource usage is the HTML elements in the LogList when the user scrolls down a long way.

We could address this issue with a UX change; for instance, if the logs are very lengthy, we should only show examples since no one really looks at 5000+ logs one by one.

Additionally, we might resolve this by replacing the elements that have scrolled out of view. See the doc https://github.com/lix42/log-viewer/wiki/Virtualization-List

# Reimplement Timeline

The timeline should be implemented with canvas, SVG, or other fast rendering technology to provide high-performance interactivity.

# Extra features

We should allow users to change the data source, set the time range, apply filters, and search the data. Users should be able to customize the timeline, or the timeline should be updated automatically when they change the data range. However, we should implement these changes only after the backend service is ready.

# Scan the TODO comments left in the code.