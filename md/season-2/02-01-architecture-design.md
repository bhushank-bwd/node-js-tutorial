# Architecture

## A delivery sequence

The waterfall model moves one stage at a time. Each stage produces something the next stage consumes. It is easy to explain, and expensive when a requirement changes late, because the change walks back through design, code, and test.

1. **Requirements.** What the product must do. Often led by a product manager.
2. **Design.** The system shape: components, data, and interfaces.
3. **Development.** Engineers build it.
4. **Testing.** Check that the build matches the requirements.
5. **Deployment.** Put it where users can reach it.
6. **Maintenance.** Bugs, load, and new requirements. The work cycles through the stages again.

Real teams overlap these. The list is the vocabulary, not a claim that no one tests until the end.

## Monolith and microservices

A **monolith** ships as one deployable application. Modules call each other in process.

A **microservice** system splits the backend into services that are deployed, scaled, and owned separately, and that talk over the network.

A React app plus one Express API is not a microservice system. It is a client and a server. DevTinder in this course is that shape: one backend process. Splitting it into users, requests, and feed services would be the step that makes it microservices.

| | Monolith | Microservices |
| :-- | :-- | :-- |
| Early speed | Usually faster. One repo, no network between modules | Slower at the start. More setup, contracts, and deploys |
| Repository | Often one | Often one per service, or a monorepo of many services |
| Scaling | You scale the whole process | You scale the hot service |
| Deployment | One artifact. A small change redeploys everything | Each service deploys alone. Versions can drift and break callers |
| Stack | One stack unless you work hard to mix them | Each service can choose |
| Infrastructure cost | Lower while the system is small | Higher: more processes, network, and observability |
| Complexity | Grows inside the codebase | Distributed failures, tracing, and data ownership |
| Faults | One crash takes the process down | A failed service can be isolated, if callers handle it |
| Testing | End-to-end is easier to stand up | End-to-end crosses a network |
| Debugging | One log stream and one debugger | You follow a request across services |
| Changing the design | A large tangle is hard to rewrite | One service can be replaced if the boundary was right |

Neither column wins every row. A small product usually wants a monolith with a clean internal structure. Microservices pay off when teams and scale make independent deploy and independent scaling worth the operational cost.
