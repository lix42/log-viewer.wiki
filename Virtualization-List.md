# Reason

Too many rendered elements will significantly affect the browser's performance. We must control the number of rendered items.

# Goals
* Render only the minimal required elements
* Load more items while scrolling
* Unload items when they scroll off the screen

# One decision

Implementation: Absolute positioning vs. static positioning

## Absolute positioning
Each item uses `position: absolute;` and `top: xxxpx` for placement.

Pro:
* Removing elements won't affect the position of other elements
* Knowing the position of each item will enable us to identify which elements to monitor for loading/unloading

Con:
* Expanding an item will impact the positioning of all its subitems, making it difficult to calculate and update

## Static positioning

Allow the browser to layout the elements

Pro:
* It would be easier to expand items

Con:
* Must use the onScroll event to load/unload
* Unloaded elements must render a placeholder and cannot be fully removed from the HTML.

# Conclustion

In the long term, I believe absolute positioning would provide a better solution. However, due to time constraints, we will use static positioning for now.