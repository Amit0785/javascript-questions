# React.js Interview Questions and Answers

**Experience level:** Approximately 5 years

**Coverage:** React fundamentals, hooks, rendering, performance,
architecture, state management, JavaScript, browser concepts, routing,
testing, accessibility, security, scenarios, and practical coding.

## How to use this guide

-   Answer each question aloud in 1--2 minutes, then expand with a real
    project example.
-   For scenario questions, explain the symptom, investigation, root
    cause, fix, measurement, and trade-off.
-   Be ready to write code for hooks, array transformations, API
    handling, and component design.
-   Version-sensitive behavior can change; verify details against the
    React documentation for the version used by the role.

**Total questions: 138**

## React Fundamentals

### 1. What is React, and why is it used?

React is a JavaScript library for building user interfaces. It lets
developers compose screens from reusable components and describe how the
UI should look for a given state. React efficiently updates the DOM when
state or props change, and its ecosystem supports routing, data
fetching, testing, and application architecture.

### 2. What are the main features of React?

Core ideas include declarative UI, component composition, one-way data
flow, reusable components, state and props, hooks, and reconciliation.
Modern React also supports concurrent rendering capabilities, Suspense,
streaming server rendering, and server components in supported
frameworks.

### 3. What is JSX?

JSX is a syntax extension that lets you write markup-like expressions
inside JavaScript. It is transformed into JavaScript calls that create
React elements. JSX is optional, but it makes component structure easier
to read.

### 4. What is the difference between a React element and a component?

A component is a function or class that describes part of the UI. An
element is the lightweight object produced when JSX or createElement
describes a particular component or DOM node with its props. Components
can return elements.

### 5. What is the Virtual DOM?

It is a common shorthand for React's in-memory description of the UI.
When a render occurs, React creates a new element tree and reconciles it
with the previous tree to determine the required host updates. It is not
automatically faster than every direct DOM operation; the benefit is
predictable declarative updates and React's optimization model.

### 6. What is reconciliation?

Reconciliation is React's process of comparing the previous and next
element trees and deciding what should be preserved, updated, inserted,
or removed. Element type, position, and keys influence whether component
state is preserved.

### 7. What is the difference between props and state?

Props are inputs supplied by a parent and should be treated as read-only
by the receiving component. State is data owned by a component and
updated through React state APIs. A state update schedules a render;
changing a local variable does not.

### 8. Why should React state be treated as immutable?

Immutable updates let React and developers reason about changes through
new object or array references. Mutating existing state can make updates
difficult to detect, cause stale UI, and create bugs shared across
components. Use spread, map, filter, or a suitable immutable update
helper.

### 9. What is one-way data flow?

Data normally flows from parent to child through props. A child
communicates changes by calling callback props supplied by the parent.
This makes ownership and update paths easier to trace.

### 10. What is component composition?

Composition means building complex interfaces by combining smaller
components and passing elements or components through props such as
children. It often avoids deep inheritance and produces reusable,
focused UI pieces.

### 11. What are controlled and uncontrolled components?

A controlled form input gets its value from React state and reports
changes through an event handler. An uncontrolled input keeps its
current value in the DOM and is usually accessed through a ref.
Controlled inputs are useful for validation and synchronized UI;
uncontrolled inputs can be simpler for basic forms.

### 12. What are keys in React, and why are they important?

Keys give sibling elements stable identities during reconciliation,
especially in lists. They help React match items across insertions,
deletions, and reordering. Use stable unique IDs from data; array
indexes can cause state or input values to attach to the wrong item when
a list changes.

### 13. Can array indexes be used as keys?

Only when the list is static and items will never be reordered,
inserted, or removed. In dynamic lists, index keys can cause incorrect
state preservation and unnecessary DOM work. Prefer stable IDs.

### 14. What is the children prop?

children contains the content placed between a component's opening and
closing tags. It enables wrapper, layout, modal, and composition
patterns without hard-coding the nested UI.

### 15. What are fragments?

Fragments group multiple elements without adding an extra DOM node. Use
\<\>...\</\> for simple cases or React.Fragment with a key when
returning keyed fragment groups from a list.

