Coming soon...

# Touch to Keyboard
For the moment just download [this](https://github.com/CocoMake7/Getting-Started/tree/master/Code/CocoMake7_TouchKeyboard_ONE_velocity_space_RENAMED) or check all the examples [here](https://github.com/CocoMake7/Getting-Started/tree/master/Code)

# Touch to Midi
[this](https://github.com/CocoMake7/Getting-Started/tree/master/Code/CocoMake7_TouchMIDI_ONE_velocity_RENAMED)

# Velocity
This analyzes the change in the sensed cap-value, thus no re-callibration is needed. and you could even get a sensitivity to how fast you hit/touch the pad, aswell as touch and release information. so with only one pad you could trigger different letters to be send via keyboard.

# FIR filtering to reduce AC noise
we implemented a basic FIR filter to reduce the noise coming from when the laptop is connected to AC. The settings for the filter have to be calculated using the [online tool](http://t-filter.engineerjs.com)

# Testing the signals wiht High-Res MIDI
![Testing the MIDI data with PD](https://github.com/CocoMake7/Getting-Started/raw/master/photos/graphics/Screenshot_MIDI2PD_velocity.jpg)