# Next.js Interview Preparation Guide
## 120+ Questions and Answers for a Developer with 5 Years of Experience

**Focus:** Next.js App Router, React Server Components, rendering strategies, data fetching and caching, routing, Server Actions, security, performance, testing, deployment, and production scenarios.

**How to use this guide:** Prepare the concise answer first, then explain the trade-offs and give a real example from a project. Most examples use the App Router (`app/`). The Pages Router is included where it remains relevant in existing codebases. Next.js behavior can change between major releases, especially caching defaults, so verify version-specific details against the documentation for the project you are discussing.

---

## 1. Next.js Fundamentals

### 1. What is Next.js?
Next.js is a React framework for building production web applications. It adds file-system routing, server rendering, static generation, streaming, data-fetching conventions, route handlers, image/font optimization, and deployment integrations. React provides the UI model; Next.js provides application-level infrastructure.

### 2. Why would you choose Next.js over a plain React + Vite application?
I would choose Next.js when the application benefits from server rendering, SEO-friendly HTML, file-based routing, server-side data access, streaming, or integrated full-stack features. Vite with React is a strong choice for client-heavy SPAs or applications where a separate backend already owns routing and data APIs. The decision depends on rendering needs, hosting, team familiarity, and operational complexity.

### 3. Is Next.js a frontend framework or a full-stack framework?
It is a React framework that can support full-stack application development. UI routes can render on the server, Route Handlers can expose HTTP endpoints, and Server Actions can perform server-side mutations. It does not remove the need for a database, authentication design, authorization, monitoring, or a carefully designed backend architecture.

### 4. What are the main features of Next.js?
The main features include App Router, nested layouts, Server and Client Components, static and dynamic rendering, streaming, Route Handlers, Server Actions, caching and revalidation, metadata APIs, image and font optimization, and deployment support.

### 5. What is the difference between React and Next.js?
React is a UI library. It defines components, state, hooks, and rendering behavior. Next.js uses React and adds routing, server rendering, data-fetching conventions, build tooling, server capabilities, and production optimizations.

### 6. What is the App Router?
The App Router is Next.js's file-system routing system built around the `app` directory. It supports nested layouts, Server Components by default, loading and error boundaries, route handlers, parallel and intercepting routes, and streaming.

### 7. What is the Pages Router?
The Pages Router is the older routing system based on the `pages` directory. It uses files such as `pages/index.tsx` and APIs such as `getStaticProps`, `getServerSideProps`, and `getStaticPaths`. It is still supported and commonly found in mature applications.

### 8. App Router vs Pages Router: what are the key differences?
App Router uses nested layouts and React Server Components by default, and supports Server Actions, streaming, and route-segment conventions. Pages Router uses `_app`, `_document`, page-level data functions, and the older page lifecycle. I would avoid mixing conventions casually and follow the architecture already established in the codebase.

### 9. What happens when you run `next dev` and `next build`?
`next dev` starts the development server with fast refresh and development diagnostics. `next build` compiles and optimizes the application for production, performs checks, and prepares route output according to each route's rendering requirements. `next start` serves the production build in a Node deployment.

### 10. What is the purpose of `next.config.js` or `next.config.ts`?
It configures framework-level behavior such as image remote patterns, redirects, rewrites, headers, build options, experimental features, and output mode. I keep environment-specific secrets out of this file and use environment variables for configuration.

### 11. Explain the common Next.js project structure.
`app/` contains routes and route-level UI; `components/` contains reusable UI; `lib/` or `services/` contains data access and utilities; `public/` serves static assets; and configuration files define tooling. In larger projects I organize by feature/domain and keep database and secret-bearing modules server-only.

### 12. What is the purpose of the `public` directory?
Files inside `public/` are served from the site root. For example, `public/logo.svg` is available at `/logo.svg`. It is suitable for static assets that should retain a predictable URL, not for private uploads or files requiring authorization.

---

## 2. Routing and Navigation

### 13. How does file-system routing work in the App Router?
Folders define route segments and a `page.tsx` file makes a segment publicly routable. For example, `app/products/page.tsx` maps to `/products`. A folder without a page or route handler is not automatically a public page.

### 14. What is a dynamic route?
A dynamic route uses a bracketed folder name, such as `app/products/[id]/page.tsx`. The segment value is provided as route parameters, allowing one page component to render many product IDs.

### 15. What are catch-all and optional catch-all routes?
`[...slug]` captures one or more remaining path segments as an array. `[[...slug]]` also matches the route when no remaining segment exists. They are useful for documentation trees, nested categories, and CMS-driven routes.

