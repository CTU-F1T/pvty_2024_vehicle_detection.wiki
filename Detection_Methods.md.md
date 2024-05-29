# Detection Methods

## Measurement Requirements
- Detect opponent vehicles within 2 meters but no less than 30cm.
- Opponent can be anywhere between 9 and 3 o'clock relative to the vehicle.
- Determine opponent's position with 5cm maximum deviation.
- Determine opponent's orientation with 25° precision.
- Processing time should be less than 300ms.

## Research on Methods
Several methods were researched to meet the above requirements, including:
- **LIDAR:** Provides high precision and range but may be costly.
- **Ultrasonic Sensors:** Cost-effective but less precise.
- **Camera-based Systems:** Versatile and can provide orientation data.

### LIDAR
LIDAR systems offer high precision and range, making them suitable for detecting opponent vehicles. They are already integrated into the original F1tenth platform, providing reliable distance measurements.

### Ultrasonic Sensors
Ultrasonic sensors are a cost-effective solution but are less precise compared to LIDAR and camera systems. They might not provide the required accuracy and precision for our specific needs.

### Camera-based Systems
Camera-based systems provide a versatile solution capable of capturing detailed information about the opponent's position and orientation. They offer high resolution and can be used for both distance measurement and orientation determination.

## Selected Methods
After evaluating various methods, the following were selected:
- **LIDAR** for precise distance measurement (already part of the F1tenth platform).
- **Camera-based System** for orientation determination and additional positional data.

## Detection Methods
### Gradient Merge & Centroid Detection
- **Advantages:**
  - Fast processing.
  - No AprilTag needed.
  - Utilizes all sensors.

### AprilTag Detection
- **Advantages:**
  - Easy to implement.
  - Fast processing.
- **Disadvantages:**
  - AprilTag must be visible -> utilizes just the camera

## Technical specifications of used sensors 

### Intel® RealSense™ LiDAR Camera L515
- **LiDAR Technology:** High-accuracy depth sensing from 0.25 to 9 meters.
- **2MP RGB Camera:** High-quality color image capture.
- **Field of View (FoV):** 
  - Depth: 70° × 55° (H × V).
  - RGB: 70° × 43° (H × V).
- **Frame Rate:** Up to 30 fps for both depth and RGB capture.

### Hokuyo 10LX LiDAR
- **Measurement Range:** Up to 10 meters.
- **Wide Field of View (FoV):** 270° horizontal scanning angle.
- **High Scanning Speed:** 25 milliseconds per scan (40 Hz).

## Sensor Placement Showcase
![Sensor Placement Showcase](https://github.com/CTU-F1T/pvty_2024_vehicle_detection/assets/104455049/1e7e8991-36a4-4b9c-99f9-6d86ee7d1229)

## Measurement Techniques
### LIDAR Data Processing
- **Objective:** Use LIDAR for accurate distance measurements within the specified range.
- **Method:** Process the LIDAR data to detect objects and measure their distance from the vehicle.

### Camera Data Processing
- **Objective:** Determine the opponent vehicle's orientation and position.
- **Method:** Utilize image processing algorithms to analyze the camera data and extract relevant information about the opponent vehicle.

### Integration of Sensor Data
- **Objective:** Combine data from both LIDAR and camera systems for accurate position and orientation detection.
- **Method:** Implement sensor fusion techniques to integrate LIDAR distance measurements with camera orientation data, ensuring precise detection within the required parameters.
