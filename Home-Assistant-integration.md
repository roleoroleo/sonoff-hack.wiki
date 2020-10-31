tested on Home Assistant >= 0.110

# Image support
This hack implements a standard ONVIF interface, thanks to @KoynovStas - https://github.com/KoynovStas/onvif_srvd

Configure your cam using standard ONVIF integration in Home Assistant.
RTSP stream and snapshot feature are supported.
PTZ is also supported for models that have it.

# Event detection
The only feature not present in ONVIF is the event detection.
If you want to use it, configure your cam as a mqtt sensor:
1. Access to the web interface
2. Go to MQTT section
3. Enable mqtt and set the server parameters (ip, port, etc...)
4. Set the topic prefix (e.g. "home-assistant/kitchen")
5. Set the topic suffix for motion event (e.g. "motion_detection")
6. Set the motion start message (e.g. "ON")
7. Check advanced options if you want to change qos or retain parameters.
8. Save configuration

Configure Home Assistant adding a binary sensor like this.

```
binary_sensor:
  - platform: mqtt
    name: "Motion detection - kitchen"
    state_topic: "home-assistant/kitchen/motion_detection"
    payload_on: "ON"
    qos: 1
    off_delay: 10
```

You can also set up a cam that displays screenshots during a motion detection event.
Add the following steps to the previous configuration.
1. Set the topic suffix for motion event image (e.g. "motion_detection_image")
2. Check advanced options if you want to change qos or retain parameters.
3. Save configuration

Configure Home Assistant adding a camera like this.

```
camera:
  - platform: mqtt
    name: "Motion detection image - kitchen"
    topic: "home-assistant/kitchen/motion_detection_image"
```