### 16. What is the difference between `page.tsx` and `layout.tsx`?
`page.tsx` defines the UI for a specific route. `layout.tsx` defines shared UI around child routes and preserves its state during navigation when that layout remains mounted. A root layout is required and must define the document's `html` and `body` elements.

### 17. What is a template file?
A `template.tsx` is similar to a layout but creates a new instance when its segment is navigated, so state is not preserved in the same way. Use it when a remount is intentional, such as resetting animations or state on navigation.

### 18. What is the `Link` component?
`next/link` provides client-side navigation and prefetching behavior for internal routes. It improves navigation compared with a full document reload. Use a normal anchor for external URLs or downloads where appropriate.

### 19. What is the difference between `router.push()` and `router.replace()`?
`push()` adds a history entry, so Back can return to the previous route. `replace()` replaces the current history entry. Both are available through `useRouter` from `next/navigation` in Client Components.

### 20. How do you access route parameters in the App Router?
A page or layout receives route parameters through its `params` prop. In current App Router versions, route props may be asynchronous, so follow the types and conventions for the installed Next.js version. Client Components can also use `useParams()` from `next/navigation`.

### 21. How do you read query-string parameters?
On the server, a page can receive `searchParams`. In a Client Component, use `useSearchParams()` from `next/navigation`. Query strings are useful for filters, pagination, sorting, and shareable UI state.

### 22. What are route groups?
A folder named `(group)` organizes routes without adding the group name to the URL. It is useful for separating areas such as `(marketing)` and `(dashboard)` while sharing different layouts.

### 23. What are parallel routes?
Parallel routes allow a layout to render multiple independently navigable slots, defined with `@slot` folders. They are useful for complex dashboards, split views, and modal patterns. Each slot needs appropriate fallback behavior for navigation and refresh cases.

### 24. What are intercepting routes?
Intercepting routes let a route display another route within the current layout context, often for modal experiences. For example, opening a photo from a gallery can show a modal while direct navigation to the photo URL renders a full page.

### 25. What are `loading.tsx` and `error.tsx`?
`loading.tsx` provides a route-segment loading UI and enables streaming through a Suspense boundary. `error.tsx` defines a client error boundary for unexpected errors in its segment and receives a reset function to retry rendering. A root-level failure may need `global-error.tsx`.

### 26. How do you implement a custom 404 page?
Create `not-found.tsx` at the relevant route segment or root. Call `notFound()` from `next/navigation` when a requested resource does not exist; Next.js then renders the closest applicable not-found UI.

### 27. What is a Route Handler?
A `route.ts` file defines HTTP handlers such as `GET`, `POST`, `PUT`, `PATCH`, and `DELETE` for a route. It is useful for webhooks, API endpoints, and integrations. It uses Web Request/Response APIs and is distinct from a page component.

### 28. What is the difference between a rewrite and a redirect?
A redirect tells the browser/client to navigate to another URL, usually changing the visible URL. A rewrite serves content from another destination while keeping the original URL visible. Use redirects for canonical URL changes and rewrites for proxying or URL abstraction.

---

## 3. Rendering Strategies and React Server Components

### 29. What rendering strategies are available in Next.js?
Common strategies include static/prerendered output, request-time dynamic rendering, client-side rendering for interactive or browser-dependent data, and streaming partial UI. A single application can combine these strategies by route and component.

### 30. What is Server-Side Rendering (SSR)?
SSR generates HTML on the server for a request, allowing request-specific content to appear in the initial response. It is useful for personalized or frequently changing content, but can increase server work and time to first byte if data access is slow.

### 31. What is Static Site Generation (SSG)?
SSG produces HTML ahead of the user's request, typically at build time or during a revalidation process. It works well for content that can be shared and cached, such as marketing pages, documentation, and many product pages.

### 32. What is Incremental Static Regeneration (ISR)?
ISR allows statically generated content to be refreshed after deployment using a revalidation strategy. It can update pages periodically or on demand without requiring a complete site rebuild. The exact APIs and cache behavior depend on the router and Next.js version.

### 33. What is Client-Side Rendering (CSR)?
CSR renders or completes the UI in the browser using JavaScript. It is useful for highly interactive, user-specific sections where SEO is not important. It can delay meaningful content if the browser must download and execute substantial JavaScript before showing the data.

