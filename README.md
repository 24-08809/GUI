# SK Automated Appointment and Management System — Java GUI

A desktop GUI classroom prototype built with Java Swing.

## Requirements
- JDK 17 or later
- Windows, macOS, or Linux desktop environment

## Run in VS Code (Windows PowerShell)
1. Extract this ZIP.
2. In VS Code, choose **File → Open Folder** and select the folder containing `src`, `README.md`, and `UML.txt`.
3. Open **Terminal → New Terminal**.
4. Run these commands one at a time:

```powershell
cd src
javac *.java
java Main
```

A desktop application window should open. If `cd src` fails, run `dir` and check that the terminal is in the project root folder.

## Included screens
- Role selection / welcome screen
- Resident: appointment booking, own appointment list, services and announcements
- SK Official: appointment list and status updates, service management, announcements, resident list
- Staff: appointment viewing and resident list

## OOP concepts
- Abstraction: `User` is an abstract class.
- Inheritance: `Resident`, `SKOfficial`, and `SKStaff` extend `User`.
- Polymorphism: each subclass implements `getRole()`.
- Encapsulation: fields are private and accessed through methods.
- Exception handling: appointment date parsing and validation are handled in the GUI.

## Important limitations
This is a classroom prototype. The role selector is not secure authentication. Data is stored in memory and will reset when the app closes. The resident list is derived from submitted appointments. It does not use a shared online database or synchronize across devices.
