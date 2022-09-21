tested on Home Assistant >= 2022.06

# Custom integration
If you want to integrate your cam automagically, please visit this repo:
https://github.com/roleoroleo/yi-hack_ha_integration

# Manual integration
If you want to create entities manually, read below.

## Image support
This hack implements a standard ONVIF interface, thanks to @KoynovStas - https://github.com/KoynovStas/onvif_srvd

Configure your cam using standard ONVIF integration in Home Assistant.
RTSP stream and snapshot feature are supported.
PTZ is also supported for models that have it.

## Event detection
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
mqtt:
  binary_sensor:
    - state_topic: "home-assistant/kitchen/motion_detection"
      name: "Motion detection - kitchen"
      payload_on: "motion_start"
      payload_off: "motion_stop"
      qos: 1
```

You can also set up a cam that displays screenshots during a motion detection event.
Add the following steps to the previous configuration.
1. Set the topic suffix for motion event image (e.g. "motion_detection_image")
2. Check advanced options if you want to change qos or retain parameters.
3. Save configuration

Configure Home Assistant adding a camera like this.

```
mqtt:
  camera:
    - topic: "home-assistant/kitchen/motion_detection_image"
      name: "Motion detection image - kitchen"
```