### 34. Compare SSR, SSG, ISR, and CSR.
SSG serves prebuilt content; SSR generates request-specific output; ISR refreshes prebuilt content on a schedule or trigger; CSR loads or updates content in the browser. I choose based on freshness, personalization, SEO, latency, and infrastructure cost rather than using one strategy everywhere.

### 35. What are React Server Components (RSC)?
Server Components execute on the server and can access server-side resources without shipping their component implementation to the browser. They can reduce client JavaScript and keep database or secret-bearing logic on the server. Their rendered output is represented in the React Server Component payload.

### 36. Are Server Components the default in the App Router?
Yes. Components in the App Router are Server Components by default unless a client boundary is introduced with the `'use client'` directive.

### 37. What is a Client Component?
A Client Component is part of the browser-side component graph and can use state, effects, event handlers, and browser APIs. Add `'use client'` at the top of the module that defines the client boundary. Use it only where interactivity or browser functionality is required.

### 38. What does `'use client'` actually do?
It marks a module as a client entry point. Its imports become part of the client module graph, so placing it high in the tree can increase browser JavaScript. It does not mean the component can never be prerendered to HTML.

### 39. Can a Server Component import a Client Component?
Yes. A Server Component can render a Client Component and pass serializable props. This is the normal way to keep data fetching on the server while isolating interactivity in small client-side components.

### 40. Can a Client Component import a Server Component?
Not directly as an ordinary import. Instead, compose the Server Component from a Server Component parent and pass it as `children` or another slot to a Client Component. This preserves the server-rendered subtree.

### 41. Can Server Components use `useState` or `useEffect`?
No. These hooks depend on client-side state or lifecycle behavior. Move the interactive portion into a Client Component and keep data loading or static composition on the server.

### 42. What is hydration?
Hydration is the process where React attaches client-side behavior to server-rendered HTML. If the initial client render differs from the server HTML, hydration warnings or visual inconsistencies can occur.

### 43. What causes hydration errors and how do you fix them?
Common causes include using `Date.now()`, random values, locale-dependent formatting, browser-only APIs, invalid HTML nesting, or data that differs between server and client. Make the initial output deterministic, move browser-only logic into effects, and use client-only rendering only when necessary.

### 44. What is streaming in Next.js?
Streaming allows the server to send a page in chunks as parts become ready instead of waiting for every request to finish. Suspense boundaries and `loading.tsx` can show useful fallback UI while slower sections load.

### 45. What is Suspense used for in Next.js?
Suspense defines a boundary that can display fallback UI while a child suspends, for example during asynchronous rendering or lazy loading. It helps isolate slow sections and supports streaming.

### 46. What is Partial Prerendering (PPR)?
Partial Prerendering is an architecture that combines a prerendered shell with dynamic content rendered when needed, typically using Suspense boundaries. Availability and configuration are version-dependent; explain the concept and confirm whether it is enabled and supported in the target project.

### 47. What is the difference between the HTML response and the RSC payload?
The HTML provides the initial document representation. The RSC payload carries the Server Component tree information and references needed for React to reconcile server and client parts during navigation. It is an internal framework transport format, not an API format to expose as a custom contract.

---

## 4. Data Fetching, Caching, and Revalidation

### 48. How do you fetch data in an App Router Server Component?
Use `fetch()` or call a server-side data-access function directly from an async Server Component. Keep database access and credentials in server-only modules, validate inputs, and return only the data needed by the UI.

### 49. Is `fetch()` in Next.js different from browser `fetch()`?
The API is based on the standard Fetch API, but Next.js can extend server-side fetch with framework caching and revalidation options. Do not assume browser caching rules and server Data Cache behavior are identical.

### 50. What is the Data Cache?
It is a server-side cache for eligible data-fetching results. It can reuse data across requests according to the configured caching and revalidation policy. Understand whether a particular request is cached, uncached, or tagged before relying on it for freshness.

### 51. What is the Full Route Cache?
It stores prerendered route output for routes that can be statically rendered. A route's dynamic requirements or configuration can change whether it is eligible. It is conceptually different from caching an individual data request.

### 52. What is the Router Cache?
The client-side Router Cache stores route-segment payloads in the browser to make navigation faster and reduce repeat requests. It is separate from server-side data and route caches.

### 53. What is `revalidatePath()`?
`revalidatePath()` invalidates cached data or route output associated with a path so it can be refreshed. It is commonly used after a mutation that changes content shown on a specific route.

### 54. What is `revalidateTag()`?
It invalidates cached data associated with a tag. Tag-based invalidation is useful when the same data appears on several routes, because one mutation can refresh all relevant consumers.

