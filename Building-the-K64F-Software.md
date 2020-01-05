## Setup

To begin, review the following to familiarize yourself with the K64F
* https://github.com/djaenicke/robo_car/wiki/K64F-Software

1. Clone the robo_car repository 
2. Install MCUXpresso v11.1.x or later
3. Download the robo_car SDK for your OS
4. Create an MCUXpresso workspace
5. Import the robo_car MCUXpresso IDE C/C++ project (details below)
6. Install the SDK (details below)

### Importing the robo_car MCUXpresso IDE C/C++ project
* Open MCUXpresso and use the workspace created in step 4 above
* Go to the "Project" pane on the left side of the screen and click "import projects..."
* Expand the "General" folder, select "Existing Projects into the Workspace", and click "Next >"
* Choose the "Select root directory:" radio button and click "Browse".
* Navigate to your robo_car local copy, select the car_controller directory, and click "Open".
* At this point, you should now see a project inside the "Projects" box
* Click "Finish" on the bottom right

### Installing the SDK
* Open MCUXpresso and use the workspace created in step 4 above
* Locate the "Installed SDKs" tab in the pane at the bottom of the MCUXpresso IDE
* Right click and select "Import archive..."
* Navigate to the robo_car SDK zip package that was downloaded in step 3.

## Building
After the setup is complete, you should be able to choose either the debug or release build configuration and build the software.

