# Experimental Results

## Detection Methods
In our project, we explored two primary detection methods:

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
  - AprilTag must be visible.

### Measurement Setup
To ensure accurate data collection, we carefully set up our measurement environment. The image below shows the setup used for taking the measurements:
![normal_showcase](https://github.com/CTU-F1T/pvty_2024_vehicle_detection/assets/104455049/c7da37cc-cc89-44a7-8312-e8c40e623b60)
![rotation_showcase](https://github.com/CTU-F1T/pvty_2024_vehicle_detection/assets/104455049/6d102f8f-b955-4ce3-a0d3-763651f4da72)

## Measurement Results
![Measurements results](https://github.com/CTU-F1T/pvty_2024_vehicle_detection/assets/104455049/9e3e7832-a0d7-4d2d-a078-34daa677e5a2)

### Translation Measurements
The translation measurements compare the actual (real) positions of the opponent vehicle with the positions detected using AprilTag and gradient merge methods. The graph below shows the results:
- **Analysis:**
  - Both methods, AprilTag and gradient merge, closely match the real positions with minimal deviations.
  - The gradient merge method demonstrates consistency across various positions, indicating its robustness.

### Rotation Measurements
The rotation measurements compare the actual (real) orientations of the opponent vehicle with the orientations detected using AprilTag and gradient merge methods. The graph below shows the results:
- **Analysis:**
  - The AprilTag detection method shows good accuracy when the tag is visible.
  - The gradient merge method could not measure rotation, making it dependent on AprilTags for orientation data.
  - The AprilTag method meets the requirement of determining the opponent's orientation with a maximum deviation of 25°.

## Conclusion
- **Gradient Merge & Centroid Detection:**
  - This method proved to be effective and fast for position detection, utilizing all sensors without relying on the visibility of AprilTags.
  - It provides reliable and accurate measurements for position.

- **AprilTag Detection:**
  - This method is easy to implement and provides fast and accurate results for both position and orientation when the AprilTag is visible.
  - It is less reliable when the tag is not in the field of view, making it less versatile than the gradient merge method for orientation detection.

Overall, both methods have their strengths. The gradient merge & centroid detection method offers flexibility and robustness for position detection, while the AprilTag detection method is necessary for accurate orientation detection when the tag is visible.