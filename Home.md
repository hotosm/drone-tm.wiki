# How to Test the Drone Tasking Manager with a DJI Mini 4 Pro
_**DroneTM is currently in alpha testing. It is NOT complete, NOT safe for unsupervised use, and can NOT necessarily be used in the way it will once completed (we estimate that the safe, working, public-facing version should be ready before February 2025).**_

The only drone currently supported by the DroneTM is the DJI Mini 4 Pro. Many other drones, including several DJI models other than the Mini 4 Pro, are compatible with commercially available flight planning applications such as Pix4D Capture, DroneDeploy, DroneLink, Litchi, and others. We intend to support other drones in the future, but for now the Mini 4 Pro offers the best combination of low cost, high image quality, light weight (important for safety and compliance with laws), so it is our main testing/development platform. If you have a DJI Mini 4 Pro and wish to test/try the DroneTM, please contact our team for support.


## User Manual  
**Version:** September 26, 2024

---

## Table of Contents

1. [Introduction](#introduction)
2. [System Modules](#system-modules)  
   2.1 [Home Page](#home-page)  
   2.2 [Sign In](#sign-in)  
   2.3 [Project Creator](#project-creator)  
   2.4 [Drone Operator](#drone-operator)  
   2.5 [User Profile](#user-profile)  
   2.6 [Replacing a Flight Plan in the Drone](#replacing-a-flight-plan-in-the-drone)

---

## Chapter 1: Introduction

### 1.1 Project Background

The **Drone Tasking Manager (DroneTM)** was developed to address the limited accessibility and management of aerial imagery in low-income and disaster-prone areas. By using affordable consumer-grade or DIY drones, **DroneTM** empowers local communities to capture high-quality aerial imagery, enabling timely data acquisition for various applications like crisis response, urban planning, and environmental monitoring. The platform reduces operational costs while providing up-to-date data, contributing to better decision-making and resource allocation.

### 1.2 System Overview

The **Drone Tasking Manager (DroneTM)** is a collaborative platform for coordinating drone operations. It allows project creators to define mapping areas and parameters (such as GSD, altitude, and image overlap) and assign tasks to drone operators. Drone operators can download flight plans, autonomously fly drones, and upload the imagery for processing. The system integrates real-time updates, safety protocols, and ensures smooth operations across different use cases.

---

## Chapter 2: System Modules

### Module 1: Home Page

- Visit the platform by navigating to [http://dronetm.org](http://dronetm.org).
- Access technical documents and guides via the "Documentation" button on the homepage.
![image](https://github.com/user-attachments/assets/56c1bf9f-07a0-42ac-80f4-4cda73625ed9)

### Module 2: Sign In

1. Click the **Sign In** button on the top-right of the homepage.
![image](https://github.com/user-attachments/assets/f1c36081-9ebf-4c59-b2bd-750f6d516723)

2. Choose between signing in as a **Project Creator** or **Drone Operator**.
![image](https://github.com/user-attachments/assets/18ec28b0-12f9-4938-a101-de3564e78a44)

#### Sign In Options:

- **New Users**: Use the **Google** sign-in option to log in with a Google account.
![image](https://github.com/user-attachments/assets/972199cf-3d86-48b4-a25d-5aadbbce128c)

- **Existing Users**: Enter your email and password or sign in with Google.
![image](https://github.com/user-attachments/assets/32a89670-b879-4fd8-b166-0f019b54beb8)

#### 2.1 Sign In as Project Creator

1. Select "I am a project creator."
![image](https://github.com/user-attachments/assets/0aed86a1-d053-4ff5-9b06-fdc9be0a4e44)

2. Update your details (first name, last name, etc.), and complete your organization details.
![image](https://github.com/user-attachments/assets/fc78c70f-2356-42bd-9d21-650196c3de0f)

3. Set your password and complete the profile setup.
![image](https://github.com/user-attachments/assets/437888c5-9ce6-4a2d-82d6-8c56fec7f462)

#### 2.2 Sign In as Drone Operator

1. Select "I am a drone operator."
![image](https://github.com/user-attachments/assets/cb405802-06c4-461f-b681-cab140de78ff)

2. Enter your basic information, such as name, experience, and license (if applicable).
![image](https://github.com/user-attachments/assets/9d76f2b4-a20c-44c1-aaec-9c86072c935b)

3. Set your password and complete the profile.

#### 2.3 How to Reset Your Password

- Click on **Forgot Your Password?** on the login page.
![image](https://github.com/user-attachments/assets/48feabc0-ffd8-42c5-9542-184aa234f0ac)

- Enter your email and receive a reset link.

---

### Module 3: Project Creator

As a Project Creator, your role is to manage drone survey projects, define areas for mapping, and ensure data quality.

#### 3.1 Projects Section

- View all projects in a grid format.
![image](https://github.com/user-attachments/assets/45853b72-4347-486a-8841-7abde34b21a9)

- Click **Add Project** to create a new project.
![image](https://github.com/user-attachments/assets/b60722ad-50d0-4535-823d-c69d9f699087)
![image](https://github.com/user-attachments/assets/077c6980-33c0-4527-86fa-bc0ad0e6b85b)

- Define the **Area of Interest (AOI) and No Fly Zones** using map drawing tools or upload files (e.g., GeoJSON).
![image](https://github.com/user-attachments/assets/e61b9872-b8e4-4e58-b7fd-33a610761774)
![image](https://github.com/user-attachments/assets/512c3449-81f5-4d0b-aed5-616021c4db37)
![image](https://github.com/user-attachments/assets/553e3a63-f927-4e9b-a58c-d8391cccb095)
![image](https://github.com/user-attachments/assets/b89d0c32-2bdb-45dc-963a-222577b83da0)


- Configure parameters like **GSD**, **altitude**, and image overlap.
![image](https://github.com/user-attachments/assets/5fce7604-e3a9-45ea-8c7e-42ceecc05d0c)
![image](https://github.com/user-attachments/assets/d9c81660-5c40-4625-9884-7e05c0a07db2)

- Choose final outputs (e.g., 2D Orthophoto, DTM, DSM).
![image](https://github.com/user-attachments/assets/fa11f060-a617-4198-b982-2423f54a5178)

- Turn on "Follow the terrain" option if your project area is at undulating terrain. You need to upload DEM data of Project Area to enable Follow the terrain.
![image](https://github.com/user-attachments/assets/81b531e8-6ace-408f-9d99-43edcb47b7e2)

- Split the project area into smaller tasks and set conditions for contributions.
![image](https://github.com/user-attachments/assets/850377ad-ce32-412f-bf62-fe84b4c25f7a)

- Define the conditions for contributions such as Instructions for Drone Operators, Deadline for Submission and Approval Required or not required.
![image](https://github.com/user-attachments/assets/42ceaee1-3cc1-4756-981f-16ee20b7f33e)

- Click on "Save" button to successfully create a project.
![image](https://github.com/user-attachments/assets/624dbff3-e0ab-4fe2-93b7-b9905f3a468c)

#### 3.2 Dashboard

- View project requests and approve/reject drone operator tasks.
![image](https://github.com/user-attachments/assets/3d6918b0-2e46-4a34-93aa-6259ac01f44c)
![image](https://github.com/user-attachments/assets/e2418597-d74e-4eab-be26-d0d45c3cb399)

- Monitor ongoing tasks, unflyable tasks and completed tasks.
![image](https://github.com/user-attachments/assets/13bfdd81-434e-4293-96d4-9041028a971b)
![image](https://github.com/user-attachments/assets/33b62954-5bcd-4b01-a340-006b7e813c86)
![image](https://github.com/user-attachments/assets/7c287315-b580-4ea0-8ccf-7d97cd7952e7)

---

### Module 4: Drone Operator

As a Drone Operator, you are responsible for executing drone surveys and uploading imagery.

#### 4.1 Projects

- Select an available project and lock tasks to reserve them for yourself.
![image](https://github.com/user-attachments/assets/f177f4b5-8d3f-42ce-a208-c3e97d949a35)
![image](https://github.com/user-attachments/assets/7cb79c51-aaef-4a86-866d-648fec3e9ee7)

- If Approval is required for Task locking, message appears saying "Task is Requested for mapping."
![image](https://github.com/user-attachments/assets/20bde821-bcf7-42c0-8136-1cb2a86b2dce)

- Download flight plans and operate the drone as per the task instructions.
![image](https://github.com/user-attachments/assets/dd941eb3-d731-4878-9397-bca53779ab1d)

- Upload captured images to the server for processing.
![image](https://github.com/user-attachments/assets/32918de9-9b9c-4dde-bc4b-cad772c6fc16)
![image](https://github.com/user-attachments/assets/91c0715a-9937-4e50-8822-8c5d397b25e6)

#### 4.2 Dashboard

- View ongoing tasks and check the status of completed tasks.
![image](https://github.com/user-attachments/assets/d0248480-93e1-44b8-bb8d-14b8aea2daa9)

- Update your profile information from the dashboard.
![image](https://github.com/user-attachments/assets/1bc57504-697b-41b6-ac30-19bee1224bab)

---

### Module 5: User Profile

- Access account settings and log out via the profile icon in the top-right corner.
![image](https://github.com/user-attachments/assets/cbc68e30-6f98-40e5-9bd0-cd6e1c90159a)

---

### Module 6: Replacing a Flight Plan in the Drone
#### 6.1 Navigate to the task you wish to fly and download the KMZ flight plan onto your computer.
- For added safety and learning, you can also download the GeoJSON flight plan if you wish to inspect the flight in QGIS or other GIS software.
![image](https://github.com/user-attachments/assets/dd941eb3-d731-4878-9397-bca53779ab1d)

#### 6.2 Drone Preparation and Uploading Flight Plan
This assumes your DJI Mini 4 Pro is already working; you've unboxed it, put a compatible SD card in it, gone through DJI's registration/account process, and flown the drone manually at least once (if you're not at this stage yet, or if you can't yet do a basic manual flight, _please stop now and get some help or training in basic drone operations_, the DroneTM is not a tool for beginners.

#### 6.3 Create a waypoint file on the drone
- While flying the drone, enter Waypoint mode.
- Record at least one waypoint before landing.
- Land the drone, and open the loading screen for the waypoint mode. Ensure that there is at least one waypoint mission visible and loadable.

#### 6.4 Upload the flight plan onto the drone using a USB cable from your computer
Using a USB cable from your computer to the RC2 controller (or the Android phone connected to the RC-N2 controller). Make sure the controller is ON, and it should pop up as a USB device in the file manager of your computer.

Navigate to the directory ```/android/data/dji.go.v5/files/waypoints/```, where you'll see a folder with a complicated alphanumeric name. 
![image](https://github.com/user-attachments/assets/80ad51d3-0398-49f0-a5e5-7a948735c151)

Inside this folder you'll find a KMZ file, with the same type of complicated alphanumeric name. _Delete the KMZ file_, and replace it with the flight plan from the DroneTM. Rename the flight plan from the DroneTM with the same name as the deleted file.

I find it easiest to do this in the following order:
1. Copy/paste the flight plan from the Drone Tasking Manager (`flight_plan.kmz`) into the folder, next to the KMZ file already present.
2. Right-click on the original KMZ file, choose "Rename" and copy the name (the long alphanumeric string) using Control-C. 
3. Delete the original KMZ file.
4. Right click on the new file (which should still be named `flight_plan.kmz`) and choose "Rename." Paste the name you copied in step 2 using Control-V. 
5. The flight plan should now have replaced the original waypoint KMZ file, sitting in the same place with the same filename; only the contents (in this case, the flight plan) are different.

![image](https://github.com/user-attachments/assets/78f84155-f10c-49aa-ac8e-97e1ef55d5bb)

_Reminder: this process is a temporary workaround and will be replaced with an automated file replacement in the production version of DroneTM!_

#### 6.5 Executing the Flight Plan
##### 6.5.1 Prep the drone
- Move to as near to the center of the flight plan as you can.
- Turn on the drone and controller as usual. Wait for the drone to get a GPS position.
- Set the photo mode to timed, 2s.
- Enter waypoint mode. Hit the load button, and select the flight plan. It should load up on the controller screen, with waypoints visible around your location.
- Hit "Next"
- If there aren't any warnings, push "Fly." The drone should take off and head toward the first waypoint.

##### 6.5.2 For wayline flights
- When the drone approaches the first waypoint of the flight plan, press the "take photo" button on the front right shoulder of the controller. The camera should visibly start snapping photos every 2 seconds, and the controller should make a photo shutter sound every two seconds (at least a first, sometimes it slows down or stops as the connection between the drone and the controller gets weaker with distance and obstacles).

##### 6.5.3 For waypoint flights
- Don't press the "take photo button
#### 6.6 Stay safe in flight
- Keep an eye on the camera and map view. If possible (strongly, strongly recommended) have another person with you to keep the drone itself in sight at all times (this can be difficult; once you lose sight of the drone it can be tricky to find it in the sky again). 
- _If the drone seems to be going further than the edge of the flight plan, or if it seems to be coming near obstacles, or there's any other danger, abort the flight by pressing the "Return to Home" button on the controller._
- The drone should land quite precisely on the location it took off from. If not, or if that location is no longer safe, wait until you can see the drone very clearly, and move the control sticks to take manual control. Land in a safe place.
#### 6.7 Process the imagery
- Remove the SD card from the drone and put it into a card reader to access it from your computer
- Transfer the photos onto your computer
  - (ADVANCED) You may need to remove some of the photos which aren't part of the flight plan (in case of wayline flights)
- Upload them for processing (ADD INSTRUCTIONS)

### Appendix: Glossary

- **AOI**: Area of Interest, the geographic region to be mapped.
- **GSD**: Ground Sampling Distance, the distance between pixel centers on the ground in a digital photo.
- **DTM**: Digital Terrain Model, representing the bare ground surface.
- **DSM**: Digital Surface Model, representing surface features like trees and buildings.

---

## End of User Manual



