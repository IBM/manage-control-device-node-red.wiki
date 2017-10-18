## Short Name
Manage and control IoT device and its data using Node-Red.

## Short Description
Learn how to build an application using Node-Red that manages and monitor changes with a device leveraging the IoT platform

## Offering Type
* Emerging Technologies

## Introduction
This application will create a simulated motor and use the Watson IoT Platform to monitor changes in the system such as stopping or starting or increasing speed. Use the IoT Platform dashboard as a way to to do continuous monitoring and streaming of data.

## Authors
* [Hovig Ohannessian](https://github.com/hovig)

## Code

* [https://github.com/IBM/manage-control-device-node-red](https://github.com/IBM/manage-control-device-node-red)
- Please let us know what you think about this project. Comment on it, [open issues](https://github.com/IBM/manage-control-device-node-red/issues) and/or give us suggestions or reach us out.

## Demo
* Live demo - [https://simulate-iot.mybluemix.net/motor](https://simulate-iot.mybluemix.net/motor)

## Video
* Watch video - [https://youtu.be/TufD9akAaXY](https://youtu.be/TufD9akAaXY)

## Overview
Whether for an industrial or high tech or for a startup companies usually they start with a proof-of-concept applications similar to [manage-control-device-node-red](https://github.com/IBM/manage-control-device-node-red) repo. 

Any device can be used with the node-red web page app and visualize the incoming data. This journey takes you step-by-step, through the process of connecting devices to Watson IoT Platform and will show how to simulate a motor device.

> Try to pick a real device of your choice to connect to the app from sensor, gateway, microcontroller, etc.

The data will be sent to the platform. You can check the chart to see the real-time streaming and you can take that data to do some analytics sampling to see the device performance for maintenance or for anything.

## Flow
![Architecture design flow](https://github.com/hovig/simulate-iot/blob/master/images/steps-architecture.png) 

## Architecture
**_IMPORTANT_: For more detailed step-by-step instructions, please make sure you visit the README.md page on the [Github repo](https://github.com/IBM/manage-control-device-node-red/blob/master/README.md).**

1. To create and deploy this Node-Red IoT simulation app, click on the Deploy to Bluemix button  ![deploy-btn](https://github.com/IBM/manage-control-device-node-red/blob/master/images/deploy-btn.PNG) or using Cloud Foundry CLI in a terminal

2. After the deploy, open the simulate-iot app url and copy/paste the [json flow](https://github.com/IBM/manage-control-device-node-red/blob/master/flow/flow.json) in the app editor at https://YOUR_APP_NAME.mybluemix.net/red (i.e. https://simulate-iot.mybluemix.net/red)

3. Save device data by using the Watson IoT Platform dashboards and Cloudant

4. Inject IoT data into the IoT Platform

5. Monitor and visualize device data by using the Watson IoT Platform dashboards

> Make sure you can see the Internet of Things Platform and Cloudant services available in your Bluemix: Dashboard -> Connections

**Included components**

* [IBM Bluemix](https://bluemix.net)
* [Internet of Things Platform](https://internetofthings.ibmcloud.com/#/)
* [Cloudant DB](https://www.ibm.com/analytics/us/en/technology/cloud-data-services/cloudant/)

**Featured technologies**
* IoT
* Node-Red
* Javascript
* HTML
* CSS

## Blog post 
Watson IoT Platform provides powerful application access to IoT devices and collecting data to help you rapidly compose analytics applications, visualization dashboards, and mobile IoT apps. 

We will access Bluemix and start a Internet of Things Platform runtime. This service is a package that includes Node-Red ran as Node.js, Cloudant and IoT platform. If you already have a service instance running, you can make sure that you use the correct service name and Bluemix space when you proceed through the guides. Or simply you can click on the deploy button in the repo to automatically create the instance with all services for you. You may copy/paste the [Node-Red workflow](https://raw.githubusercontent.com/IBM/manage-control-device-node-red/master/flow/flow.json) in the editor.

Our Node-Red application uses an UI and also it uses an emulator that represents an actual device. This emulator will communicate (MQTT messaging) with Internet of things service the same way an actual device will do. It's a motor in our example. You can start and stop the motor and adjust the speed from the UI. 

In an actual device the device ID is usually the MAC address of the device. In the emulator, you are
using a hypothetical MAC address motor1. You may use a different device ID or Type.

In Node-Red, double-click the ibmiot input node in the work area. Change the values of the form to the following:
* Authentication : Bluemix Service
* Input Type : Device Event
* Device Type : All
* Device Id : All
* Event : eventData
* Format : json
* Name : <no need to update this>

If you double-click the ibmiot output node in the work area. Change the values of the form to the following:
* Authentication : Bluemix Service
* Output Type : Device Event
* Device Type : simulate-iot
* Device Id : xxx
* Event Type : eventData
* Format : json
* Data : {}
* Name : <no need to update this> 

Under the hood of Node-Red, our publishing topic is `"iot-2/evt/eventData/fmt/json"` and subscribing topic is `"iot-2/evt/+/fmt/json"`. You can launch the IoT platform dashboard and monitor the motor's behavior, you setup a card in Device-Centric Analytics to read the speed event `d.speed` in real-time. 

As part of this journey, you will:
*	Build and deploy a simulated device sample. 
*	Create and deploy a Watson IoT Platform organization.
*	Have the simulated motor device connected to Watson IoT Platform. 
*	Monitor and visualize device data by using the Watson IoT Platform dashboards.
*	Receive the data events in JSON from Cloudant database displayed on the webpage.
>         {
>           "d":{
>             "id":"motor1",
>             "ts":1507477920588,
>             "ay":1.424,
>             "running":true,
>             "rpm":1.5,
>             "speed":"1",
>             "timestamp":"Sun, 08 Oct 2017 15:52:00 GMT",
>             "msgCount":1
>           }
>         }

> For more detailed instructions, visit our project at: [README.md](https://github.com/IBM/manage-control-device-node-red/blob/master/README.md)

[![live-demo](https://github.com/IBM/manage-control-device-node-red/blob/master/images/live-demo-btn.PNG)](https://simulate-iot.mybluemix.net/motor)  [![get-code](https://github.com/IBM/manage-control-device-node-red/blob/master/images/get-code-btn.PNG)](https://github.com/IBM/manage-control-device-node-red)  [![watch-video](https://github.com/IBM/manage-control-device-node-red/blob/master/images/watch-video-btn.PNG)](https://youtu.be/TufD9akAaXY)

## Related links

[https://console.bluemix.net/docs/services/IoT/iotplatform_overview.html#about_iotplatform](https://console.bluemix.net/docs/services/IoT/iotplatform_overview.html#about_iotplatform)
[https://console.bluemix.net/docs/services/IoT/reference/api.html#api_overview](https://console.bluemix.net/docs/services/IoT/reference/api.html#api_overview)
[https://www.coursera.org/learn/developer-iot?cm_mc_uid=&cm_mc_sid_50200000=](https://www.coursera.org/learn/developer-iot?cm_mc_uid=&cm_mc_sid_50200000=)
[https://www.ibm.com/blogs/bluemix/2015/05/arduino-xbee-bluemix-connect-devices-cloud/](https://www.ibm.com/blogs/bluemix/2015/05/arduino-xbee-bluemix-connect-devices-cloud/)
[https://www.ibm.com/blogs/bluemix/2015/05/led-hello-world-with-spark-core-android-bluemix/](https://www.ibm.com/blogs/bluemix/2015/05/led-hello-world-with-spark-core-android-bluemix/)

