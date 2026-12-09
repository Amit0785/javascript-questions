# Kotlin & Android Mobile Development Interview Guide

**Experience level:** 3 years | **Questions:** 152

This guide is designed for mid-level Android interviews. Answers focus on concepts, practical implementation, trade-offs, and production scenarios. Platform behavior and permissions can vary by Android version; verify current SDK requirements when implementing.

## How to use this guide

- First explain the concept in your own words, then give a small example from a project.
- For scenario questions, describe how you would reproduce, measure, fix, test, and monitor the issue.
- Be ready to discuss the trade-offs behind architecture and library choices.

## 1. Kotlin Fundamentals

### 1. What is Kotlin, and why is it used for Android development?

Kotlin is a statically typed, modern JVM language with concise syntax, null safety, extension functions, coroutines, and Java interoperability. Android officially supports Kotlin, and it reduces common boilerplate while keeping access to Android and Java libraries.

### 2. What are the main differences between val and var?

val declares a read-only reference that can be assigned once; var declares a reassignable reference. A val reference does not make the referenced object immutable—for example, a val MutableList can still have items added to it.

### 3. What is type inference in Kotlin?

The compiler can determine a variable's type from its initializer, so `val count = 10` is inferred as Int. Explicit types are useful for public APIs, readability, or when inference is not possible.

### 4. What is the difference between == and ===?

`==` checks structural equality by calling equals(), while `===` checks referential equality—whether two references point to the same object.

### 5. What are nullable and non-nullable types?

A type such as String cannot hold null; String? can. Kotlin makes nullability part of the type system, requiring safe handling before accessing nullable values.

### 6. Explain the safe-call operator (?.).

The safe-call operator invokes a property or function only when the receiver is not null. For example, `user?.name` returns null when user is null instead of throwing a NullPointerException.

### 7. What does the Elvis operator (?:) do?

It supplies a fallback when the expression on its left is null. For example, `val displayName = user?.name ?: "Guest"`. The right side is evaluated only when needed.

### 8. What is the not-null assertion operator (!!)?

`!!` converts a nullable expression to a non-null value, but throws NullPointerException if it is null. Avoid it when possible; prefer safe calls, early returns, or explicit validation.

### 9. What is a data class?

A data class is intended to hold data. The compiler generates equals(), hashCode(), toString(), componentN(), and copy(). It is useful for models, UI state, and API response objects.

### 10. What is the difference between Any, Unit, and Nothing?

Any is the root supertype of non-null Kotlin types. Unit represents a function that returns no meaningful value. Nothing is a type with no values and is used for expressions that never complete normally, such as throwing an exception.

## 2. OOP and Kotlin Language Features

### 11. Explain the four pillars of OOP.

Encapsulation groups data and behavior while controlling access; abstraction exposes essential behavior and hides implementation; inheritance allows a class to derive behavior from another class; polymorphism lets different implementations be used through a common type.

### 12. Why are Kotlin classes final by default?

Kotlin prevents inheritance unless a class is marked `open` or `abstract`. This makes inheritance explicit and avoids accidental extension of classes whose behavior was not designed for it.

### 13. What is an interface in Kotlin?

An interface defines a contract that classes can implement. It can declare abstract members and provide default implementations, but it does not hold per-instance state like a regular class.

### 14. What is an abstract class?

An abstract class cannot be instantiated directly and can contain state, constructors, concrete methods, and abstract members. Use it when related subclasses share base state or implementation.

### 15. What is the difference between an interface and an abstract class?

A class can implement multiple interfaces but inherit from only one class. An abstract class can have constructors and maintain state; interfaces are better for capabilities or contracts shared across unrelated classes.

### 16. What is a companion object?

A companion object is an object associated with a class. It is commonly used for factory methods and class-level constants. Its members can be called using the class name, and `@JvmStatic` can expose static-like methods to Java.

### 17. What is an object declaration?

