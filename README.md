# Soil and Plant Conditions Notifier

## Description
A Java console application that records soil and plant readings for each plot, compares them with the healthy ranges of the vegetable or fruits planted, and notifies the farmer when action is needed.

## Problem Addressed
Small-scale farmers and home growers who plant vegetables such as tomatoes and fruits often check soil and plants only by sight, so dry soil, overwatering, or unsuitable temperature and humidity are noticed late and can lower the quality and amount of the harvest. Farmers with several plots also find it hard to track what each plot needs and when.

## Objectives
**General:** Develop a Java application that monitors soil and plant conditions of vegetables (tomato as the main crop) and notifies farmers when a plot needs attention.

**Specific:**
1. Register plots and choose the vegetable per plot
2. Record soil moisture, temperature, and humidity
3. Compare readings with healthy ranges
4. Produce clear notifications with suggested actions
5. Keep a history of readings and notifications
6. Validate input and handle errors

## Target Users
- Farmers and home growers

## Main Features
- Plot management
- Reading entry (typed in)
- Condition checking (normal, low, high)
- Notifications with suggested actions
- Reading and notification history

## Technologies Used
- Java (JDK 17 or later)
- Git and GitHub
- IDE: Arduino / VS Code

## Team Members and Roles
| Name | Role | GitHub |
|------|------|--------|
| PARAJAS, JOSEPH RAIN E. | Project Leader and Documentation | @rainjoseph01parajas-code |
| CORPUZ, EDGAR MATHEW H. | System/Design Lead | @username |
| ILAO, RENZO C. | Lead Programmer | @username |

## OOP Concepts Demonstrated
- **Abstraction:** `Crop` abstract class, `Notifier` interface
- **Encapsulation:** private fields with constructors, getters, setters
- **Inheritance:** `Tomato`, `Pechay`, `Eggplant` extend `Vegetable`, which extends `Crop`
- **Polymorphism:** each vegetable overrides its healthy ranges and care advice
- **Exception handling:** try-catch and a custom exception for invalid readings
- **Collections:** `ArrayList` for plots, readings, and notifications

## How to Run
```bash
git clone https://github.com/rainjoseph01parajas-code/Soil-And-Plant-Notifier.git
cd Soil-And-Plant-Notifier/src
javac *.java
java Main
```

## Sample Screenshots
![Main Menu](screenshots_main-menu.png)
![Notification](screenshots_notification.png)

## Known Limitations
- Readings are typed in manually
- No SMS, email, or push notifications
- Vegetables only
- No weather or online data
- Console app only, no GUI or database

## Future Improvements
- ESP32 sensor input
- More crops and planting-stage tracking
- Notification priority levels
- GUI and saved data

## Project Contributors
- PARAJAS, JOSEPH RAIN E.
- CORPUZ, EDGAR MATHEW H.
- ILAO, RENZO C.
