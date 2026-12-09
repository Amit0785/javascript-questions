# Kotlin Interview Questions and Answers — 3 Years of Experience

**139 practical interview questions with answers**, covering Kotlin language fundamentals, null safety, functions and collections, OOP, coroutines, Android development, architecture, testing, performance, and real-world scenarios.

**How to use this guide:** First learn the concept, then explain when you would use it, and finally support your answer with an example from a project. For scenario questions, use a real Situation–Task–Action–Result example rather than memorizing a generic story.

---
## Kotlin Fundamentals

### 1. What is Kotlin, and why is it used?

Kotlin is a statically typed, modern programming language that runs on the JVM and also targets Android, JavaScript, native platforms, and WebAssembly. It offers concise syntax, null safety, extension functions, coroutines, and strong Java interoperability. On Android it is the preferred language for new development because it reduces boilerplate while retaining access to the Java ecosystem.

### 2. What are the main advantages of Kotlin over Java?

Kotlin provides nullable and non-nullable types, data classes, smart casts, extension functions, properties, concise lambdas, coroutines, and sealed classes. These features make common code shorter and safer. Java remains fully interoperable, so teams can migrate gradually rather than rewriting an entire application.

### 3. Is Kotlin statically or dynamically typed?

Kotlin is statically typed: types are checked at compile time. Type inference often lets the compiler determine a variable's type from its initializer, so explicit type declarations are not always needed. Static typing catches many mistakes before runtime.

### 4. What is type inference?

Type inference means the compiler determines a value's type from context. For example, `val count = 10` is inferred as `Int`. It improves readability, but explicit types are useful for public APIs, complex expressions, and cases where the inferred type is not obvious.

### 5. Explain val and var.

`val` declares a read-only reference that can be assigned once; `var` declares a reassignable variable. A `val` reference does not make the referenced object immutable: a mutable list held by a `val` can still be modified. Prefer `val` unless reassignment is required.

### 6. What is the difference between const val and val?

`const val` is a compile-time constant and is restricted to top-level, object, or companion-object declarations with primitive or String types. A regular `val` is initialized at runtime and may hold the result of a function call. Use `const val` for fixed configuration values known at compile time.

### 7. What are Kotlin's basic data types?

Kotlin's common types include Byte, Short, Int, Long, Float, Double, Char, Boolean, and String. Unlike Java's primitive/wrapper distinction in source syntax, Kotlin presents these as types; the compiler may use JVM primitives where possible and boxed representations when required, such as for nullable values or generics.

### 8. Does Kotlin have primitive types?

Kotlin source code uses types such as `Int` and `Boolean`, not separate primitive declarations. On the JVM, the compiler can represent non-nullable values as Java primitives for efficiency, but may box them in nullable or generic contexts.

### 9. What is the difference between == and ===?

`==` checks structural equality by calling `equals()` safely, while `===` checks referential identity—whether two references point to the same object. Use `==` for comparing values and `===` only when object identity matters.

### 10. What are string templates?

String templates embed expressions in strings using `$name` or `${expression}`. For example, `"Hello, ${user.name}"`. They are more readable and safer than manual concatenation, especially when building messages or logs.

### 11. What is a range in Kotlin?

A range represents a sequence of values, commonly created with `..`, `until`, or `downTo`. `1..5` includes both endpoints; `1 until 5` excludes 5; `5 downTo 1` iterates downward. `step` changes the increment.

### 12. What are when and if expressions?

Both can return values. `if` is an expression with branches, while `when` supports multiple conditions, type checks, ranges, and subject-based matching. `when` is often clearer than long `if/else if` chains and can be exhaustive for sealed types and enums.

### 13. What is the Unit type?

`Unit` represents a function that returns no meaningful value, similar to Java's `void`. Unlike `void`, Unit is a real type with a single value, so it can be used in generic contexts. Most functions that omit a return type implicitly return Unit.

### 14. What is Nothing in Kotlin?

`Nothing` is a type with no values. A function returning Nothing never completes normally—for example, it always throws an exception or loops forever. It helps the compiler understand unreachable code and branches that cannot produce a value.

### 15. What is the difference between Any, Any?, and AnyRef?

`Any` is the non-null root type for Kotlin classes; `Any?` also permits null. Kotlin does not have a standard `AnyRef` type—on the JVM, Java's `Object` is the platform-level counterpart. Avoid confusing Kotlin's Any with Java's Object in generic and interoperability discussions.

## Null Safety and Type System

### 16. How does Kotlin provide null safety?

