# Overview
Systems represent the code that modifies the [[Entities]] in the ECS [[World]]. Upon stepping the world, all systems on the timeline being stepped are executed, in order. For each of those systems, its relevant method (**update** or **render**) is called, in accordance to how the system was configured.

Systems are half code generated, half user written.

# Families
Each system can have one or more families. A family works somewhat like a query - _every_ [[entity|Entities]] in the [[World]] that matches the [[component|Components]] requirements for the family will be included in the family. Systems can then iterate through any of its families, accessing the components requested.

For example, a **VelocitySystem** might have a single family, called **main**, which depends on two components: **Position** (with write access) and **Velocity** (with read access). Every entity that has a **Position** component and a **Velocity** component will be a member of this family. When iterating through this family, the **VelocitySystem** will be able to read the **Velocity** component and modify the **Position** component.

Families are dynamic, and entities can be added or removed to them as they are created, destroyed, or modified.

# Declaring Systems
```yaml
system:
  name: Velocity
  families:
    - main:
      - Position: write
      - Velocity: read
```

# Implementing Systems

# Accessing services

# Additional access