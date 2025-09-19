# Media and Video Management

The Petkit integration allows you to access all your media from Petkit devices directly in Home Assistant.

## 🎞️ Video Clips

<a href=""><img src="https://raw.githubusercontent.com/Jezza34000/homeassistant_petkit/refs/heads/main/images/media_video.png" width="550"/></a>

## 🖼️ Image Gallery

<a href=""><img src="https://raw.githubusercontent.com/Jezza34000/homeassistant_petkit/refs/heads/main/images/media_image.png" width="550"/></a>

## 📋 Important Media Information

> **📅 Time Limitation**
>
> Media accessible on Home Assistant is ONLY from the current day. It's not possible to download from previous days.

### Feature Compatibility

| Feature | Availability | Requirements |
|---------|-------------|--------------|
| 🖼️ **Photos** | All devices with camera | **No subscription required** |
| 🎞️ **Videos** | All devices with camera | **Care+ subscription REQUIRED** |
| 📹 **Live Stream** | Not available | Not currently supported |

## ⚙️ Media Configuration

### Recommended Storage

> **⚠️ IMPORTANT - External storage recommended**
>
> It's strongly recommended to use external storage for media files because:
> - Devices can generate many files
> - Home Assistant storage can fill up quickly
> - Particularly critical if "Retrieve videos" option is enabled

### External Storage Configuration

1. Go to `Settings` → `System` → `Storage` → `Add network storage`
2. Mount your external storage
3. Use the path `/your_storage_name` in configuration

> **⚠️ Path Warnings**
> - Do NOT use the full path shown in "Remote share path"
> - Paths are case-sensitive
> - Use only the mount name

### Configuration Options

<a href=""><img src="https://raw.githubusercontent.com/Jezza34000/homeassistant_petkit/refs/heads/main/images/media_options.png"/></a>

| Option | Description | Default Value |
|--------|-------------|---------------|
| **Media path** | Storage directory for files | `/media` |
| **Refresh interval** | Update frequency (minutes) | `5` |
| **Retrieve images** | Enable image downloading | `Enabled` |
| **Retrieve videos** | Enable video downloading | `Disabled` |
| **Event types** | Events triggering downloads | `Eat, Feed, Toileting` |
| **Retention** | Days to keep files | `3` (0 = unlimited) |

## 📱 Available Event Types

### Food Feeders
- **Eat**: Pet eating
- **Feed**: Food dispensing
- **Approach**: Pet approaching
- **Leave**: Pet leaving

### Automatic Litters
- **Toileting**: Litter box usage
- **Enter**: Entering litter box
- **Exit**: Exiting litter box
- **Cleaning**: Cleaning cycle

### Fountains
- **Drink**: Pet drinking
- **Approach**: Approaching fountain

## 🗂️ File Organization

### Folder Structure
```
/media/petkit/
├── images/
│   ├── feeder_name/
│   │   ├── 2025-09-19_eat_001.jpg
│   │   └── 2025-09-19_feed_002.jpg
│   └── litter_name/
│       └── 2025-09-19_toileting_001.jpg
└── videos/
    ├── feeder_name/
    │   ├── 2025-09-19_eat_001.mp4
    │   └── 2025-09-19_feed_002.mp4
    └── litter_name/
        └── 2025-09-19_toileting_001.mp4
```

### Naming Convention
Format: `YYYY-MM-DD_[event]_[number].[extension]`

Examples:
- `2025-09-19_eat_001.jpg`
- `2025-09-19_toileting_003.mp4`
- `2025-09-19_feed_012.jpg`

## 🎬 Accessing Media in Home Assistant

### Via Media Browser
1. Go to `Media` in the sidebar
2. Navigate to the `petkit` folder
3. Browse folders by device and type

### Via Dashboard Cards
Media can be integrated into your custom cards for direct access from your dashboard.

## 🔧 Media Troubleshooting

### Common Issues

**Media not downloading:**
- Check that corresponding option is enabled
- Verify Care+ subscription for videos
- Check available storage space

**Path errors:**
- Verify case sensitivity
- Ensure storage is mounted
- Use mount name, not full path

**Missing media:**
- Media only available for current day
- Check configured event types
- Verify refresh interval

### Useful Logs

To diagnose issues:
1. Enable debug mode for `custom_components.petkit`
2. Check Home Assistant logs
3. Join our [Discord](https://discord.gg/Va8DrmtweP) for help

## 📊 Usage Monitoring

### Created Entities
The integration automatically creates entities for:
- Number of photos downloaded today
- Number of videos downloaded today
- Storage space used
- Last media sync

### Possible Automations
You can create automations for:
- Notifications on new media
- Automatic cleanup of old files
- Storage space alerts
- Automatic cloud backup

## Next Steps

Once your media is configured, check:
- [Recommended Cards](Recommended-Cards) to display your media
- [Configuration](Configuration) to adjust settings
- [Troubleshooting](Troubleshooting) for display issues