## Hooks and Component Lifecycle

### 16. What are React Hooks?

Hooks are functions that let function components use React features such
as state, context, refs, effects, and memoization. They allow logic to
be reused through custom hooks without class components.

### 17. What are the Rules of Hooks?

Call Hooks only at the top level of React function components or custom
hooks, not inside loops, conditions, or nested functions. Call them in
the same order on every render so React can associate hook state
correctly.

### 18. Explain useState.

useState adds local state to a function component. It returns the
current state and a setter. Calling the setter schedules a render; when
the next value depends on the previous value, use the functional form,
such as setCount(c =\> c + 1).

### 19. When should you use the functional state update form?

Use it when the next state depends on the previous state, particularly
when multiple updates may be queued or callbacks may hold an older
render's value. The updater receives the latest pending state.

### 20. Explain useEffect.

useEffect synchronizes a component with external systems after a commit,
such as subscriptions, timers, browser APIs, or network connections.
Return a cleanup function to undo the setup. Do not use effects for
values that can be calculated during render.

### 21. What does the dependency array in useEffect do?

It tells React which reactive values used by the effect determine when
it must re-synchronize. No array means after every commit; an empty
array means the effect has no reactive dependencies; a populated array
reruns when a dependency changes by Object.is comparison. Include all
reactive values used by the effect.

### 22. What is the cleanup function in useEffect?

Cleanup runs before an effect re-runs with changed dependencies and when
the component is removed. Use it to unsubscribe, clear timers, abort
requests, or detach listeners. Cleanup prevents leaks and stale work.

### 23. Why can useEffect run twice in development?

React Strict Mode may intentionally perform an extra setup-and-cleanup
cycle in development to expose effects that are not correctly
reversible. This is a development check, not the normal production
behavior.

### 24. What is the difference between useEffect and useLayoutEffect?

useEffect generally runs after the browser has had a chance to paint.
useLayoutEffect runs after DOM mutations but before paint, so it is
appropriate for layout measurement or synchronous visual correction.
Prefer useEffect unless pre-paint work is required.

### 25. What is useRef?

useRef returns a stable object whose current property persists across
renders. It can hold DOM references or mutable values that do not need
to trigger rendering, such as timer IDs. Updating ref.current does not
cause a render.

### 26. How can you store a previous prop or state value?

Use a ref updated in an effect when the previous committed value is
needed. Alternatively, derive the comparison during render when
appropriate. Avoid adding state solely to mirror props unless there is a
clear independent state requirement.

### 27. Explain useMemo.

useMemo caches the result of a calculation between renders while
dependencies remain unchanged. Use it for measured expensive
calculations or to preserve a value identity when that identity matters.
It is a performance optimization, not a correctness guarantee.

### 28. Explain useCallback.

useCallback caches a function identity while dependencies remain
unchanged. It can help when passing callbacks to memoized children or
when a stable function is required by another hook. It does not make the
function's execution itself faster.

### 29. What is useReducer, and when would you use it?

useReducer manages state through a reducer function that receives the
current state and an action and returns the next state. It is useful
when transitions are complex, related fields change together, or actions
make state updates easier to test and understand.

### 30. What is useContext?

useContext reads the nearest matching context value above a component.
It is useful for shared values such as theme, locale, or authenticated
user information. Frequent broad context updates can cause many
consumers to render, so split contexts or use a state library when
needed.

### 31. What are custom hooks?

Custom hooks are functions whose names start with use and that compose
built-in hooks to reuse stateful logic. They share behavior, not a
single state instance; each call normally has its own hook state.

### 32. What is useId?

useId generates stable IDs suitable for associating accessibility
attributes such as label and input IDs. It should not be used to
generate list keys; keys should come from the data.

### 33. What is useTransition?

useTransition marks state updates as non-urgent so React can keep urgent
interactions responsive while rendering the transition. It returns a
pending flag and a function that starts the transition.

### 34. What is useDeferredValue?

useDeferredValue lets a part of the UI lag behind a rapidly changing
value, allowing urgent updates such as typing to remain responsive. It
does not debounce network requests by itself.

### 35. How do class lifecycle methods map to hooks?