Kotlin distinguishes nullable types such as `String?` from non-null types such as `String`. The compiler requires null checks or safe handling before a nullable value is used as non-null. This prevents many accidental null dereferences, though Java platform types and explicit unsafe operations can still cause runtime failures.

### 17. Explain the safe-call operator (?.).

The safe-call operator invokes a property or function only when the receiver is non-null; otherwise the expression evaluates to null. For example, `user?.address?.city` safely traverses a nullable object graph without nested null checks.

### 18. What is the Elvis operator (?:)?

The Elvis operator supplies a fallback when the left expression is null. `val label = name ?: "Guest"` uses the name when present and Guest otherwise. It can also return or throw from a function, such as `value ?: return`.

### 19. What does !! do, and why should it be avoided?

`!!` converts a nullable expression to a non-null type and throws a NullPointerException if the value is null. It bypasses compiler protection, so prefer safe calls, Elvis defaults, validation, or explicit error handling. Use it only when a non-null invariant is genuinely guaranteed.

### 20. What is a smart cast?

After the compiler verifies a type or null check, it can automatically treat a value as the more specific type. For example, after `if (value is String)`, the compiler allows String operations. Smart casts require the value not to change unexpectedly between the check and use.

### 21. What are nullable and non-nullable types?

`String` cannot hold null, whereas `String?` can. The distinction is part of the type system and affects assignments, function parameters, and return values. Model absence explicitly with nullable types or result types rather than relying on undocumented null conventions.

### 22. What are platform types?

Platform types arise when Kotlin consumes Java declarations whose nullability is unknown or not fully expressed. Kotlin may allow flexible use of such values, but an unexpected null can still cause an NPE. Add Java nullability annotations and validate values at API boundaries.

### 23. What is a type cast in Kotlin?

`as` performs a cast and throws ClassCastException if it fails. `as?` performs a safe cast and returns null on failure. `is` and `!is` test a type and can enable smart casts without an explicit cast.

### 24. What is variance in generics?

Variance describes how generic types relate when their type arguments have inheritance relationships. `out T` is producer/covariant, allowing a subtype result to be used where a supertype is expected; `in T` is consumer/contravariant. Invariant types both consume and produce T.

### 25. Explain in and out keywords.

`out T` means the type parameter is produced and can be read safely; `in T` means it is consumed and can be written safely. For example, a source of `out Animal` can provide Cats, while a consumer of `in Cat` can accept Cats. This is Kotlin's declaration-site variance.

### 26. What is reified in Kotlin?

A reified type parameter is available at runtime inside an inline function. It allows checks such as `value is T` and access to `T::class` without passing a KClass explicitly. Reified parameters must be used with inline functions because ordinary JVM generics are erased.

### 27. What is type erasure?

On the JVM, generic type arguments are mostly removed at runtime. A `List<String>` and `List<Int>` do not have distinct runtime generic classes. Reified inline functions provide limited compile-time-assisted access to type information, but do not eliminate JVM erasure generally.

## Functions, Lambdas and Collections

### 28. What are default and named arguments?

Default arguments provide parameter values when callers omit them. Named arguments let callers identify parameters by name, improving readability and allowing optional arguments to be supplied without positional placeholders. They reduce the need for many overloaded methods.

### 29. What is a higher-order function?

A higher-order function accepts another function as a parameter, returns a function, or both. Collection operators such as `map`, `filter`, and `fold` are common examples. They make transformations composable and expressive.

### 30. What is a lambda expression?

A lambda is an anonymous function value, written with braces. It can capture variables from its surrounding scope. Lambdas are used for callbacks, collection transformations, event handlers, and coroutine builders.

### 31. What is the difference between a lambda and an anonymous function?

Both represent function values, but anonymous functions use the `fun` syntax and have return behavior closer to named functions. A lambda's `return` is usually non-local only when passed to an inline function; an anonymous function's return exits that anonymous function.

### 32. What is an inline function?

An inline function asks the compiler to substitute the function body at the call site, which can reduce lambda object and call overhead. It is useful for small higher-order functions, but excessive inlining increases generated code size. `noinline` and `crossinline` control lambda behavior.

### 33. Explain extension functions.

An extension function adds callable syntax to an existing type without modifying or inheriting from that type. It is resolved statically based on the declared receiver type, not dynamically based on the runtime object. Extensions cannot access private members of the extended class.

### 34. What is an infix function?

An infix function can be called without a dot or parentheses, such as `a to b`. It must be a member or extension function with one parameter and be marked `infix`. Use this syntax sparingly so expressions remain clear.

### 35. What is tail recursion?