### 55. What is time-based revalidation?
It allows cached data to be refreshed after a configured interval. It is suitable when slightly stale content is acceptable, such as a public catalog or article feed. Choose the interval based on the business freshness requirement.

### 56. What is on-demand revalidation?
It invalidates cached content in response to an event, such as an admin publishing an article or a product price changing. Protect the revalidation endpoint with authentication or a secret and validate the event payload.

### 57. How do you avoid a data-fetching waterfall?
Start independent requests in parallel with `Promise.all()` or `Promise.allSettled()` rather than awaiting each sequentially. Fetch shared data at the appropriate server boundary and use streaming/Suspense when sections have different loading times.

### 58. How do you handle slow API calls?
Set sensible timeouts, handle errors, retry only transient failures with bounded backoff, and show a useful loading or fallback state. Use parallel requests where possible, cache stable data, and measure latency before optimizing.

### 59. Where should database queries live?
In server-only data-access modules or repository/service layers, not in Client Components. This centralizes authorization, validation, query logic, and transaction handling, and prevents database drivers or secrets from entering the client bundle.

### 60. Should every data request be cached?
No. Public, stable data is often cacheable; user-specific or rapidly changing data may require request-time access or carefully scoped caching. A cache key must include all dimensions that affect the result, and private data must never leak between users.

### 61. How do you handle pagination and filtering?
Represent shareable state in URL query parameters, validate and normalize them on the server, and apply filtering and pagination in the database/API. Use stable sorting and cursor pagination for large or frequently changing datasets.

### 62. What is the difference between `cookies()` and `headers()`?
They are request APIs used on the server to read cookies and request headers. In modern App Router versions they may be asynchronous, so follow the installed version's API. Treat values as untrusted input and never expose sensitive headers to the browser.

---

## 5. Server Actions and Route Handlers

### 63. What are Server Actions?
Server Actions are asynchronous server functions that can be invoked from forms or client interactions to perform server-side work, commonly mutations. They reduce the need to create a separate HTTP endpoint for every form operation, but they still require authorization and validation.

### 64. What is the `'use server'` directive?
It marks a function or module as server-side action code. A module-level directive can mark exported functions as Server Actions. Keep server-only secrets and privileged operations on the server.

### 65. Server Actions vs Route Handlers: when do you use each?
Use Server Actions for application mutations closely tied to React forms and UI workflows. Use Route Handlers when you need a conventional HTTP endpoint for external clients, webhooks, mobile apps, or explicit REST-style APIs. Both require secure input handling.

### 66. How do you validate data in a Server Action?
Read values from `FormData`, validate them with a schema library such as Zod, normalize the data, and return structured validation errors. Never trust client-side validation alone.

### 67. How do you secure a Server Action?
Authenticate the caller, authorize the requested operation against the specific resource, validate every input, protect sensitive state changes, and apply rate limiting where appropriate. Do not assume that hiding a button or using an obscure action reference provides authorization.

### 68. What is progressive enhancement in forms?
A form can submit and perform its core action even before client JavaScript has loaded, when implemented with supported server form actions. This improves resilience on slow connections and can help accessibility.

### 69. How do you update the UI after a Server Action?
Return an appropriate result, update optimistic or local state when useful, and revalidate affected paths or tags. Use redirects when the workflow should navigate elsewhere. Keep error and success states explicit.

### 70. What is `useActionState()`?
It is a React hook for managing the state and result of a form action, such as validation messages or submission status. It is useful when the action returns structured state to the form.

### 71. What is `useFormStatus()`?
It provides status information about the nearest parent form submission from a component rendered inside that form. It is useful for disabling submit buttons or showing pending indicators.

### 72. What is optimistic UI?
Optimistic UI updates the interface immediately before the server confirms the mutation. If the operation fails, the UI rolls back or reconciles with server state. It improves perceived speed but requires clear error handling and conflict strategy.

### 73. How do you implement a webhook with Next.js?
Create a Route Handler, verify the provider's signature using the raw request body as required by that provider, validate the event, make processing idempotent, and respond quickly. For long-running work, enqueue a background job rather than blocking the webhook request.

### 74. How do you handle API errors in Route Handlers?
Return meaningful HTTP status codes and a consistent JSON error shape, avoid leaking stack traces or secrets, log diagnostic context server-side, and distinguish validation, authentication, authorization, not-found, conflict, and server errors.

---