Mount/update/unmount logic is not mapped one-to-one to a single hook.
Effects synchronize with external systems and clean up; render-time
calculations belong in render. A common pattern is useEffect for setup
and cleanup, but the mental model is synchronization rather than
lifecycle imitation.

## Rendering, Performance and Architecture

### 36. What causes a React component to re-render?

A component renders when its state changes, its parent renders, a
consumed context value changes, or an external store subscription
signals an update. A render does not necessarily mean the DOM changes;
reconciliation determines whether host updates are needed.

### 37. What is React.memo?

React.memo can skip rendering a function component when its props
compare equal, using shallow Object.is comparisons by default. It is
useful for expensive components with stable props, but can add overhead
and does not block updates from the component's own state or context.

### 38. What is the difference between React.memo, useMemo, and useCallback?

React.memo memoizes a component render based on props. useMemo memoizes
a calculated value. useCallback memoizes a function identity. Use them
only when they address a measured or understood rendering cost.

### 39. How do you identify performance bottlenecks?

Use React DevTools Profiler to find components that render often or take
significant time. Measure browser performance and network activity,
reproduce realistic workloads, inspect large lists and expensive
calculations, and optimize the actual bottleneck rather than guessing.

### 40. How do you optimize a large list?

Use stable keys, paginate or virtualize long lists, keep row components
focused, avoid recreating expensive props unnecessarily, and use
windowing libraries such as react-window when appropriate. Also consider
server-side filtering and pagination.

### 41. What is list virtualization?

Virtualization renders only the visible portion of a long list plus a
small overscan region. It reduces DOM node count, memory use, and
rendering work. It requires attention to item sizing, accessibility, and
scroll behavior.

### 42. What is batching in React?

Batching groups multiple state updates so React can process them in
fewer renders. Modern React batches updates in more situations than
older versions, including many asynchronous contexts. Do not rely on
every setter producing an immediate render.

### 43. What is concurrent rendering?

It is React's ability to prepare, pause, resume, or abandon rendering
work so urgent updates can remain responsive. It is an implementation
capability used by features such as transitions; it does not mean
JavaScript executes on multiple threads.

### 44. What is Fiber?

Fiber is React's internal reconciliation architecture. It represents
work as units that can be prioritized and scheduled, enabling
interruptible rendering and features such as concurrent rendering. It is
an implementation detail, not an API developers manipulate directly.

### 45. What is Suspense?

Suspense lets a component tree show a fallback while a supported child
is not ready, such as code loaded with lazy. Frameworks can integrate it
with data fetching and streaming. A normal fetch started in useEffect
does not automatically activate Suspense.

### 46. What is code splitting?

Code splitting divides an application bundle into smaller chunks loaded
when needed. React.lazy and dynamic import can split component code,
while route-level splitting can reduce initial download and parse time.

### 47. How do you use React.lazy?

React.lazy(() =\> import('./Component')) loads a component on demand.
Render it beneath a Suspense boundary with a meaningful fallback. Handle
loading failures with an error boundary and an appropriate retry or
recovery experience.

### 48. What are error boundaries?

Error boundaries catch rendering errors in descendant components and
show fallback UI. They do not catch errors in event handlers, ordinary
asynchronous callbacks, server rendering, or errors thrown by the
boundary itself. Use try/catch and request-level handling for those
cases.

### 49. What is the difference between render and commit phases?

During render, React calculates what the UI should look like and may
repeat or abandon that work. During commit, React applies the completed
changes to the host environment and runs relevant commit-phase work.
Avoid side effects during render.

### 50. What is hydration?

Hydration attaches React's behavior to HTML that was already rendered on
the server. The client expects the initial render to match the server
markup. Mismatches can cause warnings and extra work; avoid using
different initial values on server and client.

### 51. What causes hydration mismatch?

Common causes include reading window or localStorage during the initial
render, time- or random-dependent output, locale differences, invalid
HTML nesting, and server/client data differences. Make the initial
output deterministic and defer browser-only behavior until after
hydration.

### 52. What is the difference between CSR, SSR, and SSG?

