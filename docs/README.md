# hss_interfaces Package

## Purpose
The `hss_interfaces` package defines the custom ROS 2 message (`msg`) and service (`srv`) types used for communication between different nodes within the HSS. This ensures a standardized and clear communication protocol across the entire system.

## Functionality
This package contains all the custom data structures required for the HSS project.

### Custom Message Definitions (`msg`)
- **`GimbalCommand.msg`**: For sending desired gimbal orientation (pan/tilt) or angular rates.
- **`GimbalMotorFeedback.msg`**: For receiving the current pan and tilt angles from the gimbal motors.
- **`GimbalStatus.msg`**: For reporting the general health, calibration, and status of the gimbal hardware.
- **`OpState.msg`**: For broadcasting the current operational state of the system (e.g., SAFE, AUTO_TRACK).
- **`Target.msg`**: For conveying detailed information about a single detected target (ID, position, confidence, class, color, etc.).
- **`TargetArray.msg`**: For publishing a list of all targets detected in a single frame.
- **`UiMouseTarget.msg`**: For sending user mouse interactions (clicks, drags) from the GUI for manual targeting.

### Custom Service Definitions (`srv`)
- **`FireCommand.srv`**: Defines a request-response interaction for commanding the laser to fire with specific parameters (duration, power).
- **`SetMode.srv`**: Defines a request-response interaction for changing the operational mode of the system.

### Inter-node Communication
These definitions are crucial for enabling seamless and type-safe communication between all HSS components, from the vision system to the gimbal control and operation manager.
