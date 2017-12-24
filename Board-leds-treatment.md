Leds are treated with sercomm command:

`/usr/sbin/led_app`

and the cumulative rc command:

`/usr/sbin/rc_app/rc_led_ctrl <start|stop|restart>`

## led_app Usage
Here's the typical **led_app** command usage:

`led_app on <led id>`

`led_app off <led id>`

`led_app blink <led id> <blink count> <on time> <off time>`

`led_app blink_always <led id> <blink count> <on time> <off time> <blink interval>`

`led_app blink_alt <led id> <led id2> <blink count> <on time> <off time>`

`led_app blink_tm <led id> <led id2> <blink count> <on time> <off time> <blink interval>`

`led_app reboot <secs>`

`led_app ctrl <blink_data|no_blink_data|off>`

### Legend:

**\<led id\>** = led id number: each led corresponds to a number 
(some leds are white/amber and the colour has a different number)

**\<blink count\>** = stands for number of blinks

**\<on time\>**= duty cycle led on for blinking (in ms)

**\<off time\>** = duty cycle led off from blinking (in ms)

**\<blink interval\>** = interval between blinking (in ms)

**\<secs\>** = seconds

### Functions:

**on** = turn led on

**off** = turn led off

**blink** = one led blinking for a specified time

**blink_always** = one led blinking for unspecified time

**blink_alt** = blink two leds alternatively for unspecified time

**blink_tm** = blink two leds alternatively for a specified time

**reboot** = reboot led (and machine) in X seconds

e.g.

`led_app blink_always 71 1 250 750 0`

Many combinations may be done varying: commands, duty cycles, intervals and delays.

### \<led id\> Specs
From left (power) to right (wps)

**70** power white - **71** power amber

**20** internet link white - **30** internet link amber

**50** adsl link white

**41** wifi 2.4ghz white

**42** wifi 5ghz white

**61** storage #1 left white

**60** storage #2 right white

**10** lan #1 amber - **11** lan #1 white

**12** lan #2 amber - **13** lan #2 white

**14** lan #3 amber - **15** lan #3 white

**16** lan #4 amber - **17** lan #4 white

**40** wifi radio button white

**45** wps radio button white

## led.sh

### Usage

`./led.sh <kitt|halfkitt|kittwake|halfkittwake|bright|dark|reset|help>`

This script contains some led treatment example methods.

Methods are:

**kitt)** "supercar" K.I.T.T. mode - leds run from left to right & back;

**halfkitt)** left and right led sides run from opposite and meet in the middle then back;

**kittwake)** same as kitt with wake effect - one led on, the next on before the previous off;

**halfkittwake)** halfkitt+kittwake together;

**bright)** all on white + amber;

**dark)** all off white + amber;

**reset)** return to leds normal working conditions;

**help)** brief led board guide;

**[DOWNLOAD led.sh SCRIPT](https://negan07.github.io/ancistrus/scripts/ancistrus-arm-D7000/led.sh)**