A tail-recursive function makes its recursive call as the final operation. Kotlin's `tailrec` modifier allows the compiler to optimize eligible recursion into a loop, avoiding stack growth. The function must meet compiler restrictions for the optimization to apply.

### 36. What is the difference between List, MutableList, and ArrayList?

`List` exposes a read-only collection interface; `MutableList` exposes mutation operations. `ArrayList` is a concrete resizable-array implementation. A `List` reference does not guarantee deep immutability—the underlying object may still be mutable through another reference.

### 37. Compare map and flatMap.

`map` transforms each element into one result, preserving nesting if the transformation returns a collection. `flatMap` transforms each element into an iterable and flattens the results into one collection. Use flatMap for one-to-many transformations.

### 38. What is filterNotNull()?

`filterNotNull()` removes null elements from an iterable or sequence and returns a collection of non-null values with a narrowed element type. It is useful when processing API or legacy data that contains optional entries.

### 39. What is the difference between Sequence and List operations?

List operations such as map and filter generally create intermediate collections. Sequence operations are lazy and process elements through a pipeline, which can reduce allocations for large or multi-step transformations. For small collections, sequence overhead may outweigh the benefit.

### 40. What are associateBy, groupBy, and associate?

`associateBy` creates a map keyed by a selector, with later duplicate keys replacing earlier values. `groupBy` groups all matching elements into lists. `associate` maps each element to a key-value pair. Choose based on whether you need one value or all values per key.

### 41. Explain let, run, with, apply, and also.

These are scope functions. `let` and `also` use `it`; `run`, `with`, and `apply` use `this`. `let`, `run`, and `with` return the lambda result; `apply` and `also` return the receiver. `apply` is useful for configuration, `also` for side effects, and `let` for nullable transformations.

### 42. What is destructuring declaration?

Destructuring extracts components from an object into variables, such as `val (name, age) = person`. It works through `componentN()` functions, which data classes generate automatically. It is convenient for pairs, map entries, and data classes.

## Object-Oriented Kotlin

### 43. What are classes and objects in Kotlin?

A class defines a type and its members; an object declaration creates a singleton instance. Kotlin classes are final by default, so inheritance requires `open` or `abstract`. Object declarations are useful for stateless shared services, though dependency injection is often better for testable application architecture.

### 44. Explain primary and secondary constructors.

The primary constructor is declared in the class header and can define properties using `val` or `var`. Secondary constructors are declared in the class body and must delegate to the primary constructor, directly or indirectly. Initialization order includes property initializers and init blocks before secondary constructor bodies.

### 45. What is an init block?

An `init` block runs during object construction as part of primary-constructor initialization. Multiple init blocks and property initializers execute in their textual order. Use it for validation or initialization that cannot be expressed directly in property declarations.

### 46. What are data classes?

A data class is intended to hold data. The compiler generates `equals`, `hashCode`, `toString`, `componentN`, and `copy` based on properties in the primary constructor. At least one parameter is required, and data classes cannot be abstract, open, sealed, or inner.

### 47. What is the copy() function in a data class?

`copy()` creates a new instance using existing property values unless replacements are supplied. It is a shallow copy: nested mutable objects are shared, not cloned. It is commonly used for immutable state updates, such as `state.copy(isLoading = false)`.

### 48. What is an enum class?

An enum class defines a fixed set of named constants. Each entry is an instance of the enum type and can have properties or methods. Enums work well for small, closed sets such as status values; sealed classes are more flexible when each case needs different data.

### 49. What is a sealed class or sealed interface?

A sealed hierarchy restricts which types can directly implement or extend it. This lets `when` expressions be exhaustive and is useful for representing finite states such as Loading, Success, and Error. Sealed interfaces allow a type to participate in multiple interface hierarchies.

### 50. What is an abstract class?

An abstract class cannot be instantiated and may contain abstract members that subclasses must implement. It can also hold state, constructors, and concrete behavior. Use interfaces for contracts and abstract classes when shared state or base implementation is genuinely needed.

### 51. What is an interface in Kotlin?

An interface defines a contract and may provide default method implementations and property declarations without backing fields. A class can implement multiple interfaces. Interfaces are useful for abstraction, dependency inversion, and test doubles.

### 52. What is the difference between open, final, and abstract?

`final` prevents overriding or inheritance and is the default for Kotlin classes and members. `open` permits inheritance or overriding. `abstract` declares an incomplete class or member that must be implemented by a concrete subclass.

### 53. What are visibility modifiers in Kotlin?

Kotlin provides public, private, protected, and internal. Public is the default; private limits visibility to the containing scope; protected is visible in the class and subclasses; internal is visible within the same module. JVM bytecode visibility can have some implementation nuances.

