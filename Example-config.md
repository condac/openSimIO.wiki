An example config
```
# Hash tag is considered a comment, can only be in beginning of sentence
# You must fill in all fields even if analog scales is not used by digital inputs etc...
# masterId.slaveId.Pin;iomode;reverse;center;pinMin;pinMax;xplaneDataRef;xplaneMin;xplaneMax;extraInfo;
# example string:
# 1.0.D5;1;0;0;0;1;sim/cockpit/switches/pitot_heat_on;0;1;0;
# 1.0.A0;4;0;500;100;900;sim/joystick/yoke_pitch_ratio;-1.0;1.0;0;

/192.168.0.105 34555/ # this tells it to use ethernet for the moment

# Digital output
1.0.D13;129;0;0;0;0;sim/cockpit/switches/pitot_heat_on;0;1;0;


# Servo test
1.0.D8;132;0;1.0;0;0;sim/cockpit2/gauges/indicators/airspeed_kts_pilot;0;1;3;

# PWM test
1.0.D11;130;0;1.0;0;0;sim/cockpit2/gauges/indicators/airspeed_kts_pilot;0;1;3;

# Rotary test
1.0.D22;10;0;10.0;0;0;sim/cockpit/radios/com1_freq_hz;0;1;23; ## Extra pin not used it will always use pin+1 as extra

# TM1637
1.0.D2;135;0;1.0;0;0;sim/cockpit2/gauges/indicators/compass_heading_deg_mag;0;1;3;


#sidroder
1.0.A3;4;0;500;100;900;sim/joystick/yoke_heading_ratio;-1.0;1.0;0;

#skevroder
1.0.A2;4;0;500;100;900;sim/joystick/yoke_roll_ratio;-1.0;1.0;0;

#höjdroder
1.0.A1;4;0;500;100;900;sim/joystick/yoke_pitch_ratio;-1.0;1.0;0;

#gas höger
1.0.A4;4;0;500;100;900;sim/flightmodel/engine/ENGN_thro[0];-1.0;1.0;0;

#gas vänster
1.0.A5;4;0;500;100;900;sim/flightmodel/engine/ENGN_thro[1];-1.0;1.0;0;

# variabel för all gas: sim/cockpit2/engine/actuators/throttle_ratio_all

#höjdrodstrim
1.0.D30;3;0;0.1;0;0;sim/flightmodel/controls/elv_trim;-1.0;1.0;0;
1.0.D31;3;1;0.1;0;0;sim/flightmodel/controls/elv_trim;-1.0;1.0;0;

## kabel2
#noshjul 
1.2.A0;4;0;500;100;900;sim/flightmodel2/gear/tire_steer_command_deg[1];-1.0;1.0;0;

## Luftbroms
#ut
1.0.D35;1;0;0;0;0;sim/cockpit2/controls/speedbrake_ratio;0;1;0;
#in
1.0.D34;1;0;0;0;0;sim/cockpit2/controls/speedbrake_ratio;0;1;0;

#klaff specialfunktion för 2 pinnar
1.0.D39;15;0;0;0;30;sim/flightmodel/controls/flaprqst;0.0;1.0;38;

#avtryckare
1.0.D43;1;0;0;0;0;sim/cockpit/switches/pitot_heat_on;0;1;0;

#broms höger
1.0.D42;1;0;0;0;0;sim/cockpit2/controls/right_brake_ratio;0;1;0;
#broms vänster
1.0.D47;1;0;0;0;0;sim/cockpit2/controls/left_brake_ratio;0;1;0;

# nav ljus
1.0.D46;1;0;0;0;0;sim/cockpit/electrical/nav_lights_on;0;1;0;

# strob ljus
1.0.D49;1;0;0;0;0;sim/cockpit/electrical/strobe_lights_on;0;1;0;

# taxi ljus
1.0.D48;1;0;0;0;0;sim/cockpit/electrical/taxi_light_on;0;1;0;

# landnings ljus
1.0.D45;1;0;0;0;0;sim/cockpit/electrical/landing_lights_on;0;1;0;
```