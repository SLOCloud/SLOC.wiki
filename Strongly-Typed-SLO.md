When defining a `ServiceLevelObjective` using SLO Script’s `StronglyTypedSLO` mechanism, the service provider must first create an `SloConfiguration` data type that will be used by the service consumer to configure the `ServiceLevelObjective` and an `SloOutput` data type to describe its output.
While each `ServiceLevelObjective` will likely have its own `SloConfiguration` type, it is recommended to reuse an `SloOutput` data type for multiple `ServiceLevelObjectives` to allow for loose coupling between `ServiceLevelObjective`s and ElasticityStrategies.

To create the actual SLO, a service provider must instantiate the `ServiceLevelObjective` meta-model construct, which is represented by the `ServiceLevelObjective` TypeScript interface.
It takes three generic parameters to enable type safety: `C` is used for the type of `SloConfiguration` object that will carry the parameters from an `SloMapping`, `O` is used for the type of `SloOutput`, which will be fed to the elasticity strategy, and `T` is used to define the type of target workload the SLO supports.
An ElasticityStrategy uses the same mechanism to define the type of `SloOutput` that it expects as input.

![SLO Type Safety](https://github.com/SLOCloud/SLOC/raw/master/assets/slo-type-safety.svg)

The Figure above, illustrates how the type safety feature of SLO Script works.
There are two sets of types: those determined by the `ServiceLevelObjective` and those determined by the ElasticityStrategy.
The `ServiceLevelObjective` defines that it needs a certain type of `SloConfiguration` (indicated by the yellow color) as configuration input.
The `SloConfiguration` defines the type of SloTarget (orange), which may be used to scope the SLO to specific types of workloads.
The ElasticityStrategy defines its type of ElasticityStrategyConfiguration (purple), which, in turn, specifies the type of `SloOutput` (blue) that is required by the ElasticityStrategy.
Thus, the bridge between these two sets is the `SloOutput` type.
Once the service consumer has chosen a particular `ServiceLevelObjective` type, the possible SloTarget types are fixed because of the `SloConfiguration`.
Since the `ServiceLevelObjective` defines an `SloOutput` type, the set of compatible elasticity strategies is composed of exactly those ElasticityStrategies that have defined an ElasticityStrategyConfiguration with the same `SloOutput` type as input.

Type checking is especially useful in enterprise scenarios, where hundreds of SLOs need to be managed.
Using YAML or JSON files for this purpose provides no way of verifying that the used SLOs, workloads, and elasticity strategies are compatible, while SLO Script provides this feature.
Furthermore, using a type safe language yields significant time savings when a set of SLOs and their mappings need to be refactored.

The SLO Script runtime calls the SLO instance at configurable intervals to check if the SLO is currently fulfilled or if the elasticity strategy needs to take corrective actions.
It may simply check if the metrics currently match the requirements of the SLO or it can use predictions and machine learning to determine if the SLO is likely to be violated in the near future and thus take proactive actions through the elasticity strategy.
The result of this operation is an instance of the defined `SloOutput` type, returned asynchronously through an RxJS `Observable` or a `Promise`.