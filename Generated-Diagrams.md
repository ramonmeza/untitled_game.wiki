```mermaid
classDiagram
  class Application {
    initialize() None
    loop() None
    run() None
    teardown() None
  }
  class ApplicationConfig {
    window_height : int
    window_width : int
  }
  class ControllerAnalogInputs {
    name
  }
  class ControllerAxis {
    name
  }
  class ControllerDigitalInputs {
    name
  }
  class ControllerState {
    analog_inputs : list[float]
    axes : list[Vector2]
    digital_inputs : list[bool]
  }
  class Engine {
    num_ticks : int
    prev_tick_time : float
    tick_interval : float
    initialize() None
    render() None
    teardown() None
    tick_update() None
    update() None
    update_tick_context() None
  }
  class GameplaySystem {
    update(tick_context: TickContext) None
  }
  class InputHandler {
    get_input_state() InputState
    poll() None
  }
  class InputSource {
    set_input_state(state: InputState) None
  }
  class InputState {
    controller_state
    keyboard_state
    mouse_state
  }
  class KeyboardKey {
    name
  }
  class KeyboardState {
    keys : list[bool]
  }
  class MouseButton {
    name
  }
  class MouseState {
    buttons : list[bool]
    position
    scroll
  }
  class RaylibInputSource {
    set_input_state(state: InputState) None
  }
  class RaylibRenderer {
    begin_frame() None
    draw_sprite(texture_path: str, x: int, y: int) None
    draw_text(text: str, x: int, y: int, font_size: int, color: tuple[int, int, int, int]) None
    end_frame() None
    initialize()* None
    is_texture_loaded(texture_path: str) bool
    load_texture(texture_path: str) raylib.Texture
    teardown() None
  }
  class RaylibWindow {
    title : str
    close() None
    is_open() bool
    open(width: int, height: int) None
  }
  class Renderer {
    begin_frame() None
    draw_sprite(texture_path: str, x: int, y: int) None
    end_frame() None
    initialize() None
    teardown() None
  }
  class RenderingSystem {
    render(world: World, tick_context: TickContext, renderer: Renderer) None
  }
  class SpriteComponent {
    sprite_path : str
    zorder : int
  }
  class SpriteRenderingSystem {
    render(world: World, tick_context: TickContext, renderer: Renderer) None
  }
  class TickContext {
    delta_time : float
    input_state
  }
  class TransformComponent {
    position
    rotation : float
    scale
  }
  class Vector2 {
    x : float
    y : float
  }
  class Window {
    title : str
    close() None
    is_open() bool
    open(width: int, height: int) None
  }
  class World {
    STARTING_ENTITY_ID : int
    add_component_to_entity(entity_id: EntityId, component: Component) None
    create_entity() EntityId
    destroy_entity(entity_id: EntityId) None
    get_all_entities() list[EntityId]
    get_component_by_type(entity_id: EntityId, component_cls: type[T]) T | None
    query_by_component_types() list[EntityId]
  }
  class WorldRunner {
    rendering_systems : list[RenderingSystem]
    render(tick_context: TickContext, renderer: Renderer) None
    tick(tick_context: TickContext) None
  }
  TransformComponent --> Vector2 : position
  TransformComponent --> Vector2 : scale
  MouseState --> Vector2 : position
  MouseState --> Vector2 : scroll
  InputState --> ControllerState : controller_state
  InputState --> KeyboardState : keyboard_state
  InputState --> MouseState : mouse_state
  InputState --* TickContext : input_state
```

```mermaid
classDiagram
  class untitled_game {
  }
  class __main__ {
  }
  class core {
  }
  class application {
  }
  class components {
  }
  class sprite_component {
  }
  class transform_component {
  }
  class engine {
  }
  class factories {
  }
  class input {
  }
  class enums {
  }
  class handler {
  }
  class source {
  }
  class states {
  }
  class integrations {
  }
  class raylib {
  }
  class renderer {
  }
  class systems {
  }
  class gameplay_system {
  }
  class gameplay_systems {
  }
  class rendering_system {
  }
  class rendering_systems {
  }
  class sprite_rendering_system {
  }
  class tick_context {
  }
  class window {
  }
  class world {
  }
  class runner {
  }
  class world {
  }
  class game {
  }
  class prefabs {
  }
  __main__ --> application
  __main__ --> factories
  __main__ --> window
  application --> engine
  application --> window
  components --> sprite_component
  components --> transform_component
  engine --> factories
  engine --> input
  engine --> renderer
  engine --> runner
  engine --> world
  factories --> input
  factories --> raylib
  factories --> renderer
  factories --> window
  input --> enums
  input --> handler
  input --> source
  input --> states
  handler --> source
  handler --> states
  source --> states
  states --> enums
  systems --> gameplay_system
  systems --> rendering_system
  rendering_systems --> sprite_rendering_system
  tick_context --> input
  runner --> world
```