CSR renders primarily in the browser after JavaScript loads. SSR
generates HTML on the server for each request or render operation. SSG
generates pages ahead of time at build time. Frameworks can combine
these approaches by route or data requirement.

### 53. What is streaming server-side rendering?

Streaming SSR sends HTML in chunks as parts of the page become ready,
often coordinating with Suspense boundaries. It can improve time to
first content and let slower sections arrive later. Framework and
runtime support are required.

### 54. How do you prevent unnecessary renders?

Keep state close to where it is used, split components, avoid redundant
state, keep props stable when memoization is useful, split context by
update frequency, and virtualize large lists. Profile before and after
each change.

### 55. What is prop drilling, and how can you avoid it?

Prop drilling is passing data through many intermediate components that
do not need it. Options include composition, context for suitable shared
values, or a state-management library for complex shared state. Avoid
replacing every prop with global state.

## State Management, Data Fetching and Forms

### 56. When would you choose Context versus Redux?

Context is suitable for relatively stable shared values and modest state
needs. Redux Toolkit is useful when many parts of an application share
frequently updated state, transitions need to be explicit, middleware or
devtools are valuable, or predictable debugging is important. Choose
based on complexity, not fashion.

### 57. What is Redux?

Redux is a predictable state container based on a single store, actions
describing events, and reducers calculating the next state. State
changes flow through dispatched actions rather than arbitrary direct
mutation.

### 58. What is Redux Toolkit?

Redux Toolkit is the recommended way to write Redux. It provides
configureStore, createSlice, createAsyncThunk, RTK Query, and sensible
defaults. It uses Immer internally so reducer code can use mutation-like
syntax while producing immutable updates.

### 59. What is a Redux slice?

A slice groups a feature's state, reducer logic, and generated action
creators. It helps organize state by domain, such as authentication,
cart, or notifications.

### 60. What is middleware in Redux?

Middleware sits between dispatching an action and the reducer. It can
handle logging, asynchronous workflows, analytics, and other
cross-cutting behavior. Examples include thunk middleware and custom
middleware.

### 61. What is RTK Query?

RTK Query is a data-fetching and caching tool included with Redux
Toolkit. It generates query and mutation hooks, manages loading/error
states, caches responses, and supports invalidation and refetching.

### 62. How do you handle API loading, success, and error states?

Model the request lifecycle explicitly, ideally with a data-fetching
library or a consistent state shape. Show loading feedback, handle empty
and error states, validate responses, and provide retry or recovery
where appropriate.

### 63. How do you avoid race conditions in API requests?

Cancel obsolete requests with AbortController when supported, or track
request IDs and ignore stale responses. For search-as-you-type, debounce
input and ensure an older response cannot overwrite a newer result.

### 64. What is debouncing?

Debouncing delays execution until a specified quiet period has passed.
It is useful for search input and resize handlers. Clear the previous
timer when a new event arrives and clean it up when the component
unmounts.

### 65. What is throttling?

Throttling limits a function to run at most once per time interval. It
is useful for scroll or pointer events where periodic updates are
sufficient. Debouncing waits for inactivity; throttling enforces a rate
limit.

### 66. How do you manage authentication in a React application?

Use a secure server-side session or appropriately protected token
strategy, keep sensitive credentials out of URLs and logs, handle
refresh and expiry, protect routes as a UI convenience, and always
enforce authorization on the server. For browser apps, consider
HttpOnly, Secure, SameSite cookies where the architecture permits.

### 67. How do you handle token refresh?

Centralize refresh behavior in the API layer, prevent multiple
simultaneous refresh calls where practical, retry eligible requests
once, and clear the session if refresh fails. Avoid infinite retry loops
and ensure refresh tokens are stored and transmitted securely.

### 68. How do you build protected routes?

Check the application's authentication state before rendering protected
content and redirect or show a loading state while it is being resolved.
Treat this as navigation behavior only; backend APIs must independently
authorize every request.

### 69. How do you handle forms in React?

For small forms, controlled inputs and local state may be enough. For
larger forms, use a form library such as React Hook Form or Formik with
schema validation. Provide accessible labels, field-level errors,
submission feedback, and server-side validation.

### 70. What is the difference between client-side and server-side validation?

