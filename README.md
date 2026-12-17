🚀 3D-AR — Interactive 3D Augmented Reality

An Android-Based Augmented Reality Application for Interactive 3D Object Visualization

!3D-AR Banner

<p align="center">
<img src="https://img.shields.io/badge/Platform-Android-3DDC84?logo=android&logoColor=white" />
<img src="https://img.shields.io/badge/3D%20Modeling-Blender-orange?logo=blender&logoColor=white" />
<img src="https://img.shields.io/badge/Technology-Augmented%20Reality-blue" />
<img src="https://img.shields.io/badge/Project-Experimental-purple" />
<img src="https://img.shields.io/badge/Status-Development-yellow" />
</p>

📑 Table of Contents
Overview
Project Background
Project Objectives
Key Features
AR Technology
System Architecture
Technology Stack
3D Modeling Workflow
Project Structure
System Requirements
Installation
Application Workflow
Feature Implementation
3D Asset Guidelines
Build and Deployment
Testing and Evaluation
Troubleshooting
Development Roadmap
Future Development
Contributing
License
Author
📌 Overview

3D-AR is an experimental Augmented Reality project designed to explore the integration of three-dimensional (3D) modeling and interactive AR technology on Android devices.

The project focuses on presenting digital 3D objects in real-world environments through a smartphone camera. Users can discover, select, place, move, rotate, scale, and explore virtual objects in an interactive AR environment.

The 3D assets are created and prepared using Blender before being integrated into the Android application.

The application explores two major approaches to Augmented Reality:

Marker-Based AR: Uses QR codes or visual markers as references to identify and display specific 3D objects.
Markerless AR: Uses environmental understanding and plane detection to place virtual objects directly onto detected surfaces.

By combining these approaches, the project provides an experimental platform for understanding different AR interaction techniques and 3D visualization workflows.

Project Information
Category	Details
Project Name	3D-AR
Project Type	Augmented Reality
Platform	Android
Main Purpose	AR Technology Experimentation
3D Modeling Software	Blender
3D Asset Format	FBX / GLB / glTF
AR Approach	Marker-Based and Markerless
Interaction	Touch-Based Interaction
Target Device	AR-Compatible Android Smartphone
Development Status	Experimental
🎯 Project Background

Three-dimensional visualization has become an important part of modern digital applications. However, conventional visualization methods generally display virtual objects inside a screen-based environment.

Augmented Reality introduces a different approach by combining digital content with the physical environment.

Through AR technology, users can observe virtual 3D objects as if they were part of the real world.

This project explores how Blender-created 3D models can be integrated into an Android-based AR application to provide a more interactive visualization experience.

The project also explores different object recognition and placement methods, including marker-based recognition and markerless surface detection.

The experimental implementation focuses on understanding:

How 3D models are created and optimized.
How digital objects are imported into an AR application.
How virtual objects are positioned in real-world environments.
How users interact with virtual 3D objects.
How QR codes and visual markers can trigger AR content.
How animations and object information can improve the visualization experience.
🎯 Project Objectives

The primary objectives of this project are:

Explore the implementation of Augmented Reality technology on Android devices.
Integrate Blender-created 3D models into an AR application.
Implement marker-based and markerless AR approaches.
Detect horizontal or vertical surfaces using plane detection.
Enable interactive placement of 3D objects.
Implement object movement, rotation, and scaling.
Provide information about displayed 3D objects.
Support multiple 3D objects within the AR environment.
Integrate animations into virtual 3D models.
Explore QR code and visual marker recognition as AR triggers.
Evaluate the performance and usability of mobile AR applications.
✨ Key Features
1. Plane Detection

Detect real-world surfaces through the smartphone camera.

The system analyzes environmental information to identify suitable surfaces for virtual object placement.

Supported detection may include:

Horizontal surfaces, such as floors and tables.
Vertical surfaces, such as walls, depending on device and framework support.
2. 3D Object Placement

Place virtual 3D objects into the real-world environment.

Users can select a detected surface and position a virtual object at the desired location.

3. Object Rotation

Rotate displayed 3D objects to explore their appearance from different angles.

Rotation can be implemented through touch gestures or dedicated interface controls.

4. Object Scaling

Adjust the size of virtual objects using pinch gestures or scaling controls.

This functionality allows users to examine objects at different visualization scales.

5. Object Information

Display additional information about each 3D object.

Example information:

Object name.
Object description.
Category.
Dimensions.
Technical specifications.
Additional metadata.
6. Multiple 3D Object Selection

Provide multiple 3D objects that users can select and display in the AR environment.

The application can organize objects into categories or a selectable asset library.