### 54. What is an inner class?

A nested class is static-like by default and does not hold an implicit reference to the outer instance. An `inner` class does hold a reference to its outer instance and can access its members. Avoid inner classes when the outer reference could unintentionally retain an Activity or other lifecycle object.

### 55. What is an object expression?

An object expression creates an anonymous object, often to implement an interface or subclass a type for a one-off use. It is useful for listeners and small adapters, although lambdas are simpler for single-method interfaces.

### 56. What is a companion object?

A companion object is a singleton associated with a class. It can contain factory methods and class-level constants or helpers. It is not exactly a Java static member, but Kotlin can expose selected members to Java using `@JvmStatic` or `@JvmField`.

### 57. Explain delegation in Kotlin.

Delegation lets a class forward an interface implementation to another object using `by`, reducing boilerplate. Kotlin also supports delegated properties such as `lazy`, `observable`, and custom delegates. Delegation favors composition over deep inheritance.

## Coroutines and Concurrency

### 58. What are Kotlin coroutines?

Coroutines are lightweight units of asynchronous work that can suspend without blocking a thread. They are useful for network requests, database operations, and coordinating concurrent tasks. They are not automatically parallel: dispatchers and execution context determine where work runs.

### 59. What is a suspend function?

A suspend function can pause and resume without blocking the underlying thread. It can call other suspend functions and must be invoked from a coroutine or another suspend function. The `suspend` keyword does not itself create a new thread.

### 60. What is CoroutineScope?

A CoroutineScope defines the lifecycle and context for coroutines launched within it. Structured concurrency ties child coroutines to a parent scope, so cancellation and failures can be managed predictably. Prefer lifecycle-aware scopes such as viewModelScope in Android.

### 61. What is Job?

A Job represents a coroutine's cancellable lifecycle. It can be active, completed, cancelled, or in another lifecycle state. Parent-child Job relationships enable structured cancellation; cancelling a parent normally cancels its children.

### 62. Compare launch and async.

`launch` starts a coroutine and returns a Job; it is used when no result value is needed. `async` returns a Deferred<T>, whose result is obtained with `await()`. Use async for concurrent computations that produce values, and handle failures rather than launching unobserved Deferred work.

### 63. What is Dispatchers.IO?

Dispatchers.IO is intended for blocking I/O work such as file or legacy blocking network operations. It uses a shared pool optimized for blocking tasks. Modern suspending libraries may already manage their own threads, so do not switch dispatchers without a reason.

### 64. Compare Dispatchers.Main, Default, and IO.

Main is for UI work and must not be blocked. Default is for CPU-intensive work such as sorting or parsing. IO is for blocking I/O. In Android, update UI on Main and move expensive CPU or blocking operations to an appropriate dispatcher.

### 65. What is withContext()?

`withContext()` suspends the current coroutine while executing a block in a specified context, then returns its result. It is commonly used to move blocking or CPU-heavy work away from the UI thread while preserving structured concurrency.

### 66. What is coroutine cancellation?

Cancellation is cooperative. Suspending functions from kotlinx.coroutines generally check cancellation, while CPU loops should periodically call `ensureActive()` or check `isActive`. Catching CancellationException and swallowing it can break structured cancellation; rethrow it after cleanup.

### 67. What is a SupervisorJob?

A SupervisorJob allows child coroutines to fail independently without automatically cancelling their siblings. It is useful when independent UI tasks should not cancel one another. It does not mean failures should be ignored; each child still needs appropriate error handling.

### 68. What is the difference between coroutineScope and supervisorScope?

`coroutineScope` fails as a unit: a child failure cancels the scope and its other children. `supervisorScope` isolates child failures from sibling cancellation. Choose based on whether the tasks form one logical operation or can succeed independently.

### 69. What are Flow and StateFlow?

Flow is an asynchronous stream that can emit multiple values over time and is usually cold. StateFlow is a hot state holder that always has a current value and replays the latest value to new collectors. StateFlow conflates updates and is commonly used to expose UI state.

### 70. What is SharedFlow?

SharedFlow is a hot broadcast stream that can have multiple subscribers and configurable replay and buffering. Unlike StateFlow, it does not require an initial state value. It is useful for shared events or broadcasts, but event delivery and replay semantics should be designed carefully.

### 71. What is the difference between cold and hot Flow?

A cold Flow starts its upstream work separately for each collector. A hot stream exists independently of collectors and can share emissions among them. Flow is generally cold; StateFlow and SharedFlow are hot.