An object declaration defines a singleton: one instance created and managed by Kotlin. It is useful for stateless utilities or a single shared coordinator, though dependency injection is often better for testable application services.

### 18. What is an enum class?

An enum class defines a fixed set of named constants, such as Loading, Success, and Error. Each entry can also have properties and methods.

### 19. What is a sealed class or sealed interface?

A sealed hierarchy restricts which types can directly extend it. It is useful for representing a known set of states or outcomes, and enables exhaustive `when` expressions when all cases are covered.

### 20. What is method overriding?

A subclass provides a new implementation of an inherited open or abstract member using `override`. The signature and return-type rules must be compatible with the parent declaration.

## 3. Collections, Functions, and Scope Functions

### 21. What are List, Set, and Map?

List is an ordered collection that can contain duplicates; Set stores unique elements; Map stores key-value pairs with unique keys. Kotlin provides read-only and mutable collection interfaces.

### 22. What is the difference between List and MutableList?

List exposes read-only operations through that reference, while MutableList supports add, remove, and update operations. A List reference does not guarantee the underlying collection cannot be mutated elsewhere.

### 23. Explain map(), filter(), and reduce().

map transforms each element and returns a new list; filter keeps elements matching a predicate; reduce combines elements into one result using an accumulator. For an empty collection, reduce throws, while fold uses an explicit initial value.

### 24. What is a higher-order function?

A higher-order function accepts a function as an argument, returns a function, or both. Kotlin lambdas and function types make callbacks and reusable behavior straightforward.

### 25. What is an extension function?

An extension function adds callable functionality to an existing type without modifying or inheriting from it. It is resolved statically based on the declared receiver type, not dynamically dispatched.

### 26. Explain let().

`let` runs a block with the receiver as `it` and returns the block result. It is often used with safe calls, such as `user?.let { render(it) }`.

### 27. Explain apply().

`apply` runs a block with the receiver as `this` and returns the receiver. It is useful for configuring an object, such as setting several properties before returning it.

### 28. Explain also().

`also` runs a block with the receiver as `it` and returns the receiver. It is useful for side effects such as logging without changing the value in a chain.

### 29. Explain run() and with().

`run` executes a receiver-lambda and returns its result; it can be called on an object or as a standalone block. `with(receiver) {}` does the same receiver-style operation but is not an extension function.

### 30. What is the difference between fold() and reduce()?

Both accumulate collection elements. reduce uses the first element as the initial accumulator and fails on an empty collection; fold takes an explicit initial value and can process an empty collection.

## 4. Advanced Kotlin

### 31. What are generics?

Generics let classes and functions work with parameterized types while retaining compile-time type safety, such as `List<String>`. They reduce unsafe casts and duplicated implementations.

### 32. Explain out and in variance.

`out T` makes a type producer/covariant: it can safely provide T values. `in T` makes it a consumer/contravariant: it can safely accept T values. This is Kotlin's declaration-site variance.

### 33. What is a reified type parameter?

Normally generic type arguments are erased at runtime. An `inline` function can declare a `reified` type parameter so the function can inspect or use that type at runtime, for example in type checks.

### 34. What is an inline function?

An inline function asks the compiler to substitute the function body at call sites. It can reduce lambda allocation and enables reified type parameters, but excessive inlining can increase generated code size.

### 35. What are infix functions?

An infix function is a member or extension function with one parameter and the `infix` modifier. It can be called without a dot or parentheses, improving readability for suitable domain operations.

### 36. What is operator overloading?

Kotlin lets a class define operator-named functions such as plus, get, or compareTo. This enables natural syntax, but operators should preserve intuitive behavior.

### 37. What is a lateinit property?

`lateinit` allows a non-null var property to be initialized after construction, commonly for framework-injected fields. Accessing it before initialization throws UninitializedPropertyAccessException; it cannot be used for primitive types or val properties.

### 38. What is lazy initialization?