Client-side validation improves feedback and usability but can be
bypassed. Server-side validation is mandatory for security and data
integrity. Apply the same business rules on the server and treat client
validation as assistance.

### 71. How do you upload files in React?

Use an input of type file, validate file type and size on both client
and server, and send the file using FormData for multipart uploads. Show
progress when supported, handle failures, and avoid trusting the file
name or MIME type supplied by the browser.

### 72. How do you implement pagination?

Use page/limit or cursor-based parameters in the API, track loading and
error state, and reset or preserve pagination consistently when filters
change. Cursor pagination is often more robust for frequently changing
datasets.

### 73. What is optimistic UI?

Optimistic UI updates the interface before the server confirms a
mutation, then reconciles with the response. If the request fails, roll
back or show a recovery action. Use it where the operation is likely to
succeed and rollback behavior is clear.

### 74. How do you cache API data?

Use a query cache such as RTK Query, TanStack Query, or a framework data
layer. Define freshness, invalidation, refetch, and persistence rules
based on the data. Avoid maintaining duplicate copies of the same server
state in unrelated stores.

## JavaScript and Browser Concepts

### 75. Explain the JavaScript event loop.

The event loop coordinates the call stack with queued work. Synchronous
code runs on the stack; tasks and microtasks are processed according to
scheduling rules. Promise callbacks run as microtasks, generally before
the next task such as a timer callback.

### 76. What is the difference between var, let, and const?

var is function-scoped and can be redeclared. let and const are
block-scoped and have a temporal dead zone before initialization. const
prevents reassignment of the binding, but does not make an object
immutable.

### 77. What is a closure?

A closure is a function together with access to the lexical environment
in which it was created. Closures are useful for callbacks, private
state, and custom hooks, but can retain references longer than intended.

### 78. What is hoisting?

JavaScript processes declarations before executing code in their scope.
Function declarations are available before their position; var is
initialized to undefined; let and const are in a temporal dead zone
until initialized.

### 79. What is the difference between == and ===?

== performs type coercion for many comparisons, while === compares
without coercing types. Prefer strict equality for predictable behavior
unless coercion is explicitly intended.

### 80. What is the difference between null and undefined?

undefined commonly indicates a missing or not-yet-assigned value. null
is an intentional absence value. Their exact behavior differs in
equality and type checks, so use explicit checks appropriate to the API.

### 81. What are promises?

A Promise represents the eventual success or failure of an asynchronous
operation. It can be pending, fulfilled, or rejected and is commonly
consumed with then/catch/finally or async/await.

### 82. What is async/await?

async/await is syntax built on promises that makes asynchronous control
flow easier to read. Use try/catch for failures and remember that
awaiting one request at a time is different from running independent
requests concurrently with Promise.all.

### 83. What is the difference between Promise.all and Promise.allSettled?

Promise.all fulfills when all inputs fulfill and rejects as soon as one
rejects. Promise.allSettled waits for every input to settle and returns
each outcome. Choose based on whether partial results are useful.

### 84. Explain map, filter, and reduce.

map transforms each item into a new array; filter keeps items matching a
predicate; reduce combines items into one accumulated result. They are
useful for declarative data transformations and should not mutate shared
input data.

### 85. What is event delegation?

Event delegation attaches a handler to a common ancestor and uses event
bubbling to handle events from descendants. It can reduce listener count
for dynamic lists. Check event.target and currentTarget carefully.

### 86. What is event bubbling and capturing?

Capturing travels from the outer ancestors toward the target; bubbling
travels from the target back through ancestors. DOM listeners can select
a phase. React provides a consistent event system with capture handlers
using the Capture suffix.

### 87. What is CORS?

Cross-Origin Resource Sharing is a browser-enforced mechanism controlled
by server response headers that determines whether scripts from one
origin can access responses from another. It is not authentication and
should be configured on the server.

### 88. What is localStorage versus sessionStorage versus cookies?

localStorage persists until cleared; sessionStorage is scoped to a tab
session; cookies can be sent automatically with matching HTTP requests
and support attributes such as HttpOnly, Secure, and SameSite. Choose
based on security and lifecycle needs.