## 6. Authentication, Authorization, and Security

### 75. How would you implement authentication in Next.js?
Use a well-maintained authentication library or identity provider, establish a secure session, and verify it on the server for protected operations. Store session identifiers in secure, HttpOnly, SameSite cookies where appropriate. Authentication proves identity; it does not automatically grant access to every resource.

### 76. What is the difference between authentication and authorization?
Authentication answers “Who are you?” Authorization answers “What are you allowed to do?” Every protected server operation should check both the user's identity and their permission for the requested resource.

### 77. How do you protect dashboard routes?
Use a server-side session check in the relevant layout or page for user experience, and repeat authorization inside every sensitive data access or mutation. A redirect in middleware/proxy alone is not a security boundary.

### 78. What is middleware or Proxy in Next.js?
It is a request-interception layer used for tasks such as redirects, rewrites, header changes, and lightweight request gating. Naming and conventions have evolved across Next.js versions, so use the convention supported by the project's version. Avoid placing heavy database work there.

### 79. Are environment variables safe in Next.js?
Server environment variables are not sent to the browser unless deliberately exposed. Variables prefixed with `NEXT_PUBLIC_` are bundled for client-side use and must never contain secrets. Keep API keys, database credentials, and signing secrets server-only.

### 80. What is XSS and how do you reduce the risk?
Cross-site scripting occurs when attacker-controlled content executes as script in a user's browser. Prefer React's normal text escaping, sanitize untrusted rich HTML, avoid unsafe HTML injection, use a Content Security Policy where practical, and validate data at trust boundaries.

### 81. What is CSRF and how do you protect against it?
Cross-Site Request Forgery tricks a browser into sending an authenticated request the user did not intend. Use appropriate SameSite cookie settings, origin checks or CSRF tokens for relevant endpoints, and avoid state-changing GET requests. Follow the security guidance of the authentication and framework stack.

### 82. How do you prevent IDOR vulnerabilities?
Do not trust an object ID supplied by the client. Query or mutate the resource with both its identifier and the authenticated user's ownership/permission constraints, and enforce authorization on the server for every operation.

### 83. How do you protect secrets and internal services?
Keep secret-bearing modules server-only, use least-privilege credentials, validate outbound destinations to prevent SSRF, set network restrictions, rotate secrets, and never return raw environment values or internal error details to clients.

### 84. How would you implement role-based access control?
Represent roles or permissions in trusted server-side identity/session data, define authorization functions, and check permissions at the service/data layer. For complex systems, prefer permission policies over scattered role-name conditionals.

---

## 7. Performance and Optimization

### 85. How do you improve Next.js application performance?
Measure first, then optimize the largest bottlenecks. Reduce client JavaScript, keep Server Components as the default, cache suitable data, parallelize independent requests, optimize images and fonts, split heavy client components, and monitor Core Web Vitals.

### 86. What is code splitting?
Code splitting divides JavaScript into smaller chunks so users do not need to download the entire application up front. Next.js automatically splits by route; dynamic imports can defer heavy components until they are needed.

### 87. How do you use `next/dynamic`?
Use `dynamic()` to load a component asynchronously, optionally with a loading fallback and client-only rendering when required. It is useful for heavy charts, editors, maps, or browser-dependent libraries, but should not be applied indiscriminately.

### 88. What is the `next/image` component?
It provides image optimization features such as responsive sizing, format selection, and lazy loading behavior. Configure remote image hosts explicitly and provide dimensions or a suitable fill layout to reduce layout shift.

### 89. How do you optimize fonts?
Use `next/font` to self-host or optimize supported fonts and reduce external network dependencies. Load only the weights and subsets needed, and avoid loading many font families unnecessarily.

### 90. What are Core Web Vitals?
They are user-experience metrics. The main metrics include LCP (loading performance), INP (interaction responsiveness), and CLS (visual stability). Use real-user monitoring and lab tools together because they reveal different problems.

### 91. What is LCP and how do you improve it?
Largest Contentful Paint measures when the largest visible content element is rendered. Optimize the critical image or text, reduce server response time, preload important resources appropriately, and avoid render-blocking work.

### 92. What is CLS and how do you reduce it?
Cumulative Layout Shift measures unexpected visual movement. Reserve image and ad dimensions, avoid inserting content above existing content, use stable font loading, and provide skeletons with realistic dimensions.

### 93. What is INP and how do you improve it?
Interaction to Next Paint measures responsiveness to user interactions. Reduce long main-thread tasks, avoid expensive synchronous rendering, split large components, debounce or defer noncritical work, and use efficient event handlers.

