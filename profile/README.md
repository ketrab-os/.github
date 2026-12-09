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


## Principles
### 1. Every program is an isolated environment.
<img width="720" height="220" alt="motion-01-isolation" src="https://github.com/user-attachments/assets/e9df5347-acb9-4a19-ab66-9ae1cb6e3114" />

Calculator does not need access to your storage.

### 2. Do one thing, implement it once.
<img width="720" height="220" alt="motion-02-implement-once" src="https://github.com/user-attachments/assets/4ea7ac60-3065-4365-bbac-f79c29181b73" />

"Let's have 10 ways we can search for a file, one fore every language implementation"

### 3. Share memory, not messages
<img width="720" height="220" alt="motion-03-shared-memory" src="https://github.com/user-attachments/assets/3790a08c-7a3c-4c03-954e-ea5b61f95d87" />

Why pack, copy, send and unpack information that already exists in memory?

### 4. Preserve the structure of information.
<img width="720" height="220" alt="motion-04-preserve-structure" src="https://github.com/user-attachments/assets/796425fe-7b9b-424f-bead-7e326b092b5e" />

A table and a graph of that table are not two different pieces of information.

### 5. Information has identity, not location.
<img width="720" height="220" alt="motion-05-object-identity" src="https://github.com/user-attachments/assets/30bd80ad-ec59-40fd-be77-0aa68fd8f611" />

"Congratulations, you renamed a folder. Now half your references are broken."

### 6. Keep privileged execution to a minimum.
<img width="640" height="210" alt="principle-06-least-privilege" src="https://github.com/user-attachments/assets/4640fd4d-4608-4cfe-9b9d-177a386cd57f" />

Can't play an audio file without the keys to the entire operating system, can we?

### 7. Abstract hardware without concealing its capabilities.
<img width="720" height="220" alt="motion-07-hardware-capabilities" src="https://github.com/user-attachments/assets/a52e6cca-3335-4e52-b725-8ac119ae80a5" />

"Let's buy more powerful hardware and then abstract away everything that makes it powerful."

### 8. Allocate resources according to importance.
<img width="720" height="240" alt="principle-08-task-list" src="https://github.com/user-attachments/assets/ecb719f6-3506-4907-beea-bac2f4650e66" />

Surely an application you haven't touched in three hours deserves the same attention as the one you're using.

### 9. One interface, one implementation path.
<img width="720" height="220" alt="motion-09-direct-implementation" src="https://github.com/user-attachments/assets/763d9d98-6816-4eea-acfe-09218eb90a93" />

An abstraction for an abstraction that abstracts another abstraction. Now that's engineering.

### 10. Never inherit without justification
<img width="720" height="250" alt="principle-10-simplified-stack" src="https://github.com/user-attachments/assets/116a9f77-bfa2-43b2-beac-dc7c40777dd8" />

"We've been doing it this way for 50 years. Why start thinking now?"