### 89. What is XSS, and how do you prevent it?

Cross-site scripting occurs when untrusted content executes as script in
a user's browser. Avoid injecting raw HTML, escape or sanitize untrusted
content, use safe rendering patterns, deploy a suitable Content Security
Policy, and protect sensitive session credentials.

### 90. What is CSRF?

Cross-site request forgery tricks a browser into sending an
authenticated request to a site. Defenses include SameSite cookies,
anti-CSRF tokens, origin checks, and appropriate request design. XSS can
undermine many CSRF defenses.

### 91. What is the difference between debounce and setTimeout?

setTimeout schedules a callback after a minimum delay. Debouncing is a
pattern that repeatedly resets a timeout so the callback runs only after
events stop arriving for the chosen interval.

### 92. What is a shallow copy versus deep copy?

A shallow copy duplicates only the outer object or array; nested
references remain shared. A deep copy duplicates nested data too,
subject to supported types and cycles. Prefer targeted immutable updates
rather than blindly deep-cloning state.

### 93. What is the difference between synchronous and asynchronous code?

Synchronous code executes in sequence and blocks the current call stack
until it completes. Asynchronous operations allow other work to proceed
while waiting for events such as network or timer completion.

## Routing, Testing, Accessibility and Security

### 94. What is client-side routing?

Client-side routing updates the displayed view based on the URL without
requiring a full document navigation for every route. A routing library
handles route matching, navigation, nested layouts, and route
parameters.

### 95. How do you pass route parameters?

Define dynamic route segments and read them through the router's
parameter APIs. Validate and encode values appropriately, and do not
trust route parameters for authorization.

### 96. What is lazy loading at route level?

It loads a route's component code only when that route is needed,
usually through dynamic imports and a Suspense boundary. It reduces
initial bundle size but introduces loading and chunk-failure states to
handle.

### 97. What is unit testing in React?

Unit testing verifies a small unit of behavior, such as a utility or
component, in isolation or with controlled dependencies. React Testing
Library encourages tests that interact with the UI as a user would.

### 98. What is React Testing Library?

It is a testing library that encourages querying and interacting with
components through accessible, user-facing behavior rather than
implementation details. Common tools include getByRole, findByText, and
user-event.

### 99. What should you test in a React component?

Test visible behavior: rendering, user interactions, validation, loading
and error states, accessibility semantics, and important conditional
paths. Avoid tests that merely assert internal hook calls or private
implementation details.

### 100. What is the difference between getBy, queryBy, and findBy?

getBy queries synchronously and throws if no match exists. queryBy
returns null when no match exists, useful for asserting absence. findBy
returns a promise and waits for an element to appear asynchronously.

### 101. How do you mock API calls in tests?

Mock the network boundary with tools such as Mock Service Worker or mock
the relevant service module. Test success, failure, loading, and edge
cases without depending on a live backend.

### 102. What is snapshot testing?

Snapshot testing records a serialized output and compares later output
against it. It can catch unexpected changes but can become noisy and
does not prove user-visible behavior is correct. Keep snapshots focused
and review updates carefully.

### 103. What is accessibility in React applications?

Accessibility means making the interface usable by people with different
abilities and assistive technologies. Use semantic HTML, keyboard
support, visible focus, labels, appropriate names and roles, sufficient
contrast, and meaningful error announcements.

### 104. Why should you prefer semantic HTML?

Semantic elements communicate meaning and built-in behavior to browsers
and assistive technologies. A real button supports keyboard interaction
and focus behavior by default, unlike a clickable div that requires
extra work.

### 105. How do you make a modal accessible?

Give it an accessible name, manage focus when it opens, keep keyboard
focus within the modal while active, support Escape where appropriate,
make background content unavailable to interaction, and restore focus
when it closes.

### 106. How do you handle environment variables?

Use the build tool's documented environment-variable mechanism and
separate development, test, and production configuration. Anything
embedded in a browser bundle is public; never place secrets such as
private API keys there.

### 107. How do you improve frontend security?

Validate on the server, encode or sanitize untrusted content, use secure
session practices, apply least privilege, protect against XSS and CSRF,
keep dependencies updated, avoid exposing secrets, and use HTTPS.

