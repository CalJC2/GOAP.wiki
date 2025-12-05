**# GOAP and BT AI**

**## Goap**
This Goal-Oriented Action Planner Essentially uses A* pathfinding to determine the most effective actions to use to achieve a goal. The following is the important information needed to know about what each part consists of. The WorldState being used consist of an Enum containing the information that gets altered at runtime, for example(HasEnergy will relate to if the AI has energy or not).
### BP_BaseActions
Contains the variables that will be used among all children. also contains functions for checking the preconditions and executing the action.
### BP_GoaNodes
This is a create hypothetical future used by the Planner. It will be created when the planner decides which actions to use. These should not be editable, only set dynamically by the planner. Descriptions for each variable will be added in the unreal project. The variables are WorldState, ParentNode, GivenCost, HeuristicCost, and FullCost.
### BPC_Planner
This is the main part of the system. The A* pathfinding algorithm can be found here. Descriptions of what each part does will be added to the unreal project. The functions are MakePlane, CheckcurrentWorldState, ApplyEffects, CalculateHeuristic, and ReconstructPlan. The Variables are: AvailableActions, ActionClasses, and AIController.

