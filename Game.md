The entry point to a game made in Halley is a class derived from `Halley::Game`. This represents the unique instance of your game, and controls the running of the engine.

# Setup

In your **.cpp** file corresponding to your implementation of the game class, you'll need to implement the following magical macro, which initialises Halley with an instance of your game class:

```c++
class MyGame final : public Halley::Game
{
    // ...
}

HalleyGame(MyGame);
```

In a nutshell, this function defines a **main()** function, and creates a **Halley::Core** and instantiates **MyGame** with it.

# Initialisation order

When the game engine runs, it will call the Game methods in the following order:

1. Game Constructor
1. Game::init()
1. Game::initPlugins()
1. Game::initResourceLocator()
1. Game::startGame()
1. Halley Main Loop
1. Game::endGame()
1. Game Destructor

Some const methods (such as Game::getName()) will be called inbetween those.

# Understanding the game methods
## init
```c++
virtual void init(const Environment&, const Vector<String>& args);
```

## initPlugins
```c++
virtual int initPlugins(IPluginRegistry& registry) = 0;
```

## initResourceLocator
```c++
virtual void initResourceLocator(Path path, ResourceLocator& locator);
```

## startGame
```c++
virtual std::unique_ptr<Stage> startGame(const HalleyAPI*) = 0;
```

## endGame
```
virtual void endGame();
```