`by lazy` initializes a val on first access and caches the result. The default mode is synchronized; other modes can be selected when appropriate. It is useful for expensive values that may not be needed.

### 39. What is a type alias?

A type alias gives another name to an existing type, often to simplify long generic or function types. It does not create a new distinct type at runtime.

### 40. What is destructuring in Kotlin?

Destructuring declares multiple variables from an object using component functions, for example `val (name, age) = person`. Data classes generate component functions automatically.

## 5. Coroutines and Flow

### 41. What is a coroutine?

A coroutine is a lightweight unit of asynchronous work that can suspend without blocking its thread. Kotlin coroutines simplify concurrent tasks such as network calls, database operations, and UI work.

### 42. What is a suspend function?

A suspend function can pause and resume without blocking the underlying thread. It must be called from another suspend function or a coroutine; the suspend keyword alone does not automatically move work to a background thread.

### 43. What is the difference between launch and async?

`launch` starts a coroutine and returns a Job; it is used when no result value is needed. `async` returns Deferred<T> and exposes a result through await(). Use async for concurrent result-producing work.

### 44. What are Dispatchers.Main, IO, and Default?

Main is for UI-related work; IO is optimized for blocking I/O such as legacy file or network APIs; Default is for CPU-intensive work. Many modern suspend APIs manage their own threading, so choose dispatchers based on the work.

### 45. What is structured concurrency?

Structured concurrency ties child coroutine lifetimes to a parent scope. Cancellation and failures propagate according to the job hierarchy, helping prevent orphaned work and making lifecycle management predictable.

### 46. What is a CoroutineScope?

A CoroutineScope defines the context and lifetime in which coroutines run. In Android, use lifecycle-aware scopes such as viewModelScope or lifecycleScope instead of unmanaged global scopes.

### 47. What is a Job?

A Job represents a coroutine's lifecycle and supports cancellation and joining. A parent Job tracks child jobs, enabling structured cancellation.

### 48. What is SupervisorJob?

SupervisorJob prevents a child coroutine's failure from automatically cancelling its sibling coroutines. It is useful when independent tasks should fail independently, but exceptions still need handling.

### 49. What is StateFlow?

StateFlow is a hot observable state holder that always has a current value and replays the latest value to new collectors. It conflates updates and is commonly used for ViewModel UI state.

### 50. What is SharedFlow?

SharedFlow is a hot stream that can broadcast values to multiple collectors and supports configurable replay and buffering. It is useful for events or shared streams; event delivery semantics should be designed carefully.

### 51. What is the difference between Flow and StateFlow?

Flow is usually a cold asynchronous stream that starts when collected. StateFlow is hot, always has a value, and shares the latest state with collectors.

### 52. What is flowOn()?

`flowOn` changes the coroutine context used by upstream Flow operators, not downstream collection. It is commonly used to move upstream work off the main thread.

### 53. What is collectLatest()?

`collectLatest` cancels the previous action block when a new value arrives. It is useful for work where only the latest input matters, such as search suggestions.

### 54. How do you handle exceptions in coroutines?

Use try/catch around suspending calls, handle expected failures in repository results, and use CoroutineExceptionHandler for uncaught exceptions in suitable launch scopes. async failures are observed when awaiting the Deferred.

### 55. How do you cancel a coroutine?

Cancel its Job or parent scope. Cancellation is cooperative: suspending functions check cancellation, and CPU loops should periodically call ensureActive() or check isActive. Do not swallow CancellationException.

## 6. Android Fundamentals and Lifecycle

### 56. What are the main Android application components?

The four traditional app components are Activity, Service, BroadcastReceiver, and ContentProvider. They are entry points for UI, background work, system/app broadcasts, and structured data sharing respectively.

### 57. What is an Activity?

An Activity represents a user-facing screen or entry point. Android manages its lifecycle, and the app should save and restore appropriate UI state as the Activity is recreated.