### 72. How do you handle exceptions in coroutines?

Use try/catch around the suspending operation, preserve CancellationException, and use CoroutineExceptionHandler for uncaught exceptions from suitable root coroutines such as launch. async exceptions are generally observed through await. Prefer handling errors near the layer that can make a meaningful decision.

### 73. What is a race condition, and how can you prevent it?

A race condition occurs when the result depends on unpredictable timing between concurrent operations. Prevent it with confinement to one dispatcher/thread, Mutex, atomic operations, immutable state, or a database transaction. Select the smallest synchronization mechanism that protects the invariant.

### 74. What is Mutex in coroutines?

Mutex is a coroutine-friendly mutual-exclusion primitive. `withLock` suspends while waiting rather than blocking a thread and ensures the lock is released when the block completes. Avoid holding a lock across unrelated or long-running work.

### 75. What is a Channel?

A Channel is a coroutine communication primitive for sending values between coroutines. It can be rendezvous or buffered and supports close and cancellation. For broadcast state, SharedFlow is often a better fit; for a single-consumer work queue, a Channel may be appropriate.

## Android Development with Kotlin

### 76. What is an Activity?

An Activity is an Android application component that represents a screen or an entry point for user interaction. It has a lifecycle managed by the system and should delegate business logic to testable classes such as ViewModels and repositories.

### 77. Explain the Android Activity lifecycle.

The key callbacks are onCreate, onStart, onResume, onPause, onStop, and onDestroy. They describe creation, visibility, foreground interaction, loss of focus, invisibility, and destruction. Save transient UI state appropriately and do not assume onDestroy is always called.

### 78. What is a Fragment?

A Fragment is a reusable portion of UI hosted by an Activity or another Fragment. It has its own lifecycle, which is tied to but distinct from its host and view lifecycle. Observe UI data with viewLifecycleOwner to avoid updating a destroyed view.

### 79. What is the difference between Activity and Fragment?

An Activity is an application component and can be an entry point; a Fragment is a reusable UI controller hosted inside an Activity. Fragments have a separate view lifecycle and are useful for modular screens, navigation, and adaptive layouts.

### 80. What is a ViewModel?

A ViewModel stores and manages UI-related state across configuration changes. It should not hold references to Activities, Views, or other lifecycle-bound objects. AndroidX ViewModel integrates with viewModelScope for lifecycle-aware coroutine work.

### 81. What is LiveData?

LiveData is a lifecycle-aware observable data holder that dispatches updates to active observers. It remains supported, though Kotlin Flow and StateFlow are common choices in newer coroutine-based architectures. Choose one consistently and understand lifecycle collection.

### 82. What is Jetpack Compose?

Jetpack Compose is Android's declarative UI toolkit. Developers describe UI as composable functions of state, and Compose updates the UI when observed state changes. It reduces XML and imperative view manipulation and works alongside the traditional View system.

### 83. What is recomposition in Compose?

Recomposition is the process of re-executing composable functions when state they read changes. Compose can skip work when it determines inputs are unchanged. Keep composables side-effect-free, use stable state, and avoid expensive calculations directly in frequently recomposed code.

### 84. What is remember in Compose?

`remember` stores a value across recompositions while the composable remains in the composition. It is not retained across Activity recreation or process death. Use rememberSaveable for values that should be saved through supported saved-state mechanisms.

### 85. What is rememberSaveable?

`rememberSaveable` saves supported values across recomposition and configuration changes, and can restore them after process recreation when saved instance state is available. It is intended for small UI state, not large domain objects or persistent application data.

### 86. What are LaunchedEffect and DisposableEffect?

`LaunchedEffect` starts a coroutine tied to a composable's presence and restarts when its keys change. `DisposableEffect` runs setup and a matching cleanup when keys change or the composable leaves composition. Use effects for controlled side effects, not ordinary state derivation.

### 87. What is a Modifier in Compose?

Modifier decorates or configures a composable, for example by setting size, padding, click behavior, or semantics. Modifier order matters because each element wraps the result of the previous one. Reuse common modifier chains where it improves clarity.

### 88. What is LazyColumn?

LazyColumn is Compose's vertically scrolling list that composes and lays out visible items as needed. Provide stable keys for items when possible so state and item identity remain correct when the list changes.

### 89. What is RecyclerView?

RecyclerView is a View-system component for efficiently displaying large or changing data sets by recycling item views. It commonly uses an Adapter, ViewHolder, and LayoutManager. In Compose, LazyColumn and LazyRow cover many similar list use cases.

### 90. What is an Intent?