### 94. How do you reduce JavaScript sent to the browser?
Keep data-heavy and static components on the server, place `'use client'` boundaries low in the tree, avoid large dependencies, dynamically import noncritical features, and inspect bundle analyzer output.

### 95. How do you optimize a large list or table?
Paginate or virtualize rows, fetch only required fields, use stable keys, memoize only measured expensive work, and avoid rendering thousands of DOM nodes. Server-side filtering and sorting are often preferable for large datasets.

### 96. How do you identify a performance bottleneck?
Use browser Performance and Network panels, React Profiler, bundle analysis, server logs, tracing, and real-user metrics. Separate server latency, network latency, JavaScript execution, rendering, and database time before choosing a fix.

---

## 8. SEO, Metadata, and Accessibility

### 97. How does Next.js help with SEO?
It can deliver prerendered HTML, provide metadata APIs, support canonical URLs, generate sitemaps and robots rules, and optimize performance. SEO still depends on useful content, crawlable links, correct status codes, and sound information architecture.

### 98. How do you add page metadata in the App Router?
Export a static `metadata` object or an async `generateMetadata()` function from a page or layout. Use dynamic metadata for titles and descriptions based on route data, and avoid duplicate or misleading metadata.

### 99. What is Open Graph metadata?
Open Graph metadata controls how a page is represented when shared on supported social platforms. Set fields such as title, description, and image, and ensure the image URL is publicly accessible and correctly sized.

### 100. How do you generate a sitemap and robots file?
Use the App Router metadata conventions such as `sitemap.ts` and `robots.ts`, or static files where appropriate. Include canonical, indexable URLs in the sitemap and avoid exposing private or duplicate routes.

### 101. What is semantic HTML and why does it matter?
Semantic elements such as `main`, `nav`, `header`, `button`, and `form` communicate structure and behavior to browsers and assistive technologies. They improve accessibility, keyboard interaction, and maintainability.

### 102. How do you make a Next.js application accessible?
Use semantic HTML, keyboard-accessible controls, visible focus states, labels, appropriate headings, sufficient contrast, accessible validation messages, and meaningful image alternatives. Test with keyboard navigation and automated tools, then verify important flows with assistive technology.

---

## 9. State Management, Styling, and TypeScript

### 103. Where should state live in a Next.js application?
Keep state as close as possible to the component that uses it. Use URL parameters for shareable navigation state, server data for authoritative persisted state, local React state for component interactions, and a client state library only for genuinely shared client state.

### 104. Can Redux Toolkit be used with Next.js?
Yes, but create a store per request/provider instance rather than sharing a mutable server singleton across users. Use a Client Component provider, avoid putting secrets in Redux, and carefully handle server/client hydration and serializable state.

### 105. Context API vs Redux Toolkit: how do you decide?
Context is suitable for relatively stable shared values such as theme or locale. Redux Toolkit is useful for complex client state, predictable updates, middleware, devtools, and larger shared workflows. Neither should replace server-side data access or authorization.

### 106. How do you avoid state hydration mismatches?
Ensure the server and first client render use the same initial values. Avoid reading `localStorage`, viewport size, or current time during the initial render; read browser-only values after mount or provide a deterministic fallback.

### 107. Which styling approaches work with Next.js?
CSS Modules, global CSS, Sass, Tailwind CSS, and CSS-in-JS libraries can be used depending on compatibility and setup. Choose a consistent design system and verify that the styling library supports the server rendering model.

### 108. How do you use TypeScript effectively in Next.js?
Type route parameters, component props, action inputs/outputs, and data models. Validate runtime data from APIs because TypeScript types do not validate external input. Prefer inferred types from schemas or database clients where practical.

---

## 10. Testing, Debugging, and Deployment

### 109. How do you test a Next.js application?
Use unit tests for utilities and isolated logic, component tests for UI behavior, integration tests for data and route boundaries, and end-to-end tests for critical user journeys. Playwright is commonly used for browser-level tests.

### 110. What should you test in a Server Action?
Test authentication and authorization, input validation, success and failure paths, database side effects, idempotency where relevant, and cache revalidation or redirect behavior. Mock external services at a clear boundary.

### 111. How do you debug a production-only issue?
Reproduce with the production build locally, inspect deployment logs and traces, compare environment variables and runtime versions, and identify whether the issue is build-time, request-time, cache-related, or platform-specific. Add structured logs and correlation IDs without logging secrets.

