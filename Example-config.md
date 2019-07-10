An example config
```
# Hash tag is considered a comment, can only be in beginning of sentence
# You must fill in all fields even if analog scales is not used by digital inputs etc...

# masterId.slaveId.Pin;pinExtra;iomode;reverse;center;pinMin;pinMax;xplaneDataRef;xplaneMin;xplaneMax;xplaneExtra;

# example string:
# 1.0.D5;0;DI_INPUT_PULLUP;0;0;0;1;sim/cockpit/switches/pitot_heat_on;0;1;0;
# 1.0.A0;0;AI_RAW;0;500;100;900;sim/joystick/yoke_pitch_ratio;-1.0;1.0;0;

/192.168.0.105 34555/ # this tells it to use ethernet for the moment


1.0.D13;0;DO_BOOL;0;0;0;0;sim/cockpit/switches/pitot_heat_on;0;1;0;
1.0.D2;0;DO_TM1637_DEC;0;1.0;0;0;sim/cockpit2/gauges/indicators/compass_heading_deg_mag;0;1;3;

# set electric pins for display
#1.0.D4;0;DO_LOW;0;1.0;0;0;sim/cockpit2/gauges/indicators/airspeed_kts_pilot;0;1;0;
#1.0.D5;0;DO_HIGH;0;1.0;0;0;sim/cockpit2/gauges/indicators/airspeed_kts_pilot;0;1;0;

# Servo test
1.0.D8;0;AO_SERVO;0;1.0;0;0;sim/cockpit2/gauges/indicators/airspeed_kts_pilot;0;1;3;

# PWM test
1.0.D11;0;AO_PWM;0;1.0;0;0;sim/cockpit2/gauges/indicators/airspeed_kts_pilot;0;1;3;

# Rotary test
1.0.D22;0;DI_ROTARY_ENCODER_TYPE1;0;10.0;0;0;sim/cockpit/radios/com1_freq_hz;0;1;23; ## Extra pin not used it will always use pin+1 as extra

# Slave board test
1.1.A1;0;AI_FILTER;1;500;12;1024;sim/joystick/yoke_pitch_ratio;-1.0;1.0;0;
1.1.D13;0;DO_BOOL;0;0;0;0;sim/cockpit/electrical/landing_lights_on;0;1;0;

# 4x4 key matrix test
1.1.D2;6;DI_4X4;0;0;0;0;sim/cockpit/switches/pitot_heat_on;0;1;0;
1.1.D2;2;DI_4X4;0;0;0;0;sim/cockpit/electrical/landing_lights_on;0;1;1;
1.1.D2;13;DI_4X4;0;0.1;0;0;sim/flightmodel/controls/elv_trim;-1.0;1.0;2;

```