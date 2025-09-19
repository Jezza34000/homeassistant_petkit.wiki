# Developer and Contributor Guide

Want to contribute to the Petkit integration? Welcome! This page will guide you to contribute effectively to the project.

## 🚀 Getting Started

### Prerequisites

**Development Environment:**
- Python 3.11+
- Home Assistant Core (latest version)
- Git
- Recommended IDE: VSCode with Python extensions

**Technical Knowledge:**
- Python and asynchronous programming (`async`/`await`)
- Home Assistant architecture
- REST APIs and error handling
- Unit testing with `pytest`

### Environment Setup

1. **Fork the project**
```bash
git clone https://github.com/your-username/homeassistant_petkit.git
cd homeassistant_petkit
```

2. **Install development dependencies**
```bash
pip install -r requirements_dev.txt
pip install -r requirements_test.txt
```

3. **Setup pre-commit**
```bash
pre-commit install
pre-commit run --all-files
```

## 🏗️ Project Architecture

### Folder Structure

```
custom_components/petkit/
├── __init__.py              # Integration entry point
├── manifest.json            # Integration metadata
├── config_flow.py           # Configuration interface
├── const.py                 # Global constants
├── coordinator.py           # Data manager
├── entity.py                # Base entity classes
├── api/
│   ├── __init__.py
│   ├── client.py            # Petkit API client
│   └── exceptions.py        # Custom exceptions
├── entities/
│   ├── __init__.py
│   ├── sensor.py            # Sensors
│   ├── switch.py            # Switches
│   ├── button.py            # Buttons
│   ├── camera.py            # Cameras/media
│   └── select.py            # Selectors
├── translations/            # Translation files
└── services/
    ├── media_manager.py     # Media management
    └── bluetooth_relay.py   # Bluetooth relay
```

### Main Components

**DataUpdateCoordinator** (`coordinator.py`)
- Centralized data management
- Smart polling
- API error handling

**API Client** (`api/client.py`)
- Interface with Petkit API
- Authentication and session management
- Rate limiting handling

**Entities** (`entities/`)
- Implementation of different HA entity types
- API data mapping to HA

## 🛠️ Development

### Adding a New Device

1. **Identify the device**
```python
# In const.py
DEVICE_TYPE_NEW = "new_device"
DEVICE_MODELS_NEW = ["model1", "model2"]
```

2. **Create entities**
```python
# In entities/sensor.py
class NewDeviceBatterySensor(PetkitSensor):
    def __init__(self, device, coordinator):
        super().__init__(device, coordinator)
        self._attr_name = f"{device.name} Battery"
        self._attr_device_class = SensorDeviceClass.BATTERY
        
    @property
    def native_value(self):
        return self.device.data.get("battery_level")
```

3. **Add support in integration**
```python
# In __init__.py
async def async_setup_entry(hass, entry):
    # Logic to add new device
    if device.type == DEVICE_TYPE_NEW:
        entities.extend(create_new_device_entities(device, coordinator))
```

### Adding a New Feature

1. **API client extension**
```python
# In api/client.py
async def get_new_feature_data(self, device_id: str) -> dict:
    """Retrieve new feature data."""
    url = f"{self.base_url}/devices/{device_id}/new_feature"
    response = await self._request("GET", url)
    return response.get("data", {})
```

2. **Create new entity**
```python
# In entities/
class NewFeatureEntity(PetkitEntity):
    def __init__(self, device, coordinator):
        super().__init__(device, coordinator)
        self._attr_name = f"{device.name} New Feature"
        
    async def async_update(self):
        data = await self.coordinator.api.get_new_feature_data(self.device.id)
        self._attr_state = data.get("status")
```

### Testing

**Unit Tests**
```python
# tests/test_sensor.py
import pytest
from custom_components.petkit.entities.sensor import BatterySensor

@pytest.mark.asyncio
async def test_battery_sensor():
    # Mock device and coordinator
    device = MockDevice()
    coordinator = MockCoordinator()
    
    sensor = BatterySensor(device, coordinator)
    assert sensor.device_class == SensorDeviceClass.BATTERY
```

**Integration Tests**
```python
# tests/test_config_flow.py
async def test_config_flow_success(hass):
    result = await hass.config_entries.flow.async_init(
        DOMAIN, context={"source": SOURCE_USER}
    )
    assert result["type"] == RESULT_TYPE_FORM
```

### Media Management

**Adding new media type**
```python
# In services/media_manager.py
class MediaManager:
    async def download_new_media_type(self, device_id: str):
        """Download new media type."""
        media_list = await self.api.get_new_media(device_id)
        for media in media_list:
            await self._download_media(media, "new_type")
```

## 🧪 Testing and Validation

### Running Tests

```bash
# Unit tests
pytest tests/ -v

# Tests with coverage
pytest tests/ --cov=custom_components.petkit --cov-report=html

# Integration tests
pytest tests/test_config_flow.py -v
```

### Code Validation

```bash
# Automatic formatting
black custom_components/petkit/
isort custom_components/petkit/

# Style checking
flake8 custom_components/petkit/
pylint custom_components/petkit/

# Type checking
mypy custom_components/petkit/
```