### 58. Explain the Activity lifecycle callbacks.

onCreate initializes; onStart makes the Activity visible; onResume makes it interactive; onPause means focus is lost; onStop means it is no longer visible; onDestroy is final cleanup when called. Do not assume onDestroy always runs.

### 59. What is a Fragment?

A Fragment is a reusable portion of UI hosted by an Activity or another Fragment. It has its own lifecycle, which is distinct from its view lifecycle; observe UI data using viewLifecycleOwner.

### 60. What is the difference between Activity and Fragment?

An Activity is an app component and window-level host; a Fragment is a modular UI/controller unit hosted by a FragmentManager. Fragments can be reused and navigated within an Activity.

### 61. What happens during configuration change?

A configuration change such as rotation may destroy and recreate an Activity. ViewModels survive typical configuration changes, while saved state mechanisms restore small transient values after process recreation.

### 62. What is process death?

Android may kill an app process to reclaim memory. In-memory objects disappear, so important UI state must be persisted or saved through appropriate mechanisms and restored when the app returns.

### 63. What is an Intent?

An Intent is a messaging object used to request an action from another app component. Explicit intents name a component; implicit intents describe an action and optional data for Android to resolve.

### 64. What is a PendingIntent?

A PendingIntent grants another app or system component permission to execute a predefined Intent on the app's behalf later. Use appropriate mutability flags and make it explicit where possible.

### 65. What is the AndroidManifest.xml file?

The manifest declares app components, permissions, intent filters, features, and application metadata. Android uses it to understand how the app integrates with the system.

### 66. What is a Service?

A Service is a component for work that may continue without a UI, but it does not automatically create a background thread. Choose foreground services only for user-noticeable ongoing work and follow current platform restrictions.

### 67. What is a BroadcastReceiver?

A BroadcastReceiver responds to broadcast Intents from the system or apps. Keep onReceive short; schedule longer work with an appropriate API such as WorkManager.

### 68. What is a ContentProvider?

A ContentProvider exposes structured data through a standard URI-based interface and can enforce access permissions. It is commonly used for sharing data between apps or framework integrations.

### 69. What is the difference between dp, sp, and px?

dp is density-independent for layout dimensions; sp scales with the user's font-size preference and is used for text; px is a physical pixel unit and should rarely be hard-coded for UI layout.

### 70. What is an ANR?

An Application Not Responding error occurs when the main thread is blocked for too long or the app fails to respond to system input or service callbacks. Move expensive work off the main thread and investigate traces.

## 7. Android UI, Jetpack Compose, and Navigation

### 71. What is Jetpack Compose?

Jetpack Compose is Android's declarative UI toolkit. Developers describe UI as functions of state, and Compose updates the UI when observed state changes.

### 72. What is recomposition?

Recomposition is Compose re-executing composable functions when state they read changes. Keep composables side-effect free and avoid unnecessary expensive calculations in the composition path.

### 73. What is remember?

`remember` stores a value across recompositions while the composable remains in the composition. It does not by itself survive Activity recreation or process death.

### 74. What is rememberSaveable?

`rememberSaveable` stores saveable state across recomposition and common Activity recreation events, using saved instance state. It is intended for small UI state, not large objects or persistent business data.

### 75. What is state hoisting?

State hoisting moves state to a caller so a composable becomes easier to reuse and test. A common pattern is to pass a value and an event callback, creating a unidirectional data flow.

### 76. What is a Modifier in Compose?

Modifier decorates or configures a composable, for example size, padding, click behavior, or accessibility semantics. Modifier order matters because modifiers are applied in sequence.

### 77. What are SideEffect, LaunchedEffect, and DisposableEffect?

SideEffect runs after successful recomposition; LaunchedEffect launches a coroutine tied to composition and restarts when keys change; DisposableEffect performs setup and cleanup when entering or leaving composition or when keys change.

### 78. What is LazyColumn?

