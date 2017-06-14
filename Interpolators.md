Interpolators provide intermediary values as effects run. They calculate the values between the start and end value.

# Linear interpolation
The linear interpolation is the default interpolation used if none is selected. It works well for scalar values such as position components and ratios.

Linear interpolation works by a biased averaging of the start and end position.

# RGB Linear interpolation
The RGB linear interpolation is a naïve color blending that does not account for gamma. It supports both hex and rgb style formated colors.

# RGB Exponential interpolation
The RGB exponential interpolation is a color blending that accounts for gamma. It supports both hex and rgb style formated colors.