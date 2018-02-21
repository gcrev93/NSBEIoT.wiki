# Welcome!

Welcome to NSBE Nationals and thank you for coming to the Microsoft IoT Workshop.

## Overview

This workshop contains content for the Cloud City IoT Hack, an event that will provide you with a hands-on introduction to some of the very best features Microsoft Azure has to offer, including [IoT Hubs](https://azure.microsoft.com/services/iot-hub/), [Event Hubs](https://azure.microsoft.com/services/event-hubs/), [Azure Functions](https://azure.microsoft.com/services/functions/), [Stream Analytics](https://azure.microsoft.com/services/stream-analytics/), and [Cognitive Services](https://azure.microsoft.com/services/cognitive-services/). Three hands-on labs are located in different sections labeled on the right:


- Lab 1 - Attendees setup and program an [MXCHIP]([MXChip](https://microsoft.github.io/azure-iot-developer-kit/)) to see how data is collected from its different sensors.
- Lab 2 - Attendees create an Azure IoT Hub and program an MXCHIP to send accelerometer data to it.
 - Attendees create an Azure Event Hub and deploy . Then they connect a UWP client app to the Event Hub and use their MXChip to fly a simulated airplane.
-  Lab 3 - Attendees create an an Azure Function that transforms accelerometer data input to the IoT Hub into "flight data" denoting the disposition on an airplane and transmits it to an Azure Event Hub. They will also modify the app to transmit warning messages back to the MXChip when their aircraft are within two miles of another (The instructor creates a pair of Event Hubs and deploys a Stream Analytics job that analyzes all the air traffic in the room for aircraft that are within two miles of each another. He or she also deploys a UWP app that shows all the air traffic) 


