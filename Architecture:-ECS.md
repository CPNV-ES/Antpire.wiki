# What is ECS?

## Short introduction
In an ECS architecture, logic and data are decoupled. This is achieved by separating the objects into three different elements: Entities, Components, and Systems.

By separating data from logic, ECS achieves a modular system, which allows for memory friendly storage of data in contiguous memory areas, and easily parallelized application logic.


The three elements of an ECS architecture live in a context manager ("world" in the following example), which lets the different parts of the pattern communicate with each other. The context manager is in charge of keeping a record of which components belong to which entities, and is used to pass the required properties to their respective systems.

Components are simple, small and logicless representations of an entity’s state for a specific domain.

Entities are only a group of components, identified by an unique integer identifier.

The logic is handled by systems, which are always on the lookout for active
components. They do not contain any data within themselves, and are only used for transforming the input data in desired manner.

[Link to reading material studying different aspects of Ecs](https://trepo.tuni.fi/bitstream/handle/123456789/27593/H%C3%A4rk%C3%B6nen.pdf)

## Pseudo code comparison

This section compares a classic OOP game architecture approach (using inheritance) to an ECS approach.

### Classic OOP approach

```js
class Ant extends Renderable, Update {
    AntState currentState
    Transform position
    Sprite sprite
    
    update(dt) { // from Update interface
        // move the ant ...
        // do some action based on the state ...
    }
    
    render() {  // from Renderable interface
        sprite.drawAt(position)
    }
}

class WorkerAnt extends Ant {
    update(dt) {
        // do some action specific to the worker ant
        super.update(dt)
    }
}

// Inside the entry class
onStartup() {
    ant = new WorkerAnt("ant.png", new Position(0,0)) 
    ants.add(ant)
}

update() {
    foreach(ant in ants) {
        ant.update()
    }
}

render() {
    foreach(ant in ants) {
        ant.render()
    }
}

```
### ECS approach

```js

class Ant {
    Enum Type{
        Worker,
        Warrior,
        //...
    }  
    Type type
    State currentState  
}


// Inside the AntBehaviour system
// ActiveEntities contains all entities with an Ant and Transform component
foreach (var entity in ActiveEntities) {
    // do some action ...
    // move the ant ...
}

// Inside the SpriteRenderer system
// ActiveEntities contains all entities with a Transform and Sprite component
foreach (var entity in ActiveEntities) {
    entity.Sprite.drawAt(entity.Position)
}


// Inside the entry class
onStartup() {
    ant = world.createEntity() // creates an entity in our world
    ant.attachComponent(new Ant(Type.Worker))
    ant.attachComponent(new Position(0, 0))
    ant.attachComponent(new Sprite("ant.png"))
}

update() {
    world.update() // launches the diffrent systems
}

render() {
    world.render() // renders whatever has been drawn by different systems
}

```
















