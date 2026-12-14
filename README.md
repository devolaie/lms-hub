# LMS

A learning management system for teaching the basics of computer science with interactive simulators.
Instructors can run courses and create assignments that open directly in a simulator. Students then can solve them in a browser and each solution is checked automatically by a separate validation service.

> It was built as my engineering thesis (2026). This repository is the entry point to the project. It describes the system as a whole and links to the repositories that make it up.

## Why
Machine instructions, algorithms or data moving across a bus have nothing physical to look at, which makes them hard to learn from lectures and static diagrams alone.
Results of [meta-analysis of STEM courses](https://www.pnas.org/doi/pdf/10.1073/pnas.1319030111) show that failure rates fell from 33.8% under traditional lecturing to 21.8% with active learning.

Platforms such as Moodle, Canvas and Open edX can embed external tools, but none of them natively connect an interactive tool with server-side submission validation.
This system is built around that connection. A developer provides an interactive module and a validator, and the platform handles courses, submissions and results.

## What it provides for each user
- **Students:** join courses, solve assignments in the embedded simulators and see validation results immediately.
- **Instructors:** create courses, define assignments with test cases and open each student's solution in the same simulator to grade it.
- **Administrators:** manage users, register tools and validators and watch live usage statistics
- **Tool developers:** add a new simulator and its validator without changing the platform.

## Repositories
Status as of December 2026
| Repository | Contents | Status |
| --- | --- | --- |
| [lms-validators](https://github.com/devolaie/lms-validators) | gRPC validation services in Go (CPU, Turing Machine, template) | Cleanup done |
| [lms-server](https://github.com/devolaie/lms-server) | Spring Boot API server | Cleanup in progress |
| lms-frontend | Main web app in React | Import in progress |
| lms-modules | Simulator modules (CPU, Turing Machine, template) | Import in progress |

## How it works
### Structure
Every part runs as a separate service, so a tool or validator can be added, updated or restarted without taking the platform down.
```mermaid
flowchart LR
    subgraph Browser
        App["Main web app<br />(React)"]
        Tool["Simulator module<br />(UMD, loaded at runtime)"]
    end

    Hosts["Tool hosts<br />(serve module bundles)"]
    Server["API server<br />(Spring Boot)"]
    DB[("PostgreSQL")]
    Firebase["Firebase<br />Authentication"]
    CPU["CPU validator <br />(Go)"]
    TM["Turing Machine validator<br />(Go)"]

    App -- "loads bundle" --> Hosts
    App -. "embeds" .-> Tool
    App -- "REST" --> Server
    App -- "sign-in" --> Firebase
    Server -- "verifies tokens" --> Firebase
    Server --> DB
    Server -- "gRPC" --> CPU
    Server -- "gRPC" --> TM
```

### How a submission is validated
1. An instructor creates an assignment, links it to a simulator and writes test cases [starting state and the expected result].
2. When a student opens the assignment, the web app asks the server where that simulator is hosted, downloads its module and renders it inside the page.
3. The student builds a solution in the simulator and submits it.
4. The server sends the solution and the test cases over gRPC to a validator registered for that simulator, choosing the least busy instance if there are several.
5. The validator runs the solution against each test case and returns a report, which the server stores with the submission.
6. The student sees the result immediately and the instructor can open the same solution in the simulator to grade it.

### Adding a simulator
It requires two parts, both registered from the server's admin shell while it runs.
- an interactive module built as a UMD bundle nad hosted anywhere<br />
`grpc service add --service <name> --tool <bundle-url>`
- a validator implementing the shared `.proto` contract<br />
`grpc connection add -s <service_name> -a <address> -p <port> -k <token>`

Both repositories ( [lms-validators](https://github.com/devolaie/lms-validators) | lms-modules ) include a template to start from.

## Design choices
- **Web app, not desktop or mobile** - one version for everyone and new simulators reach users without any update on their side.
- **REST** between the browser and the server - simple, reliable and a natural fit for a web client.
- **gRPC with Protocol Buffers** - chosen to learn something new instead of another REST API. The `.proto` file provides a strict contract for anyone writing a new validator, in any language.
- **UMD modules** for simulators - loading independently built React components at runtime was the hardest problem in the project, and UMD proved the most mature and best documented option.
- **Firebase Authentication** with roles stored in token claims - used to avoid storing user passwords in the local database.

## Ideas for future development
- Register simulators and validators from the admin panel instead of the server shell
- Keep a history of submissions instead of only the latest one
- Enforce assignment deadlines

## Thesis
The full thesis (in Polish) is available [here](https://github.com/devolaie/lms-hub/releases/tag/thesis). It covers the problem analysis, a comparison and analysis of existing platforms, the system design and technical documentation of most components. Personal details are redacted in the public version.

## Built with
- [Spring Boot](https://spring.io/projects/spring-boot)
- [PostgreSQL](https://www.postgresql.org/)
- [React](https://react.dev/)
- [Go](https://go.dev/)
- [gRPC](https://grpc.io/)
- [Firebase Authentication](https://firebase.google.com/products/auth)
- [Vite](https://vite.dev/)
- [Webpack](https://webpack.js.org/)

---
© 2026 devolaie. All rights reserved. The code in the linked repositories is available under the MIT License.