7. 3D Animation

Display animated 3D models within the AR environment.

Animations may include:

Object movement.
Rotation animations.
Character animations.
Mechanical animations.
Interactive animation sequences.
8. QR Code / Marker Scanning

Scan QR codes or visual markers using the smartphone camera.

The recognized marker can be associated with specific 3D content or an object identifier.

For QR-based workflows, the application can use the decoded content to retrieve the corresponding 3D object.

For image-marker workflows, the AR tracking system can recognize a reference image and attach the corresponding virtual object to it.

9. Object Movement

Move virtual objects to different positions within the AR environment.

The movement system can support touch-based repositioning and placement on detected surfaces.

🧠 AR Technology

This project explores two different Augmented Reality approaches.

A. Marker-Based Augmented Reality

Marker-Based AR uses a predefined visual reference to identify and display digital content.

The marker can be a printed image, image target, or QR code.

General workflow:

Activate the smartphone camera.
Scan a marker or QR code.
Process the captured image.
Identify the marker or decode QR content.
Retrieve the associated 3D model.
Display the virtual object according to the configured AR tracking method.

Example applications:

Displaying a 3D object based on a scanned image.
Showing product information through a QR code.
Triggering specific 3D animations.
Displaying different 3D models based on marker identification.

Important distinction: A QR code provides encoded information, while an image marker can serve as a visual tracking target. QR recognition alone does not automatically provide stable 6DoF AR tracking.

B. Markerless Augmented Reality

Markerless AR allows virtual objects to be placed without requiring a predefined physical marker.

The system uses environmental understanding and device tracking to determine the position of virtual objects.

General workflow:

Activate the smartphone camera.
Initialize the AR session.
Analyze the surrounding environment.
Detect available surfaces.
Display a placement indicator.
Allow the user to select a position.
Place the virtual 3D object.

Markerless AR is useful for interactive object visualization in everyday environments.

Comparison
Aspect	Marker-Based AR	Markerless AR
Reference	Visual marker or image	Real-world environment
QR Scanning	Supported through QR decoding	Not required
Plane Detection	Not inherently required	Commonly used
Object Position	Marker tracking pose or associated placement	Detected surface and AR tracking
Environment	Requires recognizable reference	Requires suitable environmental features
Main Purpose	Reference-based visualization	Free placement in real environments
🏗️ System Architecture

The application is organized into several logical components.

1. User Interface Layer

Responsible for application interaction.

Components:

Main Menu.
AR Camera Screen.
Object Selection Menu.
Object Information Panel.
Animation Controls.
Object Manipulation Controls.
2. AR Processing Layer

Responsible for AR initialization and environmental understanding.

Components:

Camera Controller.
AR Session Manager.
Plane Detection Manager.
Raycast Manager.
Tracking Manager.
Anchor Manager.
3. Marker Recognition Layer

Responsible for identifying QR codes and image markers.

Components:

QR Scanner.
Image Recognition.
Marker Identification.
Object Mapping.
Content Retrieval.
4. 3D Object Management Layer

Responsible for managing virtual objects.

Components:

Model Loader.
Object Placement Controller.
Object Selection Manager.
Object Movement Controller.
Object Rotation Controller.
Object Scaling Controller.
Animation Controller.
5. 3D Asset Layer

Responsible for storing 3D resources.

Components:

3D Models.
Materials.
Textures.
Animations.
Object Metadata.
Architecture Diagram
mermaid
flowchart TD
    A[Android Application] --> B[User Interface]
    A --> C[AR Processing Layer]
    A --> D[Marker Recognition Layer]

    C --> E[AR Session]
    C --> F[Plane Detection]
    C --> G[Raycasting and Anchors]

    D --> H[QR Scanner]
    D --> I[Image Marker Recognition]

    B --> J[Object Selection]
    J --> K[3D Object Manager]

    H --> K
    I --> K
    G --> K

    K --> L[3D Model]
    L --> M[Movement]
    L --> N[Rotation]
    L --> O[Scaling]
    L --> P[Animation]
    L --> Q[Object Information]

🛠️ Technology Stack
Primary Tools
Technology	Function
Blender	3D modeling and animation
Android	Target application platform
AR Framework	AR session, tracking, and object placement
QR / Marker Recognition Library	Marker identification
3D Asset Pipeline	Model export and integration
Git	Version control
GitHub	Repository management
Blender

Blender is the primary tool for creating and preparing 3D assets.

Its responsibilities include:

3D object modeling.
Mesh editing.
UV mapping.
Material creation.
Texture preparation.
Rigging.
Animation.
Model export.

