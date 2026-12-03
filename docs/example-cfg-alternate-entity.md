## Examples - Alternate Entities

You can add information from additional related entities to columns across the same row with the `alt_entity` property. You can either hardcode an entityId, or provide a javascript statement that evaluates to either an entity state record or entity id. There are a number of variables available to use in the statement.

  * `entity_id` : `string` - The id of the main entity for this row. Useful if the related entity id can be derived from the main entity id.
  * `object_id` : `string` - Same as `entity_id`, but without the domain prefix. 
  * `siblingWithName`: `(pattern: string) => EntityState | undefined` - A function that will search all entities that belong to the same device as the main entity, and return the first entity with a matching name. The pattern supports `*` as a wildcard, and the match is case insensitive. For example, `siblingWithName('*temperature*')` will return the first sibling entity with 'temperature' in its name.
  * `siblingWithId`: `(pattern: string) => EntityState | undefined` - A function that will search all entities that belong to the same device as the main entity, and return the first entity with a matching id. The pattern is a regex string, and the match is case insensitive. For example, `siblingWithId('sensor.*temperature*')` will return the first sibling entity with 'sensor.temperature' in its id.

When specified, the `alt_entity` replaces the entity for determining the content of that column. You still use the `data`, `modify` and `xxx_action` properties as you would for the main entity, but they will be applied to the alternate entity instead. 

#### Working Example

 The following example exposes all the available sensors and controls for a Tekmar thermostat, which are all separate entities in Home Assistant. The `alt_entity` property is used to display the current floor temperature, and the day/night/away/floor setpoints for the thermostat. Note that both the `siblingWithName` function and simple string interpolation using `object_id` are both used to identify alternate entities / entity id's. Clicking on a column will open the more-info dialog for the alternate entity. This makes it a convenient interface to quickly view and adjust all `night` setpoints, for example. 

```yaml
type: custom:flex-table-card
entities:
  include: climate.tekmarnet_thermostat*
columns:
  - name: Name
    data: name
    modify: x.split("Thermostat")[0].trim()
    tap_action:
      action: more-info
  - name: NextState
    hidden: true
    data: state
    modify: 'x === ''off'' ? ''heat'' : ''off'''
  - name: Mode
    data: state
    tap_action:
      action: perform-action
      perform_action: climate.set_hvac_mode
      data:
        hvac_mode: col[1]
  - name: State
    data: hvac_action
    tap_action:
      action: more-info
  - name: Air
    data: current_temperature
    tap_action:
      action: more-info
  - name: Floor
    data: state
    # Simple string template interpretation
    alt_entity: '`sensor.${object_id}_current_floor_temperature`' 
    tap_action:
      action: more-info
  - name: Target
    data: temperature,target_temp_low,target_temp_high
    multi_delimiter: ','
    modify: x.split(',').filter(v => v !== 'null').map(t => `${t}˚`).join(' / ')
    tap_action:
      action: more-info
  - name: Day
    data: state
    tap_action:
      action: more-info
    # with helper function
    alt_entity: siblingWithName('Heat Setpoint Day')
  - name: Night
    data: state
    tap_action:
      action: more-info
    alt_entity: siblingWithName('Heat Setpoint Night')
  - name: Away
    data: state
    # tap_action will reference the alternate entity
    tap_action:
      action: more-info
    alt_entity: siblingWithName('Heat Setpoint Away')
  - name: Floor Day
    data: state
    tap_action:
      action: more-info
    alt_entity: siblingWithName('Floor Setpoint Day')
  - name: Floor Night
    data: state
    tap_action:
      action: more-info
    alt_entity: siblingWithName('Floor Setpoint Night')
  - name: Setback
    data: state
    tap_action:
      action: more-info
    alt_entity: siblingWithName('Setback State')

```


<img src="../images/TekmarExample.png" alt="Tekmar Thermostat Example">

[Return to main README.md](../README.md)