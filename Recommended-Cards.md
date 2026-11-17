# Recommended Cards for Your Petkit Dashboard

These custom cards will take your Petkit dashboard to the next level.

## 📅 Schedule Card for Feeders

<a href=""><img src="https://raw.githubusercontent.com/Jezza34000/homeassistant_petkit/refs/heads/main/images/feeder_card.png" width="400"></a>

**➡️ Get it here:** [dispenser-schedule-card](https://github.com/cristianchelu/dispenser-schedule-card)  
*Thanks to @cristianchelu for this card.*

### Dispenser schedule card : Installation & configuration

1. Add this card to your HA with HACS: https://github.com/cristianchelu/dispenser-schedule-card
2. Configure card directly inside UI :
3. Select 'Device type' : 'PetKit'
4. Select your feeder in 'Device'
5. Save

## 🎴 Petkit Device Cards

<a href=""><img src="https://github.com/homeassistant-extras/petkit-device-cards/raw/main/assets/cards.png" width="400"></a>

**➡️ Get them here:** [petkit-device-cards](https://github.com/homeassistant-extras/petkit-device-cards)  
*Thanks to @warmfire540 for these cards.*

## ℹ️ Petkit Fresh Element Card

<a href=""><img src="https://github.com/Rimfire03/Petkit-Fresh-Element-Card/blob/main/docs/screenshot.png" width="400"></a>

**➡️ Get them here:** [🐶 Petkit Fresh Element Card](https://github.com/Rimfire03/Petkit-Fresh-Element-Card)  
*Thanks to @Rimfire03 for these cards.*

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