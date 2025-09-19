# Recommended Cards for Your Petkit Dashboard

These custom cards will take your Petkit dashboard to the next level.

## 📅 Schedule Card for Feeders

<a href=""><img src="https://raw.githubusercontent.com/Jezza34000/homeassistant_petkit/refs/heads/main/images/feed_plan2.png" width="400"></a>

**➡️ Get it here:** [schedule-card](https://github.com/cristianchelu/dispenser-schedule-card)  
*Thanks to @cristianchelu for this card.*

### Schedule Card Installation

1. Add this card to your HA with HACS: https://github.com/cristianchelu/dispenser-schedule-card
2. In the card configuration, paste this:

```yaml
type: custom:dispenser-schedule-card
entity: sensor.yumshare_raw_distribution_data
editable: never
device:
  type: custom
  max_entries: 15
  min_amount: 1
  max_amount: 20
  step_amount: 1
  status_map:
    - 0 -> pending
    - 1 -> dispensed_schedule
    - 2 -> dispensed_remote
    - 3 -> dispensed_local
    - 7 -> cancelled
    - 8 -> skipped
    - 9 -> error
  status_pattern: >-
    (?<id>[0-9]{1,2}),(?<hour>[0-9]{1,2}),(?<minute>[0-9]{1,2}),(?<amount>[0-9]{1,3}),(?<status>[0-9]{1}),?
alternate_unit:
  unit_of_measurement: g
  conversion_factor: 10
  approximate: true
display:
  pending:
    icon: mdi:clock-outline
    label: pending
  dispensed_schedule:
    color: var(--success-color)
    icon: mdi:clock-check-outline
    label: Dispensed (scheduled)
  dispensed_remote:
    color: var(--success-color)
    icon: mdi:cellphone-check
    label: Dispensed (remote app)
  dispensed_local:
    color: var(--success-color)
    icon: mdi:account-check
    label: Dispensed (locally)
  cancelled:
    color: var(--warning-color)
    icon: mdi:cancel
    label: Cancelled
  skipped:
    color: var(--label-badge-grey)
    icon: mdi:skip-next-circle-outline
    label: Skipped (surplus control)
  error:
    color: var(--error-color)
    icon: mdi:alert-circle
    label: Failed
```

### Schedule Card Compatibility

> **⚠️ Important Note**
>
> Not all feeders support this feature. If you don't have the `raw_distribution_data` sensor, your feeder is not supported.

### Compatible Feeders
- YumShare Solo
- YumShare Dual-hopper
- Fresh Element (certain models)

## 🎴 Petkit Device Cards

<a href=""><img src="https://github.com/homeassistant-extras/petkit-device-cards/raw/main/assets/cards.png" width="400"></a>

**➡️ Get them here:** [petkit-device-cards](https://github.com/homeassistant-extras/petkit-device-cards)  
*Thanks to @warmfire540 for these cards.*

### Available Card Types

#### Feeder Card
```yaml
type: custom:petkit-feeder-card
entity: sensor.fresh_element_status
show_food_level: true
show_last_feeding: true
show_today_feeding: true
```

#### Litter Card
```yaml
type: custom:petkit-litter-card
entity: sensor.puramax_status
show_last_usage: true
show_waste_level: true
show_litter_level: true
```

#### Fountain Card
```yaml
type: custom:petkit-fountain-card
entity: sensor.eversweet_status
show_water_level: true
show_filter_status: true
```

## 📊 Monitoring Cards

### Daily Consumption Card

```yaml
type: history-graph
entities:
  - sensor.fresh_element_food_consumed_today
  - sensor.fresh_element_times_eaten_today
hours_to_show: 24
refresh_interval: 300
```

### Pet Weight Card

```yaml
type: gauge
entity: sensor.puramax_pet_weight
min: 0
max: 10
severity:
  green: 0
  yellow: 7
  red: 9
```

### Litter Activity Card

```yaml
type: history-graph
entities:
  - sensor.puramax_times_used_today
  - sensor.puramax_avg_use_time
hours_to_show: 168
```

## 🖼️ Media Cards

### Recent Images Gallery

```yaml
type: picture-glance
camera_image: camera.fresh_element_last_image
entities:
  - sensor.fresh_element_last_feeding_time
  - sensor.fresh_element_food_level
title: "Last Image - Fresh Element"
```

### Recent Video

```yaml
type: picture-entity
entity: camera.fresh_element_last_video
name: "Last Video"
show_state: false
```

## 🎨 Advanced Custom Cards

### Complete Petkit Dashboard

```yaml
type: vertical-stack
cards:
  - type: custom:petkit-feeder-card
    entity: sensor.fresh_element_status
  - type: horizontal-stack
    cards:
      - type: gauge
        entity: sensor.fresh_element_food_level
        name: "Food Level"
      - type: gauge
        entity: sensor.fresh_element_battery_level
        name: "Battery"
  - type: custom:dispenser-schedule-card
    entity: sensor.fresh_element_raw_distribution_data
```

### Pet Health Card

```yaml
type: entities
entities:
  - entity: sensor.puramax_pet_weight
    name: "Weight"
  - entity: sensor.puramax_times_used_today
    name: "Usage Today"
  - entity: sensor.puramax_avg_use_time
    name: "Average Use Time"
  - entity: sensor.fresh_element_times_eaten_today
    name: "Meals Today"
  - entity: sensor.fresh_element_food_consumed_today
    name: "Food Consumed"
```

## 🔧 Custom Card Installation

### Via HACS (Recommended)

1. Open HACS
2. Go to `Frontend`
3. Search for the card name
4. Install the card
5. Restart Home Assistant
6. Add the card to your dashboard

### Manual Installation

1. Download files from GitHub
2. Copy to `/config/www/`
3. Add resources in `Configuration` → `Lovelace Dashboards` → `Resources`
4. Restart Home Assistant

## 🎯 Usage Tips

### Dashboard Organization

1. **Main page**: Overview with device cards
2. **Detailed page**: Graphs and history
3. **Media page**: Recent photos and videos
4. **Monitoring page**: Health and statistics

### Color Customization

Adapt colors to your Home Assistant themes:

```yaml
display:
  success:
    color: var(--success-color)
  warning:
    color: var(--warning-color)
  error:
    color: var(--error-color)
```

### Card Automations

Create automations based on card interactions:

```yaml
automation:
  - alias: "Manual Feed Notification"
    trigger:
      platform: state
      entity_id: sensor.fresh_element_last_feeding_source
      to: "manual"
    action:
      service: notify.mobile_app
      data:
        message: "Manual feed performed"
```

## 📱 Responsive Design

All these cards are optimized for:
- Desktop
- Tablet
- Mobile
- Home Assistant Companion App

## Next Steps

Once your cards are configured:
- [Configuration](Configuration) to adjust settings
- [Media Management](Media-Management) to optimize display
- [Troubleshooting](Troubleshooting) for display issues