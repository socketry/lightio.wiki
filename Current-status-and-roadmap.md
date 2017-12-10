The final target of LightIO is to provide concurrency framework and ruby stdlib full-compatible networking library.

Before it(the version 1.0.0), there are three milestones:

1. v0.1.0, include the core *concurrency framework*, and an ungraceful way to manipulate ruby socket.
2. v0.x.0, include ruby stdlib full-compatible networking library, that we can do networking programing gracefully
3. Implement ruby stdlib monkey patch, user can apply monkey patch and just write normal ruby code to get the power of lightio


Now the first target is done, I'm working on wrap ruby stdlib.

Next version v0.2.0 will include socket-compatible library.