An Intent is a messaging object used to request an action from another Android component. Explicit intents identify a target component; implicit intents describe an action and data so Android can find a suitable component. Intents can carry extras and flags.

### 91. What is an Intent Filter?

An intent filter declares which implicit intents a component can handle, using action, category, and data constraints. It is commonly used for deep links, sharing, and launcher activities. Exported components and filters must be configured carefully for security.

### 92. What is a Service?

A Service is an Android component for work that may continue without a visible UI. A started service and a bound service have different interaction models. A service does not automatically run on a background thread; work must be scheduled or dispatched appropriately.

### 93. What is a Foreground Service?

A foreground service performs user-noticeable ongoing work and must show a notification. Modern Android versions impose service-type, permission, and launch restrictions. Use it only for work that genuinely needs immediate, ongoing execution visible to the user.

### 94. What is WorkManager?

WorkManager is Android's recommended API for deferrable, guaranteed background work that should persist across app restarts and device reboots. It supports constraints, retries, and chaining. It is not intended for exact-time execution or continuous user-visible work.

### 95. Compare WorkManager, Service, and AlarmManager.

WorkManager is for deferrable reliable work; a Service is for ongoing work or binding while the app process is alive, subject to background limits; AlarmManager is for time-based triggers, including exact alarms where permitted. Choose based on timing, persistence, and user visibility requirements.

### 96. What is a BroadcastReceiver?

A BroadcastReceiver responds to broadcast Intents from the system or apps. Keep onReceive short; for longer work, enqueue WorkManager or use another permitted mechanism. Android restricts many manifest-declared implicit broadcasts to improve performance and privacy.

### 97. What is a ContentProvider?

A ContentProvider manages and exposes structured data through a standard content URI interface. Other apps can access it through ContentResolver when permissions allow. It is often used for sharing data across application boundaries.

### 98. What is Android Navigation Component?

The Navigation component manages app navigation through a navigation graph, NavController, and destinations. It supports back-stack behavior, arguments, deep links, and integration with Fragments and Compose. Avoid passing large objects between destinations; pass stable identifiers instead.

### 99. How do you call REST APIs in Kotlin Android?

A common stack is Retrofit with OkHttp and Kotlin serialization or Moshi. Define typed service interfaces, execute suspend calls from a repository, map transport errors into domain results, and expose state through a ViewModel. Add timeouts, authentication handling, and tests.

### 100. How do you store data locally in Android?

Use DataStore for small preference or typed key-value data, Room for relational structured data, and files for file-oriented content. Avoid storing secrets in plain preferences. Select storage based on query needs, consistency, size, and security requirements.

### 101. What is Room?

Room is an abstraction over SQLite that provides entities, DAOs, compile-time query validation, and migration support. It integrates with Flow and suspend functions. Use explicit migrations and test schema changes to avoid data loss.

### 102. What is DataStore?

DataStore is an asynchronous, transactional data storage solution for small amounts of key-value or typed data. It uses Flow to expose updates and avoids some drawbacks of SharedPreferences. Use Room when data needs relational queries or complex partial updates.

### 103. What is the difference between SharedPreferences and DataStore?

SharedPreferences is a synchronous key-value API and can contribute to main-thread blocking. DataStore is asynchronous, coroutine/Flow-based, and transactional. For new Kotlin code, DataStore is generally preferred for settings; Room is better for structured relational data.

### 104. How do you handle runtime permissions?

Declare required permissions, explain sensitive access when appropriate, request them at the point of need, and handle granted, denied, and permanently denied states. Re-check permission before the protected operation because users can revoke permissions at any time.

### 105. What is a PendingIntent?

A PendingIntent is a token that lets another process perform an operation on an app's behalf later. It is used by notifications, alarms, and widgets. Set appropriate mutability flags and use explicit intents where possible to reduce security risks.

### 106. How do you handle configuration changes?

Android may recreate an Activity for changes such as rotation, locale, or theme. Keep durable UI state in ViewModels, save small transient state with saved-state APIs, and persist important data in a repository or database. Do not rely on static fields or onDestroy for preservation.

### 107. What is ANR?

ANR means Application Not Responding. It occurs when the main thread is blocked for too long or certain component callbacks do not respond within system limits. Diagnose with traces and profiling, then move blocking I/O and expensive work off the main thread.

### 108. How do you prevent memory leaks in Android?

Avoid retaining Activity, Fragment, or View references beyond their lifecycle. Clear view binding in Fragment onDestroyView, collect flows with lifecycle-aware APIs, unregister listeners, cancel work, and inspect heap dumps with Android Studio Profiler or LeakCanary.

