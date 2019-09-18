# Shallow Rendering API
Shallow rendering is useful to constrain yourself to testing a component as a unit.

# Static Rendering API
Use enzyme's render function to generate HTML from your React tree and analyze the resulting HTML structure.

# Full Rendering API (mount(...))
Is ideal when you have components that may interact with DOM APIs or need to test components that are wrapped in higher order components.

# Snapshot Testing
Useful when you want to make sure your UI doesn't change unexpectedly. A typical case renders a UI component, takes a snapshot, then compares it to the reference snapshot file stored.