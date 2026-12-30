# ADD Automations — Home Assistant Blueprints

**December 2026**

This collection includes seven reusable Home Assistant blueprints for voice control, multiroom audio, departure reminders, water leak protection, and system monitoring.

## Voice and audio

- **Assist Music Playback Manager** pauses music while Assist listens, adjusts the volume for spoken replies, and resumes playback afterward with an optional fade-in.
- **Audio Multiroom Recovery** detects LinkPlay speakers that are online but unavailable in Music Assistant. It releases affected speakers from stuck groups so they can be used again.

## Presence and home protection

- **GPS Departure Confirmation** asks the last of two residents to leave whether to run a configured action, such as switching thermostats to energy-saving mode. It cancels the request if someone returns or location data becomes unavailable.
- **Flood Pump Protection** switches off the water pump when a leak sensor detects water. If the pump does not report that it is off within 10 seconds, the alert asks for an immediate check.

## Monitoring and maintenance

- **Low Battery Monitor** reports batteries below a configurable threshold on a schedule. It can also flag sensors that stop reporting battery levels.
- **Offline Devices Monitor** groups outage and recovery alerts for devices and services. It suppresses duplicate alerts when a Zigbee2MQTT outage affects multiple devices.
- **System Health Monitor** alerts users to failed or missed backups, server restarts, and high disk usage.

All three monitoring blueprints can publish their current status over MQTT for display on a dashboard or floor plan.
