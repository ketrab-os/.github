# It's time to start over.

By understanding the mistakes of the past, we can build something better.

## Motivation

Modern software engineering puts a lot of emphasis on compatibility and lowering the barrier to entry. As a result, we often end up with large applications that rely on several layers of abstraction to perform relatively simple tasks.

These systems require a considerable amount of maintenance and depend heavily on software maintained by third parties. In many cases, it is no longer realistic for an individual developer to fully understand the software stack they work with.

Despite significant improvements in hardware, software continues to become more resource-intensive. Entire desktop applications are built using web technologies, and relatively simple applications can have hundreds of dependencies.

We think it is worth questioning how we got here and whether some of the decisions made over the past 40–50 years of personal computing still make sense today.

## Scope

The goal of this project is to rebuild personal computing from the ground up. This includes the kernel, operating system, native applications, and eventually the web itself.

We want to explore alternative approaches to system design without being restricted by existing Unix conventions or backwards compatibility requirements.

Our primary concerns are computational efficiency, maintainability, and keeping the overall complexity of the system at a reasonable level. Where possible, we want to avoid unnecessary abstractions and external dependencies.

## Development
<img width="1000" height="330" alt="development-chisel-overdrive" src="https://github.com/user-attachments/assets/fbedc4ed-9d1b-4337-a3b2-562cec5fbb08" />

Development will be split into three phases: V1, V2, and V3.

Each version will be a complete rewrite rather than a continuation of the previous codebase.

V1: Develop the initial implementation and experiment with different architectural decisions.

V2: Start over, reimplementing the concepts that worked in V1 and replacing or abandoning those that didn't.

V3: Repeat the process using the experience gained from developing both V1 and V2.

The reason for doing this is that many architectural problems are difficult to identify before actually implementing a system. By committing to three separate implementations, we can make decisions during development without having to worry about maintaining them indefinitely.

There will be no requirement for backwards compatibility between versions, and we will not commit to any particular architecture simply because it was used in a previous version.

The exact scope and implementation of each version will be determined throughout development.