### 112. What is the difference between `next dev` and a production build?
Development mode favors fast feedback and detailed diagnostics. Production builds apply optimizations and route prerendering behavior. Performance and caching conclusions should be tested against a production build, not inferred only from development behavior.

### 113. How do you deploy a Next.js application?
Choose a platform that supports the application's runtime needs, configure environment variables, build and deploy, and verify image domains, redirects, headers, server functions, and cache behavior. Static export is suitable only when the app does not require unsupported server features.

### 114. What is the Edge Runtime?
It is a runtime designed for lightweight code close to users, with a restricted API surface compared with a full Node.js runtime. Check dependency compatibility before using it; database drivers or Node-specific packages may not work there.

### 115. What is the Node.js Runtime?
It runs server code in a Node.js environment and supports Node APIs and a broader set of packages. It is generally the safer choice for database drivers and Node-dependent libraries unless an Edge deployment has a clear benefit.

### 116. How do you handle environment variables across development, staging, and production?
Use separate environment configuration per environment, keep secrets in the hosting platform's secret manager, validate required variables at startup, and never commit `.env` secrets. Use `NEXT_PUBLIC_` only for values intended to be public.

---

## 11. Architecture and Senior-Level Scenario Questions

### 117. How would you structure a large Next.js application?
I would separate route composition from domain logic: route files stay relatively thin, feature modules own UI and workflows, and server-side services/repositories own data access. Shared components and utilities should be genuinely reusable. I would also define conventions for authorization, validation, error handling, logging, and testing.

### 118. How would you migrate a Pages Router application to the App Router?
First inventory routes, data functions, custom `_app`/`_document` behavior, and dependencies. Migrate incrementally by route or feature, introduce layouts and Server Components, replace page data functions with server data access, and test navigation, metadata, caching, and authentication. Avoid a risky all-at-once rewrite unless there is a compelling reason.

### 119. A page is slow because it calls three APIs. How would you improve it?
I would check whether the calls depend on one another. If independent, run them concurrently with `Promise.all`; if one section is slow but not critical, stream it behind a Suspense boundary. Then measure API latency, add caching only where freshness allows, and consider a backend aggregation endpoint if it reduces network overhead.

### 120. A user's dashboard sometimes shows another user's data. What would you investigate?
Treat it as a potential data-isolation/security incident. Inspect cache keys and caching scope, shared server state, singleton stores, request-context handling, and authorization filters. Ensure personalized responses are not shared across users, query data by the authenticated user, invalidate affected caches, and add regression tests.

### 121. A mutation succeeds but the page still shows old data. What could be wrong?
The mutation may not invalidate the correct path or tag, the UI may be reading from a separate client cache, or a stale route payload may remain. Trace the data source end-to-end, revalidate the correct cache key, update client query caches if used, and verify the behavior in production.

### 122. How would you build a product detail page for SEO and fast navigation?
Fetch public product data in a Server Component, render useful content in the initial HTML, generate metadata from the product, optimize the primary image, and cache/revalidate product data according to its update frequency. Keep cart controls and other interactive elements in small Client Components.

### 123. How would you build a secure admin dashboard?
Authenticate users on the server, authorize each action by role and resource, and enforce access in the service/data layer. Use request-specific data access, audit sensitive operations, validate all inputs, protect mutations against CSRF where relevant, and avoid leaking admin data through shared caches.

### 124. How would you handle real-time notifications?
Use an appropriate real-time transport such as WebSockets, Server-Sent Events, or a managed pub/sub service. Authenticate the connection, authorize subscriptions, handle reconnects and missed events, and keep the server/database as the source of truth. Do not rely on a browser-only event stream for durable delivery.

### 125. How would you design multi-tenant data access?
Derive the tenant from a trusted authenticated session or validated domain mapping, not from an unchecked client parameter. Include tenant scope in every query and mutation, enforce database constraints where possible, and test that one tenant cannot access another tenant's records.

### 126. How do you prevent duplicate form submissions?
Disable or mark the form pending in the UI, but also enforce server-side idempotency for operations where duplicates matter, such as payments or order creation. Use unique constraints or idempotency keys and make retries safe.

### 127. How would you manage file uploads?
For small uploads, a Route Handler can validate and process the request. For larger files, prefer direct-to-object-storage uploads using short-lived signed URLs, enforce size/type limits, scan or validate files as required, and store metadata separately. Never trust the filename or MIME type supplied by the client.

