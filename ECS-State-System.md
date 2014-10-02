This system is used for storing entity/component state that is used by various systems throughout the engine.

To create a specialized form of ECSStateSystem, inherit from ECSStateSystem, instantiate the default_state member somewhere, and define the instance of the state map your are creating.

For example, the AnimationController inherits from ECSStateSystem because each instance stores a separate animation resource. However each entity's animation state is stored in the instanced state map.
```
/* // animation.cpp
 * namespace trillek {
 *
 * using graphics::AnimationState;
 * template<>
 * std::map<id_t, std::shared_ptr<AnimationState>> ECSStateSystem<AnimationState>::states = { }; // Mapping of entity ID to animation state.
 * template<>
 * std::shared_ptr<AnimationState> ECSStateSystem<AnimationState>::default_state = std::make_shared<AnimationState>();
 *
 * } // End of trillek
 */
```

To use the ECSStateSystem in other systems simple call either GetState(id_t entity_id) to get an entity's state, or SetState(id_t entity_id, std::shared_ptr<StateType> state). You can remove a state completely by calling RemoveState(id_t entity_id) or get a default state via GetDetaultState() (default state is needs to be instantiated somewhere to be useful.)