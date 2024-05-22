# Notes - Drafts
## Definitions
```
# Terminology
## Process

**Definition**: A "process" is an abstract sequence of operations or transformations applied to change the state within a system.

**Axioms**:

1. **Existence of Steps**:
   - A process MUST consist of a finite or countably infinite sequence of steps, denoted as \((S_1, S_2, \ldots, S_n)\).

2. **Transformation**:
   - Each step \(S_i\) in the sequence MUST transform an input state \(I_i\) to an output state \(O_i\), formally expressed as \(S_i: I_i \rightarrow O_i\). Transformations MAY be deterministic or stochastic.

3. **Sequential Order**:
   - The steps MUST be ordered such that the output of step \(S_i\) serves as the input to step \(S_{i+1}\), i.e., \(O_i = I_{i+1}\) for \(1 \leq i < n\).

4. **Interdependency**:
   - Each step \(S_i\) is interdependent, meaning the transformation at \(S_i\) influences subsequent steps. Dependencies CAN be structural, data-related, or control-related.

5. **Decomposability**:
   - A process MAY be decomposed into sub-processes \((P_1, P_2, \ldots, P_m)\), where each sub-process is itself a valid process satisfying the above axioms.

**Conditions**:
- A sequence of operations \((S_1, S_2, \ldots, S_n)\) qualifies as a process IF AND ONLY IF it satisfies all the above axioms.

**Optional Properties** (Sufficient but not Necessary):

1. **Goal Orientation**:
   - A process MAY be designed to achieve a specific outcome or state, denoted as \(G\), which is the output state \(O_n\) of the final step \(S_n\).

2. **Parallelism**:
   - A process MAY include parallel steps that are executed concurrently, where the outputs of these steps converge as inputs to a subsequent step.

3. **Branching**:
   - A process MAY include conditional branches, where the next step in the sequence is determined based on the outcome of the current step.

4. **Iterativeness**:
   - A process MAY involve iterations, where certain steps are repeated until a condition is met.

5. **Reversibility**:
   - A process MAY be reversible, allowing the steps to be applied in reverse to return from the final state to the initial state.

6. **Error Handling**:
   - A process MAY include mechanisms for error detection and recovery to handle exceptional conditions.

---

**Usage of Terms**:
- **MUST**: This word, or the terms "REQUIRED" or "SHALL", mean that the definition is an absolute requirement of the specification.
- **SHOULD**: This word, or the adjective "RECOMMENDED", mean that there may exist valid reasons in particular circumstances to ignore a particular item, but the full implications must be understood and carefully weighed before choosing a different course.
- **MAY**: This word, or the adjective "OPTIONAL", mean that an item is truly optional. One vendor may choose to include the item because a particular 
```

## Appendix to documentation/theory/Abstract_Compositional_Topology.md
```
## Appendix: Abstract Compositional Pipelines
### Concept of Pipelines

In the abstract sense, a pipeline can be seen as a sequence of transformations, where each step in the pipeline represents a morphism that maps an initial state to a desired state. Pipelines allow the orchestration of complex workflows by decomposing them into simpler, composable operations.
Pipeline Definition

A pipeline is a higher-order construct that integrates various components such as playbooks, roles, and nested pipelines. Each component within a pipeline is treated as a morphism, enabling the transformation of system states through a defined sequence of operations.
Operations on Streams

To address the temporal dimensionality inherent in workflows, pipelines can be viewed as operations on streams. This perspective allows for the reduction of temporal complexity by abstracting the sequence of events into a higher-dimensional compositional structure. By defining pipelines as compositions of morphisms, we can achieve a more manageable and abstract representation of complex processes.

### Temporal Dimensionality Reduction

Temporal dimensionality in workflows is reduced by:
    - Abstracting Sequences: Transform sequences of operations into abstract compositions.
    - Parallelization: Decompose workflows into parallel streams, each representing an independent sequence of operations.
    - Nested Pipelines: Enable recursive definitions, allowing pipelines to call other pipelines, thereby creating a hierarchy of transformations.

### Compositional Construction of the Plane

Using the principles of category theory, the plane is constructed through the composition of pipelines:

    - Objects: Represent initial and final states.
    - Morphisms: Represent the transformations (steps within pipelines) that map objects.
    - Compositions: Combine morphisms to form complex transformations.

This approach allows for a scalable and flexible orchestration system, where pipelines are not just sequences of tasks but abstract compositions that enable sophisticated workflow management.

### Example

Consider a deployment pipeline:
    - Prepare Environment: Initializes the deployment environment.
    - Deploy Application: Deploys the application.
    - Run Tests: Executes tests on the deployed application.
    - Cleanup: Cleans up the environment.

In this pipeline:
    - Each step is a morphism.
    - The pipeline itself is a composition of these morphisms.
    - Nested pipelines can be included, allowing for recursion and parallel execution.

### Conclusion
By abstracting pipelines as higher-order constructs within the compositional topology framework, we enable efficient and flexible orchestration of complex workflows. This approach leverages category theory to manage the temporal and structural complexity inherent in modern IT systems.
```