LazyColumn composes and lays out visible list items as needed, making it suitable for large or unbounded lists. Provide stable keys when item identity matters.

### 79. What is XML-based Android UI?

Traditional Android UI uses XML layout resources inflated into View objects. It remains common in existing applications and can coexist with Compose through interoperability APIs.

### 80. What is the Navigation component?

AndroidX Navigation provides destinations, back-stack handling, and navigation actions. It supports type-safe argument patterns in modern setups and helps centralize navigation behavior.

### 81. How do you handle screen rotation in Compose?

Keep screen/business state in a ViewModel, use rememberSaveable for small UI-only state, and persist important data in a repository or database. Do not rely on a composable staying in memory.

## 8. Architecture, ViewModel, and Jetpack

### 82. What is MVVM?

Model-View-ViewModel separates data/business logic from UI rendering. The ViewModel exposes observable UI state, while the View observes state and forwards user actions.

### 83. What is a ViewModel?

A ViewModel stores and manages screen-level UI state across configuration changes. It should not hold Activity, View, or other lifecycle-bound references that can leak.

### 84. What is LiveData?

LiveData is a lifecycle-aware observable data holder. It dispatches updates to active lifecycle owners, though StateFlow is often preferred in Kotlin-first coroutine-based designs.

### 85. What is the difference between LiveData and StateFlow?

LiveData is lifecycle-aware by design and can be observed with an owner. StateFlow is a coroutine-based hot stream that always has a value; collect it with lifecycle-aware APIs such as repeatOnLifecycle.

### 86. What is a Repository pattern?

A repository provides a clean interface to data operations and coordinates sources such as network and database. It hides data-source details from ViewModels and supports testing.

### 87. What is Clean Architecture?

Clean Architecture separates responsibilities into layers, commonly presentation, domain, and data. Dependencies should point inward toward stable business rules, with interfaces used at boundaries where useful.

### 88. What is unidirectional data flow?

State flows from a state holder to the UI, while user events flow back as actions. This makes state transitions easier to reason about, test, and debug.

### 89. What is dependency injection?

Dependency injection supplies an object with its dependencies instead of having it construct them directly. It improves modularity, testability, and control over object lifetimes.

### 90. What are Hilt and Dagger?

Dagger is a compile-time dependency injection framework. Hilt builds on Dagger and provides Android-specific components and integration to reduce setup boilerplate.

### 91. What is a Use Case or Interactor?

A use case represents one business action, such as submitting an order or loading a profile. It can coordinate repositories and keep business rules out of the UI layer.

### 92. What is the difference between singleton and scoped dependencies?

A singleton lives for the application component's lifetime; a scoped dependency lives as long as its DI component/scope. Choose scopes based on ownership and avoid retaining short-lived objects in longer-lived scopes.

## 9. Networking, APIs, and Data Storage

### 93. What is Retrofit?

Retrofit is a type-safe HTTP client for Android/JVM that turns annotated Kotlin or Java interfaces into API calls. It commonly uses OkHttp for transport and converters such as Kotlin serialization or Moshi for JSON.

### 94. What is OkHttp?

OkHttp is an HTTP client that handles connections, caching, interceptors, TLS, and request execution. Retrofit commonly delegates actual network operations to it.

### 95. What is an interceptor?

An OkHttp interceptor can inspect or modify requests and responses. Application interceptors are suitable for shared concerns such as headers and logging; network interceptors operate closer to the network exchange.

### 96. How do you add an authorization token to API requests?

Use an OkHttp interceptor to add the Authorization header from a token provider. For token refresh, coordinate concurrent refreshes, avoid infinite retry loops, and store credentials securely.

### 97. How do you handle API errors?

Map HTTP and transport failures into domain-level results. Handle expected status codes, parsing failures, timeouts, and offline conditions; expose user-friendly UI states without leaking raw server details.

### 98. What is a DTO?

