## Considerations about the sub-namespace

This namespace is specifically tailored for orchestrating unit operations in the context of CMC. It does not explicitly incorporate the concepts of phases found in ISA-88, as it is not designed to cover the full complexity of batch processing.

| Level (Tag) | Key Tokens (Tags)                                 | Description                                              |
|------------|--------------------------------------------|----------------------------------------------------------|
| Workflow   | Sequence, Fork, Merge | A systematic arrangement of unit operations, potentially with parallelization and convergence points. |
| Sequence   | UnitOperation, Loop, Recipe, Exit, Terminate, Pause| A hierarchical progression of unit operations within phases, including detailed instructions for each operation and termination options. |

![](https://www.plantuml.com/plantuml/png/TP2nJeOm58Nt-nGdJ30u04wG6Dx0mHZdWXTehBVONYJ6-EvIya-4VplfoVc-z7PHJT3rqn4TYSGh8zXfrWPlFdoCpcyeYSOzK-11ZKoEaRtmryeoCCeClmGqhs8Lpmi7ezOBolRYiMhfxo31JCOANGAh10oyiD4BHDtUEcopTOpytCFtaSEtwHqNi17v3yU27fx49pcnlEFkN-gaFXiVZrrKln1r-pmTwny0)

