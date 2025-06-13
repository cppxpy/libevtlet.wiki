**Design Notes (Misc)**

The following may represent something of an internal/shareable notes page for libevt development.

# evt API updates

## `evt` as iteration source / generator / pseudo-container

The base `evt` class may provide a sort of event-like interface for calling a function asynchronously, in a methodology like "call and yield until return", with an an effect of producing exactly one result value and exactly one `done` state for the called function. 

Using such as [`boost::this_fiber::yield()`](https://beta.boost.org/doc/libs/1_88_0/libs/fiber/doc/html/fiber/fiber_mgmt/this_fiber.html#this_fiber_yield) within `evt_fiber` virtual methods, or the methodology described in [_Context switching with call/cc_](https://live.boost.org/doc/libs/1_88_0/libs/context/doc/html/context/cc.html) for `evt_cc` virtual methods, it should be possible for the `evt::dispatch()` method to _yield_ without necessarily being _done_.

The API could be updated to provide support for an `evt_gen` generator interface
- This interface may be able to reuse the mutex and condition structures already provided for with the one-call evt implementations in `evt_fiber` and `evt_cc`
- The methods `ready()` and `next()` could be added to `evt_gen` along with an update to the specification of `evt_gen::get()`
- `evt_gen::get()` may continue to provide the current value produced under the `func()` <u>for some current iteration</u>, while `evt_gen::next()` would in effect consume the current value and _advance the generator_
- Corresponding with any updates for exception handling and exception delivery towards  `get()`, both `evt_gen::next()` and `evt_gen::get()` may be specified as to throw some specific type of exception, such that may represent an analogy to Python's _stop iteration_ exception. 
- The condition of "No further iterations" should be indicated to `evt_gen::dispatch()` by some consistent means. This could use a fiber future, for instance -- stored as a data member and accessible under some protected `get_future()` method, such as to be available to the `evt_gen::func()` implementation --- to be consumed by at most one call to either of `evt_gen::next()` or `evt_gen::get()`, generally via `evt_gen::dispatch()`. When this condition is reached, the `evt_gen` object would be considered `done` and the corresponding exception raised under any yielding call to `get()` or `next()`. As to whether the `evt_gen` object may also be considered as `excepted` in this case, this should probably not be so ... unless an exception would be produced under the  `evt_gen::func()` between the two instants of when the "no further iterations" condition is indicated and when the `evt_gen::func()` call has returned.

## Exception Capture

On any any _condition of exception_ from within the `evt::func()` call, some object should be made available as to indicate the _condition of exception_ to any `evt::get()` call. 

Towards one approach:
- Use boost outcome's `outcome` mechamism with an extension of boost exception's `err_info` to indicate the _failure condition_ 
- declare `dispatch()` as `noexcept`
- add `optional_t<err_info&> get_err_info()` returning a nullopt-initialized optional_t when none
    - note: After some testing with `std::optional` and [beman/optional](https://github.com/bemanproject/optional/) it may seem that `optional_t<T&>` will _always copy_. As such, it might not be used as readily with any _non-copyable reference_ types such as the `fiber` type from boost fiber.
    - Needs test: `evt<T>` with `T` denoting a reference type `S&` 
        - Workaround/tested: Using a pointer type,  `T = S*`
        - Also needs test: `evt<T>` for a _non-copyable reference_ type `T`, e.g if the `evt::func()` would return a boost fiber
    - This quality of these two implementations of `optional_t` can be related to a context of each of the `evt_fiber` or `evt_cc` implementations, with regards to a concept of using `optional_t<T>` as the type for the internal storage of some return value from the `evt::func()`. (General analogy: Using the `optional_t` as like a _shared future_)
    - In these two `evt` implementation classes, this quality has also been related -- in effect -- to how the "Done" state is determined for the `evt` object, moreover to how any synchronization is performed between the `dispatch()` and `get()` methods. In effect, the `evt` object is considered `done` in these implementations, once the  `optional_t<T> m_value` member has a value. (This is accompanied generally with the condition of a mutex being held while the state of the `m_value` is checked)
    - In effect, this usage of `optional_t` allows for the `m_value` data member to be initialized without receiving the _result value_ for the `evt` instance. 
   - For how the `optional_t` type -- i.e `std::optional` or [beman/optional](https://github.com/bemanproject/optional/) as determined at build time -- has been used in managing the storage for a sort of conditional `m_value` value in the `evt_fiber` and `evt_cc` classes, it may resemble a _shared future_ in this usage. 
   - Corresponding to this _conditional object storage_, a single mutex has been applied  for purpose of synchronizing any checks deriving from the state of `m_value` for the object. (In the initial, now default implementation, this would be provided with a boost fiber mutex. Presently, this would be the same mutex as used for the condition variable such that would be notified under `dispatch()` when the single call to `func()` has completed)
   - If there may be some other approach for the `m_value` storage such that could be applicable for _non-copyable reference_ types, perhaps it could  be tested with an `optional_t<fiber&>` and ostensibly adopted as `optional_t<T&> m_value` in those `evt` template subclasses, `evt_fiber` and `evt_cc`. Perhaps it could be applied similarly for an `optional_t<outcome_t<T>> m_value` instance, and such as to limit any copying of an initial `outcome_t<T>` object.
   - Needs test: Use a _shared future_, with an implementation from boost fiber
- add `optional_t<bool> get_excepted()` returning a nullopt-initialized optional_t when not `done()`
- re-raise any original exception under `get()`
- Add a state flag, `STATE_EXCEPTED`
- TBD: Nested exceptions w/ boost exception `err_info`

## Callbacks

- Using boost intrusive, define a list-like _callback binder_ sequence (by default: empty, null initial pointer) for each `evt`.
(TBD: When accessing this object for 'check and add or call now' or 'remove and call never / cancel', hold the lock being used for the condition variable)
- Allow for callbacks to be defined as to be called after exception (receiving `err_info&`), or after completion (i.e without exception) (receiving `T&`), or after either case (receiving the `outcome&`)
- Allow for callbacks to be removed from the callback sequence (Return `std::unique<callback_id_t>` on registration; Use the `callback_id_t*` for removal) returning false if no callback was removed
- When calling each callback, remove and dispose the corresponding _callback binder_ (on success, or on exception)
- On exception in callback: TBD
- Acess though `evt.and_then()` for on-success callbacks, `evt.or_else()` for on-exception callbacks, and `evt.and_always()` for any-case callbacks. (In each of those: If the evt has completed, then call the calback at that time)
- TBD additional support for cancellation -- callbacks via `evt.or_if_cancelled()` (??)

## Cancellation Support

- TBD: Defining the "cancellation flag" 
- Should allow for the `func()` to not be called within `dispatch()` if the cancellation flag has been set
- If the cancellation flag is stored internal to the evt object, this may allow for the `func()` to check the "cancellation flag" during its runtime, e.g on each iteration of some routine
- May add some more overhead to how the `func()` is dispatched, as well as for functions providing information about _state_ and _result value_ of the evt object. (State can be addressed with an enum flag denoting "cancelled"; An additional function can be added to check the cancelled state. `get()` or `get_err_info` could raise a `CancelledError` on such condition.)


## Scheduling

Refer to documentation for boost fiber and boost asio

### Scheduler class
- `boost::fibers::use_scheduling_algorithm<T >` for T ...
    - (default, all fibers in main thread)
    - `boost::fibers::algo::work_sharing`
    - `boost::fibers::algo::work_stealing`
    - other (user defined)
- thread pool
    - runtime option: thread pool size
    - runtime option: eager worker thread creation (?) (default: false) 
- thread shutdown 


## Integration with libev

Topic: libev watcher types 

## Integration with libuv

Topic: Similarities with watcher types in libev; Uniform interface in  methods available via gevent's `Hub.loop` data member.

# "To Do" in the project scope

## Documentation

- doxygen
- m.css
- move current README content to doxygen pages

Pages to provide:
- At least one documentation page should be provided withn an overview of CMake cache variables availalbe under this project's CMake scripting
- Move the cmake presets description from the README to a page here
- Project history : move this from the README
- "See Also" : Move this from the README; Note the similar content at the Wiki here
- Assuming a stable API, something towards examples:  Using `evt` subclasses; Scheduling; ...

## Testing - use Catch2

This project has produced a couple of short `main()` programs under the testing directory. These would not comprise any from of comprehensive API tests.

## Benchmarks / Performance Metrics

[nonius](https://github.com/libnonius/nonius) could be used under tests, for purposes of benchmarking and performance analysis.

This would serve to introduce a new cache option during build.

## Testing - CI at GitHub

### Testing with Conditional API dependencies

- For the portable optional_t and exit scope handling: Run each unit series of test under each of the four possible combinations here, using the corresponding set of CMake definitions for each combination

### Testing with CMake Build Types

- Run each of the `Debug`, `RelWithDebInfo`, and `Release` builds types (CMake) under GitHub Actions
  - Ensure tests are run under all build types
  - Provide a test series that can be run under `Release` builds
    - TBD: Reusing tests for Catch2 under non-debug builds
  - Run each of these builds under a corresponding CMake preset from the libevtlet project, for each supported build platform 
    - Supported: Linux, MSVC
    - TBD: Unsigned builds, absent of any Mac App Store credentials for OS X
    - Concept: Testing the build preset configuration, while testing the build under each preset

