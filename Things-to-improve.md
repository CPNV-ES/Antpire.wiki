In this section we will talk about features that may be interesting to implement / continue in order to improve the project.

# Logger

Actually a [Logger System](https://github.com/CPNV-ES/Antpire/blob/develop/Antpire/Systems/LoggerSystem.cs) was set up in order to note different information such as the state's changes of the ants.

The logger system has several [channels](https://github.com/CPNV-ES/Antpire/blob/develop/Antpire/Components/LogMessage.cs) :
- Info (General Information)
- Fight
- Job 
- Resources 
- LifeCycle 
- EggsManagement 
- Sight

It becomes interesting - even necessary - to add a graphical interface that will display these different information processed by channel.


# World Generation

Currently when a world is generated, it happens that elements appear in the same place. This can produce bugs and decrease the playability of the simulation.

Making an element only appears if it's not collided by another element is very important.

# Ant walking

Actually when an ant walks, it doesn't have an animation of walking. 
Fortunately, an walking sprite exists into the project here : Content/ant/walking !

![AntV2b_walking](https://user-images.githubusercontent.com/70205357/162039237-fe4b3f69-7fac-4128-8608-47d30fcc4ccd.gif)