A Data Transfer Object represents the structure exchanged with an API or another boundary. Map DTOs into domain models so backend schema changes do not spread throughout the UI.

### 99. What is Room?

Room is an abstraction over SQLite that provides entities, DAOs, compile-time query checks, and migration support. It is useful for structured local persistence and offline-first data.

### 100. What are Entity, DAO, and Database in Room?

An Entity maps to a database table; a DAO defines queries and data operations; the RoomDatabase class provides the database instance and DAO access.

### 101. What is a Room migration?

A migration describes how to move a database schema from one version to another while preserving data. Test migrations and avoid destructive migration in production unless data loss is explicitly acceptable.

### 102. What is DataStore?

DataStore is a modern asynchronous storage solution for small key-value or typed data. Preferences DataStore stores key-value pairs; Proto DataStore stores typed structured data.

### 103. Room vs DataStore: when do you use each?

Use Room for relational, queryable structured data such as records and lists. Use DataStore for small settings or preferences; neither is intended as a secure vault for secrets.

### 104. What is caching in Android networking?

Caching stores responses or data locally to reduce latency and network usage. Define cache policy, freshness, invalidation, and offline behavior; HTTP caching can be configured through OkHttp.

### 105. How do you upload an image using Retrofit?

Create a multipart request with a MultipartBody.Part and an appropriate RequestBody media type. Validate file size/type, handle permissions and URI access, and report upload progress if required.

### 106. How do you implement pagination?

Request data in pages or by cursor, append results while preventing duplicate requests, and expose loading/error/end states. Android Paging 3 can manage paging sources, caching, and UI integration.

### 107. How would you design an offline-first screen?

Read local data as the UI's primary source, refresh from the network in the repository, and persist successful updates locally. Define conflict resolution, sync retries, and clear freshness indicators.

## 10. Background Work, Notifications, and Firebase

### 108. What is WorkManager?

WorkManager schedules deferrable, guaranteed background work that should run sometime after constraints are met. It supports constraints, retries, chaining, and observing work status.

### 109. WorkManager vs Service: what is the difference?

WorkManager is for deferrable, persistent work that should survive app restarts or device reboot. A Service is a component for work tied to a component lifecycle; a foreground service is for eligible ongoing user-visible tasks.

### 110. What is a foreground service?

A foreground service performs work noticeable to the user and must show a notification. Android versions impose service-type, permission, launch, and background-start restrictions, so follow current platform requirements.

### 111. What is JobScheduler?

JobScheduler is an Android system API for scheduling jobs with constraints such as charging or network availability. WorkManager uses platform scheduling APIs where appropriate and offers a higher-level cross-version API.

### 112. What is Firebase Cloud Messaging?

FCM delivers notification or data messages to client apps. The app handles messages according to foreground/background state and platform notification permission requirements.

### 113. How do notification channels work?

On Android 8.0 and later, notifications must be assigned to a channel. Users can control channel importance and behavior; create channels before posting notifications.

### 114. What is a deep link?

A deep link opens a specific destination in an app. Android App Links can verify website-domain association using Digital Asset Links, while custom schemes are not domain-verified.

### 115. What is a BroadcastReceiver used for in background work?

It can react to eligible system or app broadcasts, but background execution limits apply. Keep receiver work brief and delegate longer tasks to WorkManager or another suitable API.

### 116. How do you handle periodic background sync?

Use PeriodicWorkRequest for deferrable recurring work, respecting its minimum interval and inexact scheduling. Do not use alarms or services to bypass platform background limits.

### 117. How do you handle notification permission on recent Android versions?

On Android 13 and later, request POST_NOTIFICATIONS at runtime when needed. Explain the value to users, handle denial gracefully, and still support in-app updates where notifications are unavailable.

## 11. Security, Performance, and Testing

### 118. How do you store sensitive data securely?

