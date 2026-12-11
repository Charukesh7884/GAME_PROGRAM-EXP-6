# GAME_PROGRAM-EXP-6

## AI Random Roam with Chase - Unreal Engine
## NAME: CHARUKESH S
## REG NO: 212224230044
## Aim:
   To create an AI character in Unreal Engine that roams randomly within a NavMesh area and chases the player when they come within a certain range, using   Behavior Trees, Blackboard, and AI Perception.

## Procedure:

  #### 1. Setup Navigation:
   • Add a NavMeshBoundsVolume to your level and scale it to cover the roamable area.
   • Press P to confirm the green nav area is visible (indicating navigable space).
  #### 2. Create AI Character:
   • Create a Blueprint character (e.g., BP_AIEnemy) with a skeletal mesh and AIController class.
   • Create an AI Controller Blueprint (e.g., BP_AIController) and assign it to the character.
  #### 3. Enable AI Perception:
   • In BP_AIController, add an AIPerception component.
   • Configure a Sight sense (set detection range, lose sight range, peripheral vision angle).
   • Bind OnPerceptionUpdated to update a blackboard value (e.g., CanSeePlayer and PlayerActor).
  #### Set Up Blackboard:
   ##### Create a Blackboard with the following keys:
  • TargetLocation (Vector)
  • PlayerActor (Object)
  • CanSeePlayer (Bool)
  #### Create Behavior Tree (BT_AI)
   ##### Structure it like this:
      Root
        └── Selector
              ├── Sequence (Chase Player)
              │   ├── Blackboard Check: CanSeePlayer == true
              │   └── Move To: PlayerActor
              └── Sequence (Random Roam)
              ├── Task: Find Random Location → TargetLocation
              └── Move To: TargetLocation
  #### Custom Task: Find Random Location
  • Create a new BTTask_BlueprintBase to get a random reachable point using:
  • UNavigationSystemV1::GetRandomReachablePointInRadius()
  • Set the result to the TargetLocation blackboard key.
  #### Test the AI

  • Add a player character to the level.
  • Place the AI enemy in the map and assign its controller and behavior tree.
  • Press Play: the AI should roam when the player is far and chase the player when within sight.
## Output:
**1. AI Character Blueprint**

![AI Character](https://github.com/user-attachments/assets/31f11a56-41ad-41a2-9377-5fdc96f0aa17)

**2. AI Character – Event Graph**

![AI Character Event Graph](https://github.com/user-attachments/assets/60a9aef7-e288-4b02-9561-a792a3e3038c)

**3. Behaviour Tree**

![Behaviour Tree](https://github.com/user-attachments/assets/ddd0f9ca-889d-4bb7-bb9d-7badd46ba700)

## Result
Successfully created an AI character in Unreal Engine and implemented AI behaviour using Blueprint Visual Scripting, AI Controllers, and Behaviour Trees to control autonomous character movement.
