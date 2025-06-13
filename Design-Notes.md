**Design Notes (Misc)**

The following may represent something of an internal/shareable notes page for libevt development.

# evt API updates

## Exception Capture

- Use boost outcome with boost exception's err_info on exception from `func()`
- declare `dispatch()` as `noexcept`
- add `optional_t<err_info&> get_err_info()` returning a nullopt-initialized optional_t when none
- add `optional_t<bool> get_excepted()` returning a nullopt-initialized optional_t when not `done()`
- re-raise any original exception under `get()`
- Add a state flag, `STATE_EXCEPTED`
- TBD: Nested exceptions w/ boost exception `err_info`

## Callbacks

- Using boost intrusive, define a list-like _callback binder_ sequence (by default: empty, null initial pointer) for each `evt`.
(TBD: When accessing this object for 'check and add or call now' or 'remove and call now', hold the lock being used for the condition variable)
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

## Debug / Tracing

Considering the present implementation of the evt_fiber and evt_cc types, and with regards to the lot of "Debug printout" messages in the source code: These message strings may serve some some purposes for analysis under tests, but may appear fairly distracting as towards the underlying API. 

It may be ideal if these messages could be produced from within some form of a monitor thread, enabled only when direclty requested. The monitor thread could provide some form of a thread-safe event notifier function and may record the chron clock time when this function is called. This thread itself could operate as to produce the message output on stderr. (This might vaguely resemble the audit check support in Python). The calls to this monitor thread could be disabled when the source is compiled under `-DNDEBUG` 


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

- For the portable optional_t and exit scope handling: Run each unit series of test under the four possible combinations here, using the corresponding set of CMake definitions for each combination