### 109. What is ProGuard or R8?

R8 shrinks, optimizes, and obfuscates Android bytecode as part of the build. Keep rules preserve classes or members needed by reflection, serialization, JNI, or libraries. Test minified release builds because debug builds may hide missing keep-rule problems.

### 110. What is the difference between debug and release builds?

Debug builds are optimized for development and typically debuggable, while release builds are optimized, may be minified, and are signed for distribution. Release configuration should protect secrets, use production endpoints, and be tested independently.

## Architecture, Testing and Practical Scenarios

### 111. What is MVVM?

Model-View-ViewModel separates UI rendering from UI state and business logic. The View observes state from the ViewModel, while repositories provide data. MVVM improves testability and separation of concerns, but avoid turning ViewModels into oversized service-locator classes.

### 112. What is Clean Architecture?

Clean Architecture separates domain rules from infrastructure and UI details. A common Android arrangement has presentation, domain, and data layers, with dependencies pointing inward. Apply it pragmatically; excessive interfaces and layers can add complexity without meaningful benefit.

### 113. What is repository pattern?

A repository provides a consistent interface to data sources such as network and database. It can coordinate caching, synchronization, and mapping. It keeps ViewModels independent of transport and persistence details.

### 114. What is dependency injection?

Dependency injection supplies an object's dependencies from outside rather than constructing them internally. It improves testability, modularity, and lifecycle management. Android projects commonly use Hilt or Dagger, while smaller projects may use manual constructor injection.

### 115. What is Hilt?

Hilt is a dependency injection library built on Dagger with Android-specific components and generated integration. It manages dependency graphs and scopes such as application and ViewModel lifetimes. Understand component scopes and avoid injecting lifecycle-bound objects into longer-lived components.

### 116. What is unit testing in Kotlin?

Unit tests verify a small unit of behavior in isolation, usually on the JVM. Use JUnit, fakes or mocks, and deterministic inputs. For coroutine code, use kotlinx-coroutines-test and control the test scheduler rather than relying on real delays.

### 117. How do you test suspend functions?

Use `runTest` from kotlinx-coroutines-test to execute suspending test code with a test scheduler. Inject dispatchers where needed, advance virtual time for delays, and assert results and state transitions. Avoid `Thread.sleep`, which makes tests slow and flaky.

### 118. How do you test Flow?

Collect the Flow in a coroutine test, use Turbine where appropriate, and control virtual time for time-based operators. For StateFlow, assert its current value and relevant emissions. Ensure collectors are cancelled or scoped so tests do not hang.

### 119. What is instrumented testing?

Instrumented tests run on an Android device or emulator and can exercise framework components, UI, databases, and integration behavior. They are slower than local unit tests, so keep them focused on behavior that requires Android runtime support.

### 120. What is Espresso?

Espresso is an Android UI testing framework for synchronizing with the UI thread and interacting with Views. It supports assertions, actions, and matchers. Compose UI has its own testing APIs, while hybrid apps may use both approaches.

### 121. How do you debug a production crash?

Start with crash reports, stack traces, app version, device/OS details, and reproduction steps. Group by root cause, inspect relevant code and recent changes, reproduce locally, add a focused regression test, and release a monitored fix. Avoid logging sensitive user data.

### 122. How do you optimize Android app performance?

Measure before optimizing. Use Android Studio Profiler, Macrobenchmark, Baseline Profiles, and system traces to identify startup, rendering, memory, or CPU bottlenecks. Reduce main-thread work, optimize images and lists, avoid unnecessary recompositions, and cache carefully.

### 123. How do you improve app startup time?

Measure cold and warm startup, defer nonessential initialization, avoid synchronous disk/network work on the main thread, initialize libraries lazily where safe, and use Baseline Profiles. Track regressions with startup benchmarks rather than relying on subjective feel.

### 124. How do you handle network failures?

Represent loading, success, empty, and error states explicitly. Apply timeouts, bounded retries with backoff for transient failures, and avoid retrying non-idempotent operations blindly. Provide offline or cached behavior where the product requires it and expose actionable messages to the UI.

### 125. How do you implement pagination?

Use Paging 3 where suitable. Define a PagingSource or RemoteMediator for network-plus-database scenarios, expose PagingData from the ViewModel, and render it with LazyColumn or RecyclerView. Handle refresh, append errors, empty states, and duplicate requests.

### 126. How do you secure sensitive data on Android?

Minimize what is stored, use HTTPS, protect credentials with Android Keystore-backed encryption where appropriate, and avoid hardcoding secrets in the APK. Apply least-privilege permissions, validate server-side authorization, and do not log tokens or personal data.

