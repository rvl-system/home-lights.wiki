We're creating a desktop+mobile web application that can control sets of RVL lighting controllers.

**Definitions:**

- room: A room is an entity that corresponds to a physical room in a living space
  - rooms have controllers and scenes associated with them
- scene: A scene is a preset lighting schema, which consists of controller+pattern pairs
  - Only controllers associated with the scene's room can be assigned to a scene
- controller: a physical RVL controller connected to an LED strip
- pattern: An animation pattern that can be displayed on an RVL controller
  - Patterns are defined in https://github.com/rvl-system/rvl-node/blob/master/src/animation.ts as IWaveParameters 
