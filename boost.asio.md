# boost.asio

Boost Library: [Boost.Asio][asio-lib]<br/>
Boost Documentation: [Boost.Asio][asio-docs]

## Topics

This Wiki page will endeavor to provide an overview of existing documentation, with regards to concepts believed to be central to the architecture of [Boost.Asio][asio-lib].

Remarks
- A concept of _polymorphism_ in the C++ language will find a distinct representation throughout the boost.asio framework.
- The [boost Beast library](https://live.boost.org/doc/libs/1_88_0/libs/beast/doc/html/index.html) may provide a further introduction to these concepts

<hr>

### Executor

>  Every asynchronous agent has an associated executor. An agent's executor determines how the agent's completion handlers are queued and ultimately run.
>
> **Source:** [Executors](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/overview/model/executors.html)

Reference Types
- [`basic_system_executor`](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/basic_system_executor.html)
    - Synopsis: _An executor that uses arbitrary threads._
- [`system_executor`](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/system_executor.html)
    - Synopsis: _An executor that uses arbitrary threads._
    - typedefed onto `basic_system_executor`
- ...

<hr>

### Execution Context

> An execution context represents a place where function objects will be executed. An `io_context` is an example of an execution context. 
>
> **Source:** [`execution_context`](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/execution_context.html)

also provides access to boost.asio service objects

> Class `execution_context` implements an extensible, type-safe, polymorphic set of services, indexed by service type.
>
> **Source:** [`execution_context`](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/execution_context.html)

Reference Types
- [`execution_context`](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/execution_context.html)
    - Synopsis: _A context for function object execution._
- [`io_context`](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/io_context.html)
    - Synopsis: _Provides core I/O functionality._
- [`system_context`](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/system_context.html)
    - Synopsis: _The executor context for the system executor._
- [`thread_pool`](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/thread_pool.html) and [`static_thread_pool`](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/static_thread_pool.html)
    - `thread_pool` extends `execution_context`.
    - [`thread_pool` constructors](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/thread_pool/thread_pool.html) allow for specifying the number of threads for the thread pool, or determining this number from a default.
    - As an _execution context_, the thread pool object can be used with any of the top-level functions: [dispatch](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/dispatch.html), [post](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/post.html), [defer](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/defer.html).
- ...

<hr>

### Service

> Services exist to manage the resources that are shared across an execution context.
>
> **Source:** [`execution_context`](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/execution_context.html)

<hr>

### Coroutine

Documentation for coroutines in C++20: [Coroutines (C++20)](https://en.cppreference.com/w/cpp/language/coroutines)
- Keywords: `co_await`, `co_yield`, `co_return`


> These facilities allow programs to implement asynchronous logic in a synchronous manner, in conjunction with the co_await keyword
>
> **Source:** [C++20 Coroutines Support][asio-coro]

The boost.asio documentation for [_Composition and Completion Tokens_][asio-completions] provides a description for C++20 coroutines in boost.asio
 
- [Stackless Coroutines](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/overview/composition/coroutine.html)
- [Stackful Coroutines](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/overview/composition/spawn.html)
- Related to specific kinds of _completion token_:
    - `use_awaitable` : [C++20 Coroutines Support][asio-coro]
    - `experimental::use_coro`: [Resumable C++ 20 Coroutines][asio-coro-re]

The page, [Resumable C++ 20 Coroutines][asio-coro-re], also provides an overview of the `yield` semantics for C++20 coroutines in boost.asio.

<hr>

### Completion Signature

<hr>

### Completion Token

This concept is generally explored [within the boost.asio documentation][asio-completions], such as with regards specific _kinds of_ completion token.

Completion Token | Docs Pages
-----------------|-----------
`boost::asio::use_future` | [Futures][asio-futures]
`boost::asio::use_awaitable` | [C++20 Coroutines Support][asio-coro]
`boost::asio::experimental::use_coro` | [Resumable C++ 20 Coroutines][asio-coro-re]
`boost::asio::experimental::use_promise` | [Promises][asio-promise]

The [boost.asio reference documentation][asio-ref] provides further details.

<hr>

### Completion Handler


[asio-lib]: https://www.boost.org/library/latest/asio/
[asio-docs]: https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio.html
[asio-ref]: https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference.html
[asio-completions]: https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/overview/composition.html
[asio-futures]: https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/overview/composition/futures.html
[asio-coro]: https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/overview/composition/cpp20_coroutines.html
[asio-coro-re]: https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/overview/composition/coro.html
[asio-promise]: https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/overview/composition/promises.html

<hr>

## Overview

> An asynchronous operation begins with a call to an [initiating function](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/asynchronous_operations.html), which starts the operation and returns to the caller immediately. This outstanding asynchronous operation proceeds concurrently without blocking the caller. When the externally observable side effects are fully established, a movable function object known as a [completion handler](https://live.boost.org/doc/libs/1_88_0/doc/html/boost_asio/reference/CompletionHandler.html) provided in the initiating function call is queued for execution with the results, which may include the error code and other specific information. An asynchronous operation is said to be completed after the completion handler is queued.
>
> **Source:** [Networking Refresher](https://live.boost.org/doc/libs/1_88_0/libs/beast/doc/html/beast/using_io/asio_refresher.html), from [Beast documentation](https://live.boost.org/doc/libs/1_88_0/libs/beast/doc/html/index.html)