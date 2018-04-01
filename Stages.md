# Overview
Stages are the abstraction for different "screens" of a game. For example, you might have a TitleStage, a GameStage, a CreditsStage, etc. At any given time, only one stage is running on a game. The first stage is created by the [[Game]] class, and Stages can transition to new ones by calling **CoreAPI::setStage** (see [[API]]).

# Methods
## Constructor
You should avoid doing any major work on a Stage's constructor. This is because a Stage is typically instantiated by the previous stage, before it has a chance to deInit itself. Also note that some methods, such as **getGame()** and **get*API** won't work here.

## init()
```c++
virtual void init();
```

The init method is called as the stage gets set as the currently active stage. At this point, the previous stage has already been deInit-ed. Use this to perform any kind of initialisation.

## deInit()
```c++
virtual void deInit();
```

Complement to init(). Runs before the destructor.

## onVariableUpdate
```c++
virtual void onVariableUpdate(Time time);
```

Gets called every time the variable update timeline ticks (see [[Main Loop]]). The argument **time** represents the time, in seconds, since the last tick, and should be used to advance any clocks.

If using the [[Entity Component System|ECS Overview]], you might want to update it here. This is also a good place to update the UI.

## onFixedUpdate
```c++
virtual void onFixedUpdate(Time time);
```

Like the method above, but runs on the fixed timeline (again, see [[Main Loop]]).

## onRender
```c++
virtual void onRender(RenderContext& rc) const
```

This method is responsible for drawing the screen when this stage is active.