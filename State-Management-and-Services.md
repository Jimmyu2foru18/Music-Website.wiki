## State Management and Services

### Shared State with React Context API

Common patterns include:

- Defining context interfaces describing:
  - State shape
  - Actions for updating state
- Providing contexts at the top level via providers
- Accessing data with `useContext` or custom hooks

**Benefits:**

- Eliminates prop drilling
- Centralizes state update logic
- Improves maintainability and clarity

---

### Service Modules for Data and API Interaction

Service modules:

- Retrieve and transform music data
- Abstract HTTP and API logic from components
- Allow switching between mock and live data sources

Typical responsibilities:

- Fetching lists of music items
- Fetching detailed metadata
- Integrating with external providers via environment configuration

---
