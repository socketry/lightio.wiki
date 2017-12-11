The target of LightIO is to provide concurrency framework and ruby stdlib compatible library.

Before that, there are three milestones:

1. [x] Ship the core *concurrency framework*
2. [ ] Ship stdlib compatible networking library
3. [ ] Implement ruby stdlib monkey patch, that can turn any existed ruby projects under LightIO event loop

Now before the phase 2, you can use an ungraceful way to manipulate ruby socket, see [echo server with raw socket example](https://github.com/jjyr/lightio/blob/master/examples/echo_server_with_raw_socket.rb).

I am working on wrap ruby sockets, v0.2.0 will include socket-compatible library.