# AntLogicSystem
Handles the logic behaviour of ants, executing different behaviour based on the ant's current state.

For now, it only handles a simple wandering behaviour that sets a new target for to ant to move to at a set interval. 

In the future, it will handle all of the differents ants types' behavours. It may then be wise to split these different behaviours into different classes, with the AntLogicSystem simply calling on these classed based on the ant's state and type.

# CollisionSystem
Responsible of keeping track of all physical bodies (hitboxes) of the world. It exposes multiple static methods which can be called from other systems that allow them to check for collisions. 

Right now, it only supports static bodies due to the simple implementation of the world subdivision.

## World subdivision

To avoid having to check for every body in the world when checking for collision, it is subdivided into multiple square partitions of equal size. This allows to only do collisions checks with bodies around the point we are querying, greatly improving performance.

Each partition stores a reference to all bodies that overlap this partition. If a body overlaps multiple partitions, it is referenced in all of these partitions.

This assignment of a body to partitions is done once for each body. This means that if an entity with a CollisionBody updates its WorldPosition, this change will not be reflected in the CollisionSystem. This means that the CollisionSystem class would need to be updated to handle non-static CollisionBody.

# LoggerSystem

Allows to log messages through different channels. 

This system also automatically logs Ant's state changes.

# SightSystem

Simple system that queries the CollisionSystem to update an Insect sighted CollisionBodies. For now, it includes everything within a certain radius around the insect as "sighted", without taking into consideration the insect's orientation. 

It stores these sighted CollisionBodies into the **CollisionBodiesInSight** property of the Insect. It also stores CollisionBodies that were just sighted (i.e., that were not in sight the last sight check) into the **NewCollisionBodiesInSight** property.

# SimulationRenderSystem

Takes care of rendering the simulation world, that is either the garden or the anthill's interior.

This system wholly depends on the *Renderable* component, which handles the rendering of specific types of renderable items.

A simple occlusion culling system is also implemented, which allows the SimulationRenderSystem to only render renderables which overlap the visible part of the world, greatly improving performance.

The SimulationRenderSystem possessed an instance of the DrawBatch class, which itself includes multiple specific draw batches. One draw batch allows for rendering shapes, and another specializes in rendering sprites. The DrawBatch class also takes care of rendering elements on multiple layers. To allow IRenderable's to render themselve, the DrawBatch class exposes method which return a specific draw batch instance, which can then be used to call rendering methods.

# UserInputsSystem

Listens to user inputs and performs actions based on these inputs. For now, this system is only used for camera controls.

# WalkingSystem

Updates an insect movement based on its desired target position. 

It takes care of colliding with collision bodies, and reacts to these collisions accordingly. For now, that reaction is to turn around 180 degrees when colliding with an object.