## Considerations about the sub-namespace

This namespace is specifically tailored for orchestrating unit operations in the context of CMC. It does not explicitly incorporate the concepts of phases found in ISA-88, as it is not designed to cover the full complexity of batch processing. It is not a program code, as XML is declarative.

| Level (Tag) | Key Tokens (Tags)                                 | Description                                              |
|------------|--------------------------------------------|----------------------------------------------------------|
| Workflow   | Sequence, Fork, Merge | A systematic arrangement of unit operations, potentially with parallelization and convergence points. |
| Sequence   | UnitOperation, Loop, Recipe, Exit, Terminate, Pause| A hierarchical progression of unit operations within phases, including detailed instructions for each operation and termination options. |

## Example workflow

![](https://www.plantuml.com/plantuml/png/TP2nJeOm58Nt-nGdJ30u04wG6Dx0mHZdWXTehBVONYJ6-EvIya-4VplfoVc-z7PHJT3rqn4TYSGh8zXfrWPlFdoCpcyeYSOzK-11ZKoEaRtmryeoCCeClmGqhs8Lpmi7ezOBolRYiMhfxo31JCOANGAh10oyiD4BHDtUEcopTOpytCFtaSEtwHqNi17v3yU27fx49pcnlEFkN-gaFXiVZrrKln1r-pmTwny0)

## Sequence tags

A sequence with loops and break conditions typically refers to a control flow structure found in the work with unit operations. This combination of elements allows for more complex and flexible execution. 

| XML Element    | Attributes               | Purpose                                                                                                                                                                          |
|----------------|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `<sequence>`   | None                     | The root element representing the entire sequence of Unit Operations.                                                                                                          |
| `<action>`     | None                     | Contains the specific action or instruction to be performed as part of the corresponding step.                                                                       |
| `<loop>`       | None                     | Represents a loop that will repeat a set of Unit Operations multiple times based on the specified conditions.                                                                    |
| `<iterations>` | None                     | Specifies the number of times the loop should iterate, indicating the total repetitions of the Unit Operations within the loop.                                              |
| `<breakCondition>` | None                  | Defines the condition under which the loop will be exited or broken. It allows checking for a particular condition to determine whether the loop should continue or terminate.  |
| `<condition>`  | None                     | Specifies the actual condition to be evaluated within the breakCondition.                                                                                                      |
| `<steps>`      | None                     | Contains references to the steps that will be repeated within the loop.                                                                                             |
| `<stepRef>`    | `ref` (e.g., ref="step2")| Specifies the reference (id) of a Unit Operation that will be part of the loop's repetitions.                                                                                   |
| `<break>`      | None                     | Represents a break instruction to exit out of a loop prematurely. It enables jumping to a specific Unit Operation within the sequence.                                          |
| `<targetStep>` | None                     | Specifies the Unit Operation's id to which the execution should jump when the break instruction is encountered.                                                                 |

The table summarizes the tags and attributes used in the example XML sequence and briefly describes their purposes. Remember that XML is just a markup language for data representation, and its interpretation and execution depend on external programs or scripts that can process the XML data.

~~~
<sequence>
  <step id="step1">
    <!-- Step 1: Perform some action -->
    <action>Perform action 1</action>
  </step>
  
  <step id="step2">
    <!-- Step 2: Perform another action -->
    <action>Perform action 2</action>
  </step>
  
  <loop>
    <!-- Loop through steps 2 and 3 five times -->
    <iterations>5</iterations>
    <breakCondition>
      <!-- Break the loop if a certain condition is met -->
      <condition>some_condition</condition>
    </breakCondition>
    <steps>
      <!-- Define the steps to be repeated within the loop -->
      <stepRef ref="step2" />
      <stepRef ref="step3" />
    </steps>
  </loop>
  
  <step id="step3">
    <!-- Step 3: Perform a third action -->
    <action>Perform action 3</action>
  </step>
  
  <step id="step4">
    <!-- Step 4: Perform an action after the loop -->
    <action>Perform action after loop</action>
  </step>
  
  <break>
    <!-- Break out of the loop and jump to Step 4 -->
    <targetStep>step4</targetStep>
  </break>
</sequence>
~~~