Official Website: https://www.blender.org/

AR Runtime

An Android AR runtime is required to access the device camera, perform tracking, detect surfaces, and position virtual objects.

Possible technologies include:

Google ARCore.
Unity AR Foundation with the ARCore provider.
Native Android ARCore development.
Other compatible AR frameworks.

Official Documentation:

https://developers.google.com/ar

QR and Marker Recognition

QR code scanning and visual marker tracking can be implemented using different recognition libraries.

Possible tools include:

Google ML Kit Barcode Scanning.
ZXing.
ARCore Augmented Images.
Vuforia Image Targets.

Documentation:

https://developers.google.com/ml-kit/vision/barcode-scanning
https://github.com/zxing/zxing
https://developers.google.com/ar/develop/java/augmented-images

The actual framework should be selected according to the implementation requirements.

🎨 3D Modeling Workflow

Blender is used as the primary environment for preparing 3D models before they are integrated into the Android AR application.

Step 1: Create 3D Model

Create the desired object using Blender modeling tools.

Step 2: Mesh Optimization

Optimize the model by reducing unnecessary geometry and maintaining an appropriate polygon count.

Step 3: Material and Texture

Create materials and assign textures to the model.

Step 4: UV Mapping

Prepare UV coordinates to ensure that textures are displayed correctly.

Step 5: Rigging and Animation

For animated objects, create the necessary armatures, bones, and animation actions.

Step 6: Apply Transformations

Ensure that the model has the correct scale, rotation, and origin.

Step 7: Export Model

Export the model into a compatible format.

Recommended formats:

Format	Usage
GLB	3D model with embedded assets where supported
glTF	Standardized 3D asset exchange
FBX	Model, animation, and skeleton interchange
OBJ	Static geometry
Modeling Pipeline
mermaid
flowchart TD
    A[Blender Modeling] --> B[Mesh Optimization]
    B --> C[Material and Texture]
    C --> D[UV Mapping]
    D --> E{Animated Model?}
    E -->|Yes| F[Rigging and Animation]
    E -->|No| G[Prepare Static Model]
    F --> H[Export 3D Asset]
    G --> H
    H --> I[Import into AR Application]
    I --> J[Render on Android]

📂 Project Structure

Recommended repository structure:

text
3D-AR/
│
├── assets/
│   ├── models/
│   │   ├── objects/
│   │   ├── characters/
│   │   └── environment/
│   │
│   ├── textures/
│   ├── materials/
│   ├── animations/
│   └── markers/
│
├── blender/
│   ├── projects/
│   ├── exports/
│   └── references/
│
├── android/
│   ├── app/
│   └── README.md
│
├── docs/
│   ├── architecture/
│   ├── workflows/
│   └── technical-documentation/
│
├── screenshots/
│   ├── main-menu.png
│   ├── plane-detection.png
│   ├── object-placement.png
│   ├── object-interaction.png
│   └── marker-scanning.png
│
├── markers/
│   ├── qr-codes/
│   └── image-targets/
│
├── .gitignore
├── LICENSE
└── README.md


This structure is a recommendation for organizing the project. Actual directories may differ depending on the selected AR development framework.

💻 System Requirements
Development Environment
Component	Recommendation
Operating System	Windows / Linux / macOS
3D Software	Blender
Target Platform	Android
AR Runtime	Compatible Android AR framework
Version Control	Git
IDE	Android Studio or compatible IDE
RAM	8 GB or more recommended
Storage	Sufficient space for models, textures, and SDKs
Android Device Requirements
ARCore-compatible Android device when using ARCore.
Functional smartphone camera.
Camera permission.
Supported Android operating system.
Sufficient CPU and GPU performance.
Adequate memory for 3D rendering.

Device compatibility:

https://developers.google.com/ar/devices

🚀 Installation
1. Clone Repository
bash
git clone https://github.com/your-username/3D-AR.git

2. Navigate to Directory
bash
cd 3D-AR

3. Prepare Blender Assets
Open Blender.
Open the project file inside the blender/projects/ directory.
Review the 3D models.
Optimize geometry and materials.
Export models into the required format.
Place exported assets inside the appropriate asset directory.
4. Prepare Android Development Environment

Install and configure the required Android development tools.

Depending on the selected AR framework, the environment may require:

Android SDK.
Android SDK Platform Tools.
Android Studio.
ARCore SDK or compatible AR framework.
Required Gradle dependencies.
Compatible 3D rendering library.
5. Configure AR Runtime

Ensure that the AR framework supports:

Camera access.
Motion tracking.
Plane detection.
Hit testing or raycasting.
Anchor management.
3D rendering.
6. Open Android Project