### 108. How do you handle an application-wide error?

Use error boundaries for render failures, centralized API error handling
for request failures, and monitoring to capture actionable diagnostics.
Provide users with a useful fallback and a safe recovery path without
exposing sensitive internals.

## Advanced and Scenario-Based Questions

### 109. A child component re-renders on every parent render. How would you investigate?

First profile to determine whether the render is expensive. Check
whether the child actually needs to update, then inspect changing props
such as inline objects, arrays, and callbacks. Consider React.memo with
stable props, but do not optimize harmless renders.

### 110. A search box sends too many API requests. What would you do?

Debounce the input, cancel or ignore stale requests, set a minimum query
length if appropriate, and cache recent results. Keep loading and error
feedback responsive and ensure the latest query wins.

### 111. An API response arrives after the user navigates away. How do you handle it?

Abort the request with AbortController when supported and clean up the
effect. If cancellation is unavailable, track whether the result is
still relevant and ignore stale responses. Prefer a query library that
manages request lifecycles.

### 112. A component has a very large useEffect. How would you refactor it?

Identify each external synchronization responsibility and split
unrelated effects. Move pure calculations into render or memoized
selectors, extract reusable behavior into custom hooks, and ensure each
effect has accurate dependencies and cleanup.

### 113. A context update causes many components to render. How would you improve it?

Split context values by responsibility and update frequency, keep
providers near their consumers, avoid placing rapidly changing state in
a broad provider, and consider a selector-based store for complex shared
state.

### 114. A production page is slow on first load. What steps would you take?

Measure network, bundle, JavaScript parse/execute, rendering, and API
latency. Reduce unused code with route-level splitting and tree-shaking,
optimize images and fonts, cache assets, render useful content early,
and consider SSR or SSG when appropriate.

### 115. Users see stale data after a mutation. How would you fix it?

Ensure the mutation updates or invalidates the correct cache entries.
Verify query keys, entity IDs, and refetch behavior. If using optimistic
updates, reconcile with the server response and roll back on failure.

### 116. A form loses input when a list is reordered. What is a likely cause?

Unstable or index-based keys can cause React to associate component
state with the wrong list item. Use stable IDs from the data and ensure
the list's identity model is correct.

### 117. How would you structure a medium-to-large React application?

Organize by feature or domain, keep UI components and business logic
reasonably separated, centralize API clients and shared utilities,
define clear state ownership, and establish conventions for routing,
errors, testing, and styling. Avoid excessive abstraction before the
needs are clear.

### 118. How do you review a React pull request?

Check correctness, state ownership, effect dependencies and cleanup,
accessibility, error/loading/empty states, security, performance
implications, test coverage, naming, and consistency with project
architecture. Ask for measured evidence before accepting complex
optimizations.

### 119. How would you migrate a class component to a function component?

Identify state, lifecycle side effects, refs, context, and
error-boundary needs. Move state to hooks, express external
synchronization with effects and cleanup, and preserve behavior with
tests. Some class-only patterns, such as an error boundary
implementation, may still need a class or library.

### 120. How do you handle feature flags?

Keep flag evaluation centralized, define safe defaults, and avoid
scattering environment checks through components. Test both enabled and
disabled paths, monitor rollout, and remove obsolete flags after the
release.

### 121. How do you support multiple languages?

Use an internationalization library, externalize user-facing strings,
support pluralization and interpolation, format dates/numbers/currency
by locale, and account for right-to-left layouts. Avoid concatenating
translated sentence fragments.

### 122. How do you improve Core Web Vitals?

Improve LCP by prioritizing the main content and optimizing server
response and images; improve INP by reducing long tasks and expensive
event handlers; improve CLS by reserving space for images, ads, and
dynamic content. Measure real-user data as well as lab results.

### 123. What is the difference between authentication and authorization?

Authentication establishes who the user is. Authorization determines
what that authenticated user is allowed to do. Both must be enforced by
trusted backend services, not only by hiding frontend controls.

### 124. How do you handle browser refresh on a nested route?

Configure the web server or hosting platform to serve the application
entry document for client-side routes, while preserving real asset and
API paths. Without a fallback, a direct request to a nested route may
return 404.