### Manual Testing

1. **Development installation**
```bash
# Symbolic link to your development folder
ln -s /path/to/dev/custom_components/petkit /config/custom_components/petkit
```

2. **Testing with real devices**
- Set up test HA environment
- Use test Petkit accounts
- Test all scenarios (connection, disconnection, errors)

## 📖 Documentation

### Code Documentation

```python
class NewEntity(PetkitEntity):
    """Represents a new Petkit entity.
    
    This entity handles specific functionality for the new device
    and exposes data through the Home Assistant interface.
    
    Attributes:
        device: Associated Petkit device
        coordinator: Data coordinator
    """
    
    async def async_custom_method(self, param: str) -> bool:
        """Custom method for the entity.
        
        Args:
            param: Configuration parameter
            
        Returns:
            True if operation succeeds, False otherwise
            
        Raises:
            PetkitException: On API error
        """
```

### Translations

**Adding a new language**
```json
// translations/en.json
{
  "config": {
    "step": {
      "user": {
        "title": "Petkit Configuration",
        "description": "Configure your Petkit integration"
      }
    }
  },
  "entity": {
    "sensor": {
      "battery_level": {
        "name": "Battery Level"
      }
    }
  }
}
```

## 🚀 Contributing

### Contribution Process

1. **Fork and branch**
```bash
git checkout -b feature/new-feature
```

2. **Development**
- Follow code conventions
- Add tests
- Document changes

3. **Validation**
```bash
pre-commit run --all-files
pytest tests/ -v
```

4. **Pull Request**
- Clear description of changes
- Passing tests
- Up-to-date documentation

### Code Conventions

**Naming**
- Classes: `PascalCase`
- Functions/variables: `snake_case`
- Constants: `UPPER_SNAKE_CASE`
- Files: `snake_case.py`

**Docstrings**
```python
async def fetch_device_data(self, device_id: str) -> Dict[str, Any]:
    """Fetch device data.
    
    Args:
        device_id: Unique device identifier
        
    Returns:
        Dictionary containing device data
        
    Raises:
        APIException: If API returns error
        NetworkException: On network issues
    """
```

**Error Handling**
```python
try:
    result = await self.api.get_data()
except APIException as exc:
    _LOGGER.error("API error: %s", exc)
    raise UpdateFailed(f"Unable to fetch data: {exc}")
except Exception as exc:
    _LOGGER.exception("Unexpected error: %s", exc)
    raise
```

## 🛡️ Security and Best Practices

### Security

- ✅ Never log credentials
- ✅ Use secure sessions
- ✅ Validate all user inputs
- ✅ Handle network timeouts

### Performance

- ✅ Use `async`/`await` correctly
- ✅ Avoid synchronous API calls
- ✅ Implement smart caching
- ✅ Limit concurrent requests

### Compatibility

- ✅ Support recent HA versions
- ✅ Graceful dependency handling
- ✅ Test on different configurations
- ✅ Entity backward compatibility

## 🌟 Roadmap and Ideas

### Features to Develop

**Short term:**
- Support for new device models
- Performance improvements
- Advanced configuration interface

**Medium term:**
- Real-time video streaming
- Google Assistant/Alexa integration
- Advanced health monitoring

**Long term:**
- Machine learning for pet habits
- Public API for third-party developers
- Extended IoT support

### How to Contribute

**Beginner Developers:**
- Simple bug fixes
- Documentation improvements
- Translation additions

**Experienced Developers:**
- New features
- Performance optimizations
- Architecture and design

**Home Assistant Experts:**
- Advanced integrations
- Standards and compliance
- Technical leadership

## 💬 Developer Community

### Discord

Join our developer-dedicated Discord channel:
[![Discord][discord-shield]][discord]

**Available Channels:**
- `#dev-general`: General discussion
- `#dev-help`: Technical help
- `#dev-api`: API questions
- `#dev-testing`: Test coordination

### Recognition

Contributors are highlighted:
- 🏆 "Contributors" section in README
- 🎖️ Recognition badges
- 📣 Discord announcements
- 🎁 Swag for major contributions

## 📚 Useful Resources

### Home Assistant Documentation
- [Integration Architecture](https://developers.home-assistant.io/docs/architecture/)
- [Entity Guide](https://developers.home-assistant.io/docs/core/entity/)
- [Config Flow](https://developers.home-assistant.io/docs/config_entries_config_flow_handler/)

### Development Tools
- [HASS CLI](https://github.com/home-assistant-ecosystem/home-assistant-cli)
- [Developer Tools](https://www.home-assistant.io/integrations/developer_tools/)
- [Template Editor](https://www.home-assistant.io/docs/tools/dev-tools/)

### Petkit API
- Python client: [py-petkit-api](https://github.com/Jezza34000/py-petkit-api)
- Internal API documentation
- Implementation examples

Thank you for contributing to improving the Petkit integration! 🐾

---

[discord-shield]: https://img.shields.io/discord/1318098700379361362.svg?style=for-the-badge&label=Discord&logo=discord&color=5865F2
[discord]: https://discord.gg/Va8DrmtweP