Avoid storing secrets unnecessarily. Use Android Keystore-backed cryptographic keys and encrypted storage where appropriate; never hard-code API secrets in the app, and protect tokens with suitable lifecycle and server-side controls.

### 119. What is Android Keystore?

Android Keystore securely manages cryptographic keys and can keep key material outside the app process, sometimes in hardware-backed secure environments. It lets apps use keys without directly extracting them.

### 120. What is certificate pinning?

Certificate or public-key pinning restricts which server certificates or keys the client trusts. It can reduce some interception risks but creates operational risk during certificate rotation; design backup pins and a recovery plan.

### 121. What is ProGuard or R8?

R8 shrinks, optimizes, and obfuscates Android bytecode as part of release builds. Keep rules may be needed for reflection, serialization, JNI, or libraries that rely on names at runtime.

### 122. How do you improve Android app performance?

Profile before optimizing. Reduce main-thread work, avoid unnecessary allocations and recompositions, optimize images and lists, use efficient database queries, paginate large data, and measure startup and frame performance.

### 123. What causes memory leaks in Android?

Common causes include long-lived references to Activities or Views, unremoved listeners, callbacks, static references, and incorrectly scoped coroutines. Use lifecycle-aware ownership and inspect heap dumps with Android Studio.

### 124. What is ANR troubleshooting?

Inspect Play Console vitals and ANR traces, identify main-thread blocking or lock contention, and profile the problematic path. Move blocking work off Main and avoid synchronous I/O in lifecycle callbacks.

### 125. What is StrictMode?

StrictMode is a developer tool that can detect certain accidental main-thread disk or network operations and resource misuse. Enable it during development to find issues early.

### 126. What is unit testing?

Unit tests verify a small unit such as a use case, mapper, or ViewModel in isolation. Use fakes or mocks for dependencies and assert both successful and failure states.

### 127. What is an instrumented test?

An instrumented test runs on an Android device or emulator and can interact with framework components, databases, and UI. It is slower than a local JVM unit test but validates platform behavior.

### 128. What is Espresso?

Espresso is an Android UI testing framework for synchronizing and interacting with Views. Compose UI tests use Compose testing APIs instead.

### 129. What is MockK?

MockK is a mocking library designed for Kotlin. It supports mocks, stubs, verification, and coroutine-related testing helpers.

### 130. How do you test coroutines?

Use kotlinx-coroutines-test with runTest and a test dispatcher. Control virtual time and ensure launched work is completed or cancelled so tests are deterministic.

### 131. What is code coverage?

Code coverage measures which parts of code execute during tests. High coverage does not guarantee correctness; prioritize meaningful assertions and important business paths.

### 132. How do you investigate a crash in production?

Use crash reports and stack traces, group by root cause, reproduce with device/OS context, inspect recent changes, and add regression tests. Release a measured fix and monitor crash-free users afterward.

## 12. Real-World and Scenario-Based Questions

### 133. An API call is taking too long. How would you investigate it?

Separate DNS, connection, server, transfer, and parsing time where possible. Check network conditions and backend latency, inspect OkHttp timings, verify payload size, and use timeouts/retries carefully rather than blindly increasing timeouts.

### 134. The screen shows stale data after returning from another screen. What would you check?

Check the source of truth, repository cache policy, ViewModel lifetime, and whether refresh is triggered on navigation return. Ensure the UI collects lifecycle-aware state and that mutations update or invalidate cached data.

### 135. Your app crashes after device rotation. How would you debug it?

Inspect the crash trace for stale Activity/View references, duplicate observers, and assumptions about one-time initialization. Move screen state into a ViewModel, bind observers to the view lifecycle, and restore transient UI state appropriately.

### 136. A coroutine continues after the user leaves a screen. What could be wrong?

The work may be launched in GlobalScope or an application-wide scope. Launch screen work in viewModelScope or lifecycleScope according to ownership, and cancel child jobs when the operation is no longer relevant.

