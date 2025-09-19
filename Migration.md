# Migration from RobertD502/home-assistant-petkit

If you're currently using the [RobertD502/home-assistant-petkit](https://github.com/RobertD502/home-assistant-petkit) integration, migrating to this new integration is simple and seamless!

## 🚀 Migration Process

### Migration Steps

1. **Install this integration** directly over the existing one
2. **Restart Home Assistant** to apply changes

That's it! 🎉

## ✅ What's Automatically Preserved

- ✅ **Login credentials** (username, password, region)
- ✅ **Existing device configuration**
- ✅ **Entity histories** (in most cases)
- ✅ **Basic integration settings**

## 🆕 What's Automatically Added

After migration, you'll automatically benefit from:

### New Features
- 🎬 **Advanced media management** (photos and videos)
- 🔄 **Smart adaptive polling**
- 🔗 **Bluetooth relay support** for fountains
- 📊 **New monitoring entities**
- 🌍 **Extended multilingual support**

### Technical Improvements
- 🛠️ **Optimized API client**
- 🐛 **Bug fixes**
- 🔒 **Enhanced security**
- ⚡ **Improved performance**

## ⚠️ Migration Considerations

### Potential Entity Changes

> **📝 Important Note**
>
> Some entity names may have changed. If you encounter issues with your automations or scripts, you may need to update them to match the new entity names.

### Types of Possible Changes

| Old Format | New Format | Impact |
|------------|------------|---------|
| `sensor.petkit_feeder_food` | `sensor.fresh_element_food_level` | Automations need updating |
| `sensor.petkit_litter_status` | `sensor.puramax_status` | Scripts need modification |
| `switch.petkit_feeder_manual` | `button.fresh_element_manual_feed` | Entity type changed |

## 🔧 Post-Migration Actions

### 1. Entity Verification

After migration, check your entities in:
- `Settings` → `Devices & Services` → `Petkit Smart Devices`
- `Developer Tools` → `States`

### 2. Automation Updates

If some automations stop working:

1. Go to `Settings` → `Automations & Scenes`
2. Identify automations with errors
3. Open them and update entity names
4. Test the modified automations

### 3. Script Updates

Same process for scripts:

1. `Settings` → `Automations & Scenes` → `Scripts`
2. Check and fix entity names
3. Test functionality

### 4. Dashboard Updates

Check your Lovelace cards:

1. Dashboard edit mode
2. Check cards with errors
3. Update entities in card configuration

## 🆕 New Feature Configuration

After migration, take advantage of configuring new options:

### Media Configuration

1. Go to `Settings` → `Devices & Services` → `Petkit Smart Devices`
2. Click `Configure`
3. Enable new media options:
   - Image retrieval
   - Video retrieval (if Care+ subscription)
   - External storage configuration

### Bluetooth Relay Configuration

If you have Petkit fountains:

1. Enable Bluetooth relay option
2. Configure scan interval
3. Verify fountain detection

## 🔍 Feature Comparison

| Feature | Old Integration | New Integration |
|---------|----------------|-----------------|
| **Device Control** | ✅ Basic | ✅ Advanced |
| **Monitoring** | ✅ Limited | ✅ Complete |
| **Media** | ❌ Not available | ✅ Photos + Videos |
| **Bluetooth Relay** | ❌ Not available | ✅ Full support |
| **Adaptive Polling** | ❌ Not available | ✅ Smart |
| **Multilingual** | ⚠️ Limited | ✅ 9 languages |
| **Custom Cards** | ⚠️ Limited | ✅ Dedicated cards |

## 🆘 Migration Troubleshooting

### Common Issues and Solutions

**Integration doesn't appear after installation:**
- Verify HACS downloaded the integration
- Restart Home Assistant
- Check logs for errors

**Missing entities after migration:**
- Wait a few minutes for synchronization
- Restart the integration
- Check Petkit API connection

**Broken automations:**
- Note old entity names before migration
- Use search/replace tool
- Test automations one by one

**Configuration errors:**
- Remove and reconfigure integration
- Verify Petkit credentials
- Check detailed logs

## 📊 Post-Migration Verification

### Verification Checklist

- [ ] **Connection**: Integration connects properly
- [ ] **Devices**: All your devices are detected
- [ ] **Entities**: Main entities are working
- [ ] **Automations**: Critical automations work
- [ ] **Dashboard**: Cards display correctly
- [ ] **Media**: New media features are active

## 🆕 Enjoy New Features

After successful migration, check:

- [Media Management](Media-Management) to configure photos and videos
- [Recommended Cards](Recommended-Cards) to enhance your dashboard
- [Advanced Configuration](Configuration) to optimize performance

## 💬 Support

If you encounter migration issues:

- 📖 Check [Troubleshooting](Troubleshooting) page
- 💬 Join our [Discord](https://discord.gg/Va8DrmtweP)
- 🐛 Open a [GitHub issue](https://github.com/Jezza34000/homeassistant_petkit/issues)

Migration usually goes smoothly, but we're here to help if needed!