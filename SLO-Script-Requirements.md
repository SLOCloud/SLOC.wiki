SLO Script is a central part of SLOC.
The main requirements for its design are:

1. Allow  service  consumers  to  configure  and  map  an  SLO to a workload.
1. Allow service consumers to choose any compatible elasticity strategy when configuring an SLO (loose coupling).
1. Allow  SLOs  to  instantiate,  configure,  and  trigger  the elasticity strategy chosen by the service consumer.
1. Support the definition of custom metrics.
1. Support the definition of elasticity strategies.
1. Ensure compatibility between SLOs and elasticity strategies at the time of writing (i.e., type safety).
1. The SLO Script core has to be orchestrator-independent.
1. Plug into specific orchestrators using adapter libraries.
1. Service providers should be able to focus on the business logic of their metrics, SLOs, and elasticity strategies.
1. Present a DB-independent API for querying metrics.
1. Support packaging metrics, SLOs, and elasticity strategies into plugins.