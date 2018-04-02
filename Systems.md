# Overview
Systems represent the code that modifies the [[Entities]] in the ECS [[World]]. Upon stepping the world, all systems on the timeline being stepped are executed, in order. For each of those systems, its relevant method (**update** or **render**) is called, in accordance to how the system was configured.

Systems are half code generated, half user written.

# Families
Each system can have one or more families. A family works somewhat like a query - _every_ [[entity|Entities]] in the [[World]] that matches the [[component|Components]] requirements for the family will be included in the family. Systems can then iterate through any of its families, accessing the components requested.

For example, a **VelocitySystem** might have a single family, called **main**, which depends on two components: **Position** (with write access) and **Velocity** (with read access). Every entity that has a **Position** component and a **Velocity** component will be a member of this family. When iterating through this family, the **VelocitySystem** will be able to read the **Velocity** component and modify the **Position** component.

Families are dynamic, and entities can be added or removed to them as they are created, destroyed, or modified.

Some operations (receiving messages and operating on the default "individual" strategy) require a **main** family. That's simply a family which is called "main".

# Declaring Systems
## Basic declaration
Systems are declared in YAML files (see [[ECS Overview]]). A simple example, declaring the **Velocity** system we discussed above:

```yaml
system:
  name: Velocity
  families:
    - main:
      - Position: write
      - Velocity: read
```

## Families
Each family (above, only a **main** family is declared) lists all components it requires, with its name as the key, and its required access as the value. Valid access values are:

* `read`: The component reference is `const T&`
* `write`: The component reference is `T&`
* `optional read`: The component reference is `Halley::MaybeRef<const T>`
* `optional write`: The component reference is `Halley::MaybeRef<T>`

The optional access specifier means that an entity WILL be included in the family even if it doesn't match that requirement. However, MaybeRef<T> might not be set, and the system will be forced to check if the entity contains that specific component.

## Additional declarations
Here's some more examples, from Wargroove:

```yaml
system:
  name: TurnControl
  families:
    - units:
      - Unit: write
      - ArmyId: read
      - GridPosition: read
    - game:
      - GameState: write
      - GameTurn: write
    - players:
      - Player: write
      - ArmyId: read
  strategy: global
  services:
    - PathfindingService
    - GameService
    - SelectionService
    - InputService
    - ConfigService
    - LuaService
    - FogOfWarService
  access:
    - api
  messages:
    - PlayCutscene: send
    - GrooveCharge: send
```

```yaml
system:
  name: SpriteRender
  families:
    - sprite:
      - Position: read
      - Sprite: write
    - text:
      - Position: read
      - TextLabel: write
  method: render
  strategy: global
  services:
    - PainterService
```

The additional fields are:

### Strategy
This field defines how the system runs. There are three valid options:

* `individual` (default): update or render gets called individually for each entity in the **main** family.
* `global`: update or render only gets called once (with one fewer parameter), and the system should manually iterate through the family
* `parallel`: same as individual, but the workload is spread across multiple threads

### Services
A list of all [[services|Services]] this system will have access to. The system will fail to initialise if the service requested is not added to the [[World]].

### Method
Whether this is an `update` (default) or `render` system. The appropriate method needs to be implemented in the system implementation, and the system needs to be added to the right timeline.

### Access
Access is used to request access to additional features. Valid options are:

* `world`: The system will have access to the [[World]] instance, so it can create, destroy and query entities.
* `resources`: The system will have access to the [[Resources]] instance.
* `api`: The system will have access to **Halley::HalleyAPI** (see [[API Overview]]).

# Implementing Systems

# Accessing services

# Additional access