### 137. A search box fires an API request for every keystroke. How would you optimize it?

Debounce input, apply distinctUntilChanged, cancel obsolete requests with collectLatest, and consider minimum query length. Keep loading and error states consistent when requests are cancelled.

### 138. Two API requests need to run concurrently. How would you implement this?

Use coroutineScope with async for independent requests, then await both results. If one failure should not cancel the other, consider supervisorScope and handle each result explicitly.

### 139. A token expires while several requests are running. How do you handle refresh safely?

Coordinate refresh so only one refresh request runs at a time, queue or retry eligible requests after success, and prevent refresh recursion. If refresh fails, clear the session and route the user to authentication.

### 140. The app must work without internet. What architecture would you use?

Use a local database as the source of truth, a repository to synchronize remote data, and a work queue for pending writes. Define conflict handling, retry policy, and visible sync status.

### 141. A RecyclerView or LazyColumn scrolls poorly. What would you inspect?

Check expensive item binding/composition, unstable keys, nested scrolling, image decoding, repeated calculations, and oversized layouts. Profile frame timing and use paging for large datasets.

### 142. The app's startup time is high. How would you improve it?

Measure cold and warm startup, inspect startup traces, defer nonessential initialization, avoid blocking disk/network work on Main, use lazy initialization selectively, and baseline profile hot code paths.

### 143. How would you implement a logout flow?

Clear in-memory user state, revoke or invalidate server tokens where supported, remove locally stored credentials, clear user-specific caches and database rows as appropriate, cancel user-scoped work, and navigate to an unauthenticated destination.

### 144. How would you prevent duplicate form submissions?

Represent submission state explicitly, disable the submit action while a request is active, and enforce idempotency on the backend for operations where duplicate requests are harmful.

### 145. How would you handle a failed database migration in production?

Reproduce using a copy of the previous schema, inspect migration SQL and data assumptions, add migration tests for real upgrade paths, and ship a corrective migration. Avoid destructive fallback unless data loss is acceptable.

### 146. How would you make an app accessible?

Use meaningful labels and semantics, support TalkBack, maintain adequate contrast and touch targets, respect font scaling, avoid color-only communication, and test with accessibility services.

### 147. How would you structure a new Android project?

Separate app/presentation, domain, and data responsibilities where complexity justifies it. Use feature-oriented packages, ViewModels with immutable UI state, repositories, DI, centralized navigation, and unit tests for business logic.

### 148. How do you handle different screen sizes and densities?

Use dp and sp, responsive constraints or adaptive layouts, resource qualifiers only when needed, scalable components, and test multiple emulator/device configurations and font scales.

### 149. How would you support secure authentication?

Use HTTPS, short-lived access tokens and a secure refresh strategy, protect local credentials with Keystore-backed storage, validate sessions server-side, avoid logging secrets, and handle logout and token revocation.

### 150. A background upload must survive app closure. What would you choose?

For deferrable, persistent uploads, use WorkManager with network constraints and retry/backoff. For a user-visible transfer that must actively continue, evaluate an eligible foreground service and current Android restrictions.

### 151. How do you handle a dependency that is difficult to test?

Introduce an interface around the dependency, inject it, and provide a fake implementation in tests. Keep platform-specific code behind adapters so business logic can be tested locally.

### 152. Describe how you would release a stable Android update.

Run unit and UI tests, verify signing and versioning, inspect release build configuration, test on representative devices, use staged rollout, monitor crashes and ANRs, and prepare a rollback or hotfix plan.

## Final interview preparation checklist

- Explain one Android feature you owned end-to-end.
- Be ready to draw the data flow from UI to ViewModel, use case, repository, and data source.
- Practice coroutine cancellation, Flow collection, lifecycle handling, and API error handling.
- Prepare one production bug story with root cause, fix, regression test, and measurable result.
- Review the Android permissions and background execution rules for the minimum and target SDKs used by your projects.
