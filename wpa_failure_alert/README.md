# Get Notifications When Someone is Trying to Hack Your Wi-Fi

Notes on how I set up a process to generate alerts via Home Assistant when WPA authentication failures occur within a network of UniFi access points.

**Note:** The UniFi network app settings paths used in the following notes are based on version 11.1.61 of the Network app, as of 2026-12-13.  Be aware that these paths change frequently between versions.

## Set up mosquitto MQTT broker somewhere.

There is a mosquitto server run-time that can be added to Home Assistant, but I have it installed as a service on one of my other servers instead.

Install mosquitto:

        $ sudo dnf install mosquitto

Edit <code>/etc/mosquitto/mosquitto.conf</code> and put <code>include_dir /etc/mosquitto/conf.d</code> at the bottom.

Create <code>/etc/mostquitto/conf.d/local.conf</code>:

        # Listen on the standard MQTT port
        listener 1883
        
        # Require username/password authentication
        allow_anonymous false
        password_file /etc/mosquitto/passwd
        
        # Persist messages and subscriptions
        persistence true
        persistence_location /var/lib/mosquitto/

Use the <code>mosquitto_passwd</code> command to add a unique userid / password for this process.
 
### Setup the rsyslog service to receive log messages from the UniFi network app

1. Install rsyslog:

        $ sudo dnf install rsyslog

2. Create /etc/rsyslog.d/10-unifi.conf

        module(load="imudp")
    
        ruleset(name="unifi") {
            action(
                type="omfile"
                file="/var/log/unifi.log"
                fileCreateMode="0640"
            )
        }
    
    input(
        type="imudp"
        port="514"
        ruleset="unifi"
    )

3. Open port 514 in firewalld

### Configure UniFi network app to send log messages to rsyslog server

    1. Open Settings -> CyberSecure -> Traffic Logging
    2. Configure "Activity Logging (Syslog)" to "SIEM Server"
    3. Set "Contents" to at least include "Access Points" and "Security Detections"
    4. Set "Server Address" to the IP/hostname of the rsyslog server and "Port" to 514  

### A Python script monitors the rsyslog file and publishes a MQTT message when an authentication failure occurs

See the <code>wpa_failure_alerts</code>, <code>wpa_failure_alerts_config.py</code>, and <code>wpa_failure_alerts.service</code> files.

This script is based on the log message format used in UniFi access point firmware version 6.8.2.  Other firmware versions may used a different format and require script modifications.  Each UniFi access point logs its activity in a local log.  It is possible to view these logs, and the message formats, by logging into an access point with SSH.  The userid and password that can be used for that purpose is the one that is set in the UniFi console at UniFi Devices -> Device Updates and Settings -> Device SSH Settings.

### Home Assistant monitors the MQTT topic and sends notifications

The "MQTT" integration must be installed in Home Assistant.

The automation can be set up in the Home Assistant automations UI.  Here's the yaml configuration for this automation, for reference:

        alias: >-
          WPA Authentication Failure notifications based on MQTT message from UniFi
          access points
        description: ''
        triggers:
          - trigger: mqtt
            options:
              topic: unifi/authentication/failure
        conditions: []
        actions:
          - action: notify.persistent_notification
            metadata: {}
            data:
              message: |-
                A device failed Wi-Fi authentication.  

                Client MAC: {{ trigger.payload_json.mac }} 
                Access Point: {{ trigger.payload_json.ap }} 
                Failures: {{ trigger.payload_json.failures }} 
                Time: {{ trigger.payload_json.timestamp }}
              title: Wi-Fi Authentication Failure
          - action: notify.send_message
            metadata: {}
            target:
              entity_id: notify.dave_s_z_fold7
            data:
              message: |-
                A device failed Wi-Fi authentication.

                Client MAC: {{ trigger.payload_json.mac }}
                Access Point: {{ trigger.payload_json.ap }}
                Failures: {{ trigger.payload_json.failures }}
                Time: {{ trigger.payload_json.timestamp }}
              title: WiFi Authentication Failure
        mode: single