Open the Android project using its compatible development environment.

Resolve dependencies and ensure that the project builds successfully before deploying it to a device.

📱 Application Workflow

The general application workflow consists of the following stages:

Main Application Flow
User launches the application.
Application initializes the AR runtime.
Camera permission is requested.
Camera feed becomes available.
User selects an AR mode.
User scans a QR code or image marker, or scans the environment.
The system identifies the reference or detects a suitable surface.
The corresponding 3D object becomes available.
User places or views the object.
User interacts with the 3D model.
Additional object information or animations can be displayed.
Application Flow Diagram
mermaid
flowchart TD
    A([Start]) --> B[Launch Android Application]
    B --> C[Request Camera Permission]
    C --> D[Initialize AR Runtime]
    D --> E{Select AR Mode}

    E -->|Marker-Based| F[Scan QR or Image Marker]
    E -->|Markerless| G[Scan Environment]

    F --> H[Identify Marker]
    H --> I[Load Associated 3D Object]

    G --> J[Detect Surface]
    J --> K[Display Placement Indicator]
    K --> L[Select Surface]
    L --> M[Place 3D Object]

    I --> N[Display 3D Content]
    M --> N

    N --> O[Object Interaction]
    O --> P[Information and Animation]
    P --> Q([End])

🧩 Feature Implementation
1. Plane Detection

Plane detection identifies surfaces within the physical environment.

The AR runtime processes camera and sensor information to determine suitable surface locations.

Expected behavior:

Detect available surfaces.
Display a visual indicator.
Identify a valid placement position.
Allow the user to select a surface.
2. 3D Object Placement

Object placement uses a detected position to instantiate a virtual model.

General implementation:

Detect user input.
Perform a raycast against detected surfaces.
Obtain the hit position and orientation.
Create an object instance.
Attach or associate the object with an AR anchor when appropriate.
3. Object Rotation

Object rotation modifies the object's orientation.

Possible controls:

Horizontal swipe.
Rotation buttons.
Touch gestures.
4. Object Scaling

Scaling modifies the object's local scale.

The system should apply reasonable minimum and maximum values to prevent objects from becoming excessively small or large.

5. Object Movement

Object movement allows virtual objects to be repositioned.

Possible interactions:

Tap to select.
Drag to move.
Raycast against detected surfaces.
Update the object's position.
Maintain appropriate tracking and anchoring behavior.
6. Object Information

Each object can be associated with metadata.

Example:

json
{
  "id": "object_001",
  "name": "3D Model Example",
  "category": "Experimental Object",
  "description": "A sample 3D model displayed in an AR environment.",
  "model": "models/object_001.glb",
  "animation": "idle",
  "scale": 1.0
}


The application can use this information to display object details in a dedicated information panel.

7. Multiple Object Selection

The application can maintain a catalog of available 3D models.

Users can select different objects without restarting the AR session.

Each object should have a unique identifier and corresponding asset reference.

8. 3D Animation

Animated models can be created in Blender and exported with their animation data.

The application can support:

Default animation.
Play animation.
Pause animation.
Stop animation.
Switch animation sequence.

The selected runtime must support the imported animation format.

9. QR Code / Marker Scanning

QR scanning and image-marker recognition are separate recognition processes.

QR Code:

Decode the QR content.
Validate the decoded identifier.
Retrieve the associated model.
Display the corresponding AR content.

Image Marker:

Register a reference image.
Detect the image through the camera.
Obtain the marker pose.
Display the associated 3D model.
📦 3D Asset Guidelines

3D assets should be optimized for mobile AR applications.

Recommended Practices
Use optimized polygon counts.
Apply correct model transformations.
Maintain consistent object scale.
Use efficient materials.
Compress textures appropriately.
Avoid unnecessary geometry.
Optimize animation complexity.
Test exported models before integration.
Recommended Export Settings

The exact settings depend on the target rendering engine.

General considerations:

Parameter	Recommendation
Model Format	GLB, glTF, or FBX
Geometry	Optimized mesh
Texture	Compressed where appropriate
Materials	Compatible PBR materials
Animation	Export required animation clips
Scale	Consistent measurement units
Origin	Appropriate pivot point
📲 Build and Deployment
Android Deployment

The application can be built and deployed to an Android device through the selected development environment.

General steps:

Verify that all required assets are included.
Configure the Android package identifier.
Configure minimum Android requirements.
Enable the necessary AR framework.
Configure camera permissions.
Select the appropriate build architecture.
Build the APK or Android App Bundle.
Install the application on a supported Android device.
Test all AR functionality.
Build Output
text
build/
├── 3D-AR.apk
└── 3D-AR.aab