### 127. How do you manage authentication tokens?

Keep short-lived access tokens in memory when practical and protect refresh credentials using secure storage backed by Android Keystore. Centralize refresh logic, prevent concurrent refresh races, handle revocation and expiry, and never treat client-side checks as authorization.

### 128. How do you handle deep links?

Declare and validate supported URI patterns, route them through a central navigation layer, and validate all incoming parameters. Use verified App Links for owned web domains where possible. Never trust a deep-link parameter as authorization to access protected data.

### 129. How would you implement a dynamic image list from an API?

Parse the API response into a typed model, expose the list through a repository and ViewModel, and render it with LazyColumn or RecyclerView. Use an image-loading library such as Coil, stable item IDs, placeholders, error images, and appropriate caching. Validate URLs and avoid loading full-resolution images into small thumbnails.

### 130. How would you fix a background task that stops after the app is killed?

First identify whether the work is deferrable or truly ongoing. Use WorkManager for persistent deferrable work with constraints and retries; use a correctly declared foreground service only for eligible user-noticeable ongoing work. Account for Android version restrictions, notification requirements, battery optimizations, and OEM behavior.

### 131. How do you handle duplicate API requests?

Disable or debounce repeated user actions when appropriate, use request state in the ViewModel, and make server operations idempotent where possible. For shared data streams, use operators such as distinctUntilChanged or shareIn when their semantics fit. Do not rely solely on UI prevention for correctness.

### 132. What is a memory leak caused by a coroutine?

A coroutine can leak work or references when launched in a scope that outlives the screen or owner. Use lifecycle-aware scopes, cancel child work when no longer needed, avoid capturing Views in long-lived lambdas, and inspect jobs and heap references during debugging.

### 133. How do you resolve a Kotlin-Java interoperability issue?

Check nullability annotations, platform types, generated JVM signatures, and differences in properties, getters, overloads, and checked exceptions. Use annotations such as @JvmStatic, @JvmOverloads, and @Throws when Java callers need specific signatures. Add tests at the language boundary.

### 134. What is your approach to code review?

Review correctness, lifecycle safety, concurrency, error handling, security, performance, readability, and test coverage. Ask for focused changes and explain the risk rather than merely prescribing style. Prefer automated formatting and static analysis for mechanical rules.

### 135. How do you structure a medium-sized Android project?

Organize by feature or domain with clear presentation, domain, and data responsibilities. Keep shared modules small and stable, define API boundaries, and avoid circular dependencies. Add modularization when build time, ownership, or reuse justifies its maintenance cost.

### 136. Describe a challenging Kotlin/Android issue you solved.

A strong answer should follow Situation, Task, Action, Result. Explain the user-visible symptom, how you gathered evidence, the root cause, the code-level fix, and how you prevented regression with tests or monitoring. Use a real example from your experience and quantify the impact only when you can substantiate it.

### 137. How do you explain trade-offs between Flow and callbacks?

Callbacks are straightforward for one-off asynchronous results but can become nested and difficult to cancel or compose. Flow models streams with operators, cancellation, and structured collection. Use the abstraction that matches the data lifetime and avoid converting everything into Flow without a clear benefit.

### 138. What should you consider when upgrading Kotlin or Android Gradle Plugin?

Check compatibility among Kotlin, AGP, Gradle, Compose compiler/plugin, KSP or kapt, and third-party libraries. Review migration notes, update in a branch, run clean builds and tests, inspect deprecations, and verify release/minified builds and CI environments.

### 139. How do you handle an app that works in debug but fails in release?

Compare build variants, signing, manifest placeholders, API endpoints, shrinker rules, reflection, and network security configuration. Reproduce using a minified release build, inspect mapping files and crash traces, and add a release-variant smoke test to catch regressions.

---
## Final preparation checklist

- Be able to write Kotlin code for null handling, collections, data classes, sealed classes, extension functions, and higher-order functions.
- Explain coroutine cancellation, structured concurrency, dispatchers, exception handling, Flow, StateFlow, and SharedFlow.
- Review Activity and Fragment lifecycles, intents and intent filters, services, WorkManager, permissions, and background execution restrictions.
- Be ready to discuss MVVM, repositories, dependency injection, Room, DataStore, Retrofit, testing, and performance profiling.
- Prepare two or three genuine project examples: a production bug, a performance improvement, and a design or architecture decision.

**Interview tip:** At the three-year level, interviewers usually expect more than definitions. Explain the trade-off, lifecycle implications, failure cases, and how you tested the implementation.