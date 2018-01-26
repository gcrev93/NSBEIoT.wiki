# Welcome!

Welcome to NSBE Nationals and thank you for coming to the Microsoft IoT Workshop.

## Overview

This workshop contains content for the Cloud City IoT Hack, an event that will provide you with a hands-on introduction to some of the very best features Microsoft Azure has to offer, including [IoT Hubs](https://azure.microsoft.com/services/iot-hub/), [Event Hubs](https://azure.microsoft.com/services/event-hubs/), [Azure Functions](https://azure.microsoft.com/services/functions/), [Stream Analytics](https://azure.microsoft.com/services/stream-analytics/), and [Cognitive Services](https://azure.microsoft.com/services/cognitive-services/). Three hands-on labs are located in different sections labeled on the right:


- Lab 1 - Attendees setup and program an [MXCHIP]([MXChip](https://microsoft.github.io/azure-iot-developer-kit/)) to see how data is collected from its different sensors.
- Lab 2 - Attendees create an Azure IoT Hub and program an MXCHIP to send accelerometer data to it.
 - Attendees create an Azure Event Hub and deploy . Then they connect a UWP client app to the Event Hub and use their MXChip to fly a simulated airplane.
-  Lab 3 - Attendees create an an Azure Function that transforms accelerometer data input to the IoT Hub into "flight data" denoting the disposition on an airplane and transmits it to an Azure Event Hub. They will also modify the app to transmit warning messages back to the MXChip when their aircraft are within two miles of another (The instructor creates a pair of Event Hubs and deploys a Stream Analytics job that analyzes all the air traffic in the room for aircraft that are within two miles of each another. He or she also deploys a UWP app that shows all the air traffic) 


## For Pamela:

**What is different from Cloud Hacks IoT?:**
- Students will not rely on VS Code/Visual Studio but rather edit & deploy all code from the Arduino IDE, command line and the Azure portal.
- Students will also not be deploying their own UWP app. This helps eliminate students with a MAC feeling as though they cant fully finish the workshop
- All code (aside from the Arduino sketches) will be written in JavaScript (Node to be exact). Not all students attending this workshop will be CS students or even extremely skilled in coding. JavaScript is an easy language to get into if you are a beginner to developing
- We did not want to make this workshop as Window focused as it was before. We wanted everyone with diff machines to be able to run this workshop

**How will the workshop run?**
- I want students to be able to pick between running through this tutorial on their own or someone on the team also demoing for first timers
- I would like a team of us, so some of us can help students with questions, downloads and overall understanding the content at hand
- Students will also works in groups of 2-3!

**What will students get out of this workshop?:**
- Students should walk away with more knowledge on what IoT is and how the Azure is implementing IoT solutions
- Students should also walk away with the knowledge of Azure functions, how they work and different applications they can be used fr
- Students will also walk away with a cool piece of hardware created by US for their learning purposes

**What is our win?:**
- Most importantly getting students on our platform! Many students graduate with only one or two technologies taught to them. More exposure to students means a more Microsoft friendly audience

**Information still needed:**
- How many students can fit into the room?
- Will we need to implement our own internet source for the MXChips to function properly?