### 128. How would you improve reliability for a high-traffic Next.js application?
Use CDN and caching for public content, scale server compute horizontally, optimize database access and connection pooling, move long-running tasks to queues, apply rate limits, and instrument latency/error rates. Define graceful degradation and load-test critical paths.

### 129. How do you approach code review for a Next.js feature?
I check correctness, security boundaries, data ownership, server/client separation, cache behavior, accessibility, performance, error handling, test coverage, and maintainability. I also verify that secrets and database code cannot enter the client bundle and that the feature behaves correctly after a production build.

### 130. What technical decisions would you document as a senior Next.js developer?
I would document rendering and caching choices, server/client boundaries, authentication and authorization patterns, data-access conventions, API contracts, error handling, deployment/runtime assumptions, and observability. The goal is to make trade-offs explicit so the team can maintain the system consistently.

---

## 12. Quick Practical Coding Questions

### 131. How do you create a dynamic product route?
Create `app/products/[id]/page.tsx`, read the route parameter, validate it, fetch the product on the server, call `notFound()` if it does not exist, and render the result. Keep interactive controls in separate Client Components.

### 132. How do you create a loading skeleton?
Add `loading.tsx` to the route segment or wrap a slow component in `<Suspense fallback={...}>`. The fallback should approximate the final layout to reduce layout shift.

### 133. How do you create a simple GET Route Handler?
Create `app/api/health/route.ts` and export `GET()`. Return a `Response` or `NextResponse` with a status and content type. Do not expose internal diagnostics in a public health endpoint.

### 134. How do you redirect after a successful server operation?
Use `redirect('/destination')` from `next/navigation` in the appropriate server context or Server Action. Because redirect is implemented as control flow, do not accidentally swallow it in a broad `try/catch`.

### 135. How do you return a 404 from a page?
Call `notFound()` from `next/navigation` when the requested resource cannot be found. Next.js renders the closest `not-found.tsx` UI and returns the appropriate not-found response behavior.

### 136. How do you generate dynamic metadata?
Export an async `generateMetadata({ params })` function, fetch the required record on the server, and return title, description, and social metadata. Handle missing records consistently with the page's not-found behavior.

### 137. How do you keep a component client-side only?
Dynamically import it with `ssr: false` from a Client Component when it truly depends on browser APIs during module evaluation or rendering. Prefer fixing the dependency or isolating browser-only code over disabling SSR for large sections.

### 138. How do you read a cookie in a Server Component?
Use the `cookies()` request API from `next/headers` according to the installed version's sync/async signature. Read only what is needed and never assume a cookie value is trustworthy without validation.

### 139. How do you set a cookie securely?
Set it in an allowed server context such as a Route Handler or Server Action, using options such as `httpOnly`, `secure` in production, `sameSite`, `path`, and an appropriate expiry. Cookie settings should match the authentication design.

### 140. How do you handle a not-yet-available feature route?
Use a clear fallback or not-found response, and avoid returning misleading success content. Feature flags should be checked on the server for protected functionality, with client-side checks used only to control presentation.

---

## 13. Interview Tips for a 5-Year Developer

1. **Explain trade-offs, not definitions only.** For example, explain why a product page may be statically rendered while a personalized dashboard is dynamic.
2. **Be precise about the App Router.** Server Components are the default; state, effects, and event handlers require a Client Component boundary.
3. **Treat caching as a design decision.** State what is cached, the cache key/scope, freshness requirement, and invalidation mechanism. Defaults can vary by Next.js version.
4. **Security is server-side.** A hidden button, middleware redirect, or client role check is not authorization.
5. **Describe production ownership.** Mention monitoring, error handling, accessibility, tests, deployment, and performance measurements.
6. **Use examples from real work.** Explain a problem, how you investigated it, the solution, and the measurable result. Do not claim metrics you cannot substantiate.

## Official Documentation and Further Reading

- Next.js documentation: https://nextjs.org/docs
- Learn Next.js: https://nextjs.org/learn
- App Router fundamentals: https://nextjs.org/learn/dashboard-app
- Server and Client Components: https://nextjs.org/learn/react-foundations/server-and-client-components
- Static and Dynamic Rendering: https://nextjs.org/learn/dashboard-app/static-and-dynamic-rendering
- Mutating Data / Server Actions: https://nextjs.org/learn/dashboard-app/mutating-data
- Error Handling: https://nextjs.org/learn/dashboard-app/error-handling

---
**End of guide — 140 interview questions and answers.**