### 125. How do you decide whether state belongs locally, globally, or on the server?

Keep ephemeral UI state local. Share state globally when multiple
distant features need coordinated access. Treat remote data as server
state and use a cache/query layer with clear invalidation rules rather
than copying it unnecessarily into global client state.

### 126. What would you monitor after deploying a React application?

Track JavaScript errors, failed API requests, Core Web Vitals, route
performance, user-impacting flows, and release/version information. Use
privacy-conscious telemetry and avoid collecting sensitive form or
authentication data.

### 127. Describe a challenging React performance issue and how you would explain the solution.

Use a concrete example: state the user-visible symptom, reproduce and
profile it, identify the actual bottleneck, explain the smallest
effective change, and quantify before/after results. Be honest about
measurements and mention trade-offs and regression tests.

### 128. How do you keep React knowledge current?

Follow official React and framework release notes, read migration
guides, build small experiments for new APIs, and validate changes
against production requirements. Distinguish stable APIs from
experimental features and avoid adopting tools solely because they are
popular.

## Practical Coding and Design Questions

### 129. How do you remove duplicate objects from an array by id?

Use a Map keyed by id: const unique = \[...new Map(items.map(item =\>
\[item.id, item\])).values()\]. This keeps the last object for each ID.
If the first should win, check whether the key already exists before
setting it.

### 130. How do you group an array of objects by a property?

Use reduce to build an object or Map keyed by the grouping property. For
each item, initialize a bucket if needed and push the item into it. A
Map is safer when keys are not simple strings.

### 131. How do you flatten a nested array?

For a known depth, use flat(depth). For arbitrary nested arrays, use
flat(Infinity) where supported, or write a recursive reducer. Consider
stack limits for extremely deep input.

### 132. How do you implement a reusable debounce hook?

Keep the timeout ID in a ref, schedule the callback after the delay,
clear the previous timeout on each change, and clear it on unmount.
Ensure the callback used is current, for example by updating a ref to
the latest callback.

### 133. How do you implement a reusable API hook?

Define a clear contract for data, loading, error, and refetch. Use
AbortController for cancellation, handle stale responses, and avoid
duplicating a mature query library unless the project has a reason to
own this abstraction.

### 134. How do you build a reusable button component?

Expose a small typed API for variant, size, disabled, loading, and
native button attributes. Render a semantic button, preserve keyboard
behavior, support an accessible loading label, and avoid
over-generalizing styles.

### 135. How do you handle an environment-specific API base URL?

Read the value through the build system's environment configuration,
validate it at startup, and use separate deployment configuration for
each environment. Do not assume a frontend environment variable is
secret.

### 136. How do you prevent duplicate form submissions?

Track submission state, disable the submit action while pending, and
make the server operation idempotent where duplicate requests would
cause harm. Client-side disabling alone is not a reliable guarantee.

### 137. How do you design an error and empty state consistently?

Create reusable patterns with clear messages, accessible headings, next
steps, and retry actions where useful. Distinguish no results from a
failed request and from a permission problem.

### 138. How do you explain a technical trade-off to a product manager?

Describe the user impact, options, cost, risk, and reversibility in
plain language. Recommend one option with evidence, state what is
deferred, and agree on measurable success criteria.

## Final interview preparation checklist

-   Prepare a 2-minute introduction aligned to the role and your actual
    project experience.
-   Prepare two examples involving performance, production debugging,
    API integration, and a difficult release.
-   Be able to explain trade-offs among local state, Context, Redux
    Toolkit, and server-state libraries.
-   Review the official React documentation for Hooks, Effects,
    Suspense, transitions, server rendering, and Strict Mode.
-   Practice writing accessible components and tests using React Testing
    Library.
-   Do not claim a performance improvement unless you can explain how it
    was measured.

## Official references

-   React documentation: https://react.dev/
-   React Learn: https://react.dev/learn
-   React API reference: https://react.dev/reference/react
-   React Testing Library:
    https://testing-library.com/docs/react-testing-library/intro/
-   Redux Toolkit: https://redux-toolkit.js.org/