APK is suitable for direct device testing, while AAB is commonly used for Google Play distribution.

🧪 Testing and Evaluation

Testing is necessary to evaluate the functionality and stability of the application.

Functional Testing
No.	Test Scenario	Expected Result
1	Launch application	Application starts successfully
2	Camera permission	Camera access is granted
3	Initialize AR	AR session starts
4	Plane detection	Supported surfaces are identified
5	Object placement	3D object appears at selected position
6	Object rotation	Object rotates correctly
7	Object scaling	Object size changes correctly
8	Object movement	Object can be repositioned
9	Object information	Correct information is displayed
10	Object selection	Different models can be selected
11	Animation	Animation plays correctly
12	QR scanning	QR content is decoded
13	Marker recognition	Registered marker is recognized
Performance Evaluation

The following parameters can be evaluated:

Frame rate (FPS).
Application loading time.
Memory consumption.
Battery consumption.
3D rendering performance.
Tracking stability.
Object placement accuracy.
Recognition reliability.
Environmental Testing

Test the application under different environmental conditions:

Bright lighting.
Low lighting.
Different surface textures.
Indoor environments.
Outdoor environments.
Different camera distances.
🔧 Troubleshooting
Camera Cannot Be Accessed

Possible causes:

Camera permission is denied.
Camera is being used by another application.
Camera initialization fails.

Solution:

Enable camera permission.
Close other applications using the camera.
Restart the AR session.
Plane Detection Does Not Work

Possible causes:

Unsupported device.
Poor lighting.
Insufficient environmental features.
AR configuration issues.

Solution:

Verify device compatibility.
Use a well-lit environment.
Scan textured surfaces.
Check AR framework configuration.
QR Code Cannot Be Scanned

Possible causes:

QR code is damaged.
Camera focus is insufficient.
QR code is too small.
Recognition library is not configured correctly.

Solution:

Use a clear QR code.
Improve lighting.
Adjust scanning distance.
Verify the scanner configuration.
3D Model Does Not Appear

Possible causes:

Incorrect asset path.
Unsupported model format.
Invalid material configuration.
Incorrect object scale.
Loading error.

Solution:

Verify the asset reference.
Check model compatibility.
Inspect model transformations.
Review application logs.
Animation Does Not Play

Possible causes:

Animation was not exported.
Skeleton configuration is incorrect.
Animation clips are missing.
Runtime does not support the imported animation data.

Solution:

Verify Blender export settings.
Inspect the exported animation.
Test the model in the target runtime.
🗺️ Development Roadmap

The following roadmap describes the planned experimental development stages.

Initial project concept.
Define Blender-based 3D asset workflow.
Define Android AR implementation approach.
Integrate 3D models into the AR application.
Implement AR camera initialization.
Implement plane detection.
Implement 3D object placement.
Implement object rotation.
Implement object scaling.
Implement object movement.
Implement object selection.
Implement object information.
Integrate 3D animations.
Implement QR code scanning.
Implement image marker recognition.
Perform functional testing.
Perform performance optimization.
Final Android deployment.
🔮 Future Development

Possible improvements for future versions include:

Additional 3D model collections.
Improved object interaction.
More advanced AR tracking.
Multiple simultaneous AR objects.
Improved animation controls.
Dynamic 3D asset loading.
Object metadata management.
Better user interface and user experience.
Performance optimization for lower-end Android devices.
Support for additional AR interaction techniques.
🤝 Contributing

Contributions, suggestions, and improvements are welcome.

To contribute:

Fork this repository.
Create a new branch.
bash
git checkout -b feature/new-feature

Implement your changes.
Commit your changes.
bash
git commit -m "Add new AR feature"

Push your branch.
bash
git push origin feature/new-feature

Submit a Pull Request.
📄 License

This project is intended for experimental and educational purposes.

The licensing terms should be specified in the LICENSE file.

Third-party libraries, 3D models, textures, and other external assets remain subject to their respective licenses.

👨‍💻 Author

Your Name

Project: 3D-AR — Interactive 3D Augmented Reality

GitHub: https://github.com/your-username
Repository: https://github.com/your-username/3D-AR
🙏 Acknowledgements

Special thanks to the developers and communities behind the technologies explored in this project:

Blender Foundation.
Google ARCore.
Android Developer Community.
Open-source AR developers.
3D modeling and computer graphics communities.

<p align="center">
<strong>3D-AR — Exploring the Interaction Between 3D Models and the Real World.</strong>
<br/>
Built for experimentation, learning, and innovation in Augmented Reality.
</p>
