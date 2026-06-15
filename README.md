# Motion Detection Using Python

A real-time motion detection system built using Python, OpenCV, PyQt5, and Pygame. The application captures live video from a webcam, detects motion using frame differencing techniques, provides desktop notifications, triggers alarm sounds, and maintains a history log of detected motion events.

## Features

* Real-time motion detection using webcam feed
* Adjustable motion sensitivity control
* Region of Interest (ROI) selection for focused monitoring
* Desktop notifications when motion is detected
* Alarm sound alerts for security monitoring
* Motion event logging with timestamps
* Event history viewer using a graphical user interface
* Export motion detection logs to a file
* Start and stop monitoring through an interactive GUI

## Technologies Used

* Python
* OpenCV
* PyQt5
* Pygame
* Plyer
* Imutils

## Project Structure

```text
pythonProject/
│
├── motion.py              # Main application
├── detection.py           # Motion detection logic
├── motion_events.log      # Generated motion logs
└── .idea/                 # IDE configuration files
```

## Installation

1. Clone the repository:

```bash
git clone https://github.com/your-username/motion-detection.git
cd motion-detection
```

2. Install required dependencies:

```bash
pip install opencv-python pyqt5 pygame plyer imutils
```

3. Configure the alarm sound path inside `motion.py`.

4. Run the application:

```bash
python motion.py
```

## How It Works

1. The webcam continuously captures video frames.
2. Frames are converted to grayscale and blurred to reduce noise.
3. Consecutive frames are compared to identify movement.
4. If movement exceeds the configured threshold:

   * Motion is detected.
   * A desktop notification is displayed.
   * An alarm sound is triggered.
   * The event is recorded with a timestamp.
5. Users can review motion history and export logs.

## Use Cases

* Home security monitoring
* Office surveillance
* Restricted area monitoring
* Smart automation projects
* Educational computer vision projects

## Future Enhancements

* Email alerts with snapshots
* Cloud-based event storage
* Multiple camera support
* Face recognition integration
* Video recording during motion events
* Dark mode user interface

## Author

Sohan Sai

## License

This project is licensed under the MIT License.
