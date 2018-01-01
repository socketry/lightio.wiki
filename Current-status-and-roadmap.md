The target of LightIO is to provide concurrency framework and ruby stdlib compatible library.

Before that, there are three milestones:

1. [x] Ship the core *concurrency framework*
2. [x] Ship stdlib compatible networking library
3. [ ] (**WIP**)Implement ruby stdlib monkey patch, that can turn any existed ruby projects under LightIO event loop
4. [x] Patch Webrick(see [example](https://github.com/jjyr/lightio_benchmark/blob/master/server.rb))
5. [ ] Patch Sinatra app
6. [ ] Patch Puma
7. [ ] Patch Rails app

See [examples](https://github.com/jjyr/lightio/blob/master/examples).
