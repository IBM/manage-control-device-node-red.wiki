## Short Name
Node-Red manage and control IoT device and its data.

## Short Description
Build an IoT project and expand it to a real business using IBM Bluemix services and leverage the IoT platform to proactively maintain it. 

## Offering Type
* Emerging Technologies

## Introduction
This application will create a simulated motor and use the Watson IoT Platform to monitor changes in the system such as it stopping or starting or increasing speed. Use the IoT Platform dashboard as a way to to do continuous monitoring and streaming of data.

## Authors
* [Hovig Ohannessian](https://github.com/hovig)

## Code

* [https://github.com/IBM/manage-control-device-node-red](https://github.com/IBM/manage-control-device-node-red)
- Please let us know what you think about this project. Comment on it, [open issues](https://github.com/IBM/manage-control-device-node-red/issues) and/or give us suggestions or reach us out.

## Demo
* Live demo - [https://simulate-iot.mybluemix.net/motor](https://simulate-iot.mybluemix.net/motor)

## Video
* [Watch Video](https://youtu.be/TufD9akAaXY)

## Overview
During a hackathon or at an early stage startup companies usually they start with a sample app such as this and expand to include all other features that makes them different. This sample app will get you started on how to connect devices easily while you're taking care of these hardware. 

This journey take you step-by-step, through the process of connecting devices to Watson IoT Platform, monitoring and acting on device data. This scenario involves a simulated motor device - but pick your device of choice.

We will set up a connected motor that is simulated and use it to send IoT data to Watson Data Platform. No skill level is needed as long as you're determined of accessing the world of fun - the IoT.

This sample code displays a Node-Red based web page that will send commands and receive data. You can check the chart to see the real-time streaming of the device data or you can take it to do some Analytics sampling on the device performance.

## Flow
![Architecture design flow](https://github.com/hovig/simulate-iot/blob/master/images/steps-architecture.png) 

## Architecture
**_IMPORTANT_: For more detailed step-by-step instructions, please make sure you visit the README.md page on the [Github repo](https://github.com/IBM/manage-control-device-node-red/blob/master/README.md).**

1. To create and deploy this Node-Red IoT simulation app, click on the Deploy to Bluemix button  ![deploy-btn](https://github.com/IBM/manage-control-device-node-red/blob/master/images/deploy-btn.PNG) or using Cloud Foundry CLI in a terminal

2. After the deploy, open the simulate-iot app url and copy/paste the [json flow](https://github.com/IBM/manage-control-device-node-red/blob/master/flow/flow.json) in the app editor at https://YOUR_APP_NAME.mybluemix.net/red (i.e. https://simulate-iot.mybluemix.net/red)

3. Monitor and visualize device data by using the Watson IoT Platform dashboards
![speed-chart](https://github.com/IBM/manage-control-device-node-red/blob/master/images/speed-chart.PNG)

* Make sure you can see these two services available in your Bluemix: Dashboard -> Connections
![bluemix-app-connections](https://github.com/IBM/manage-control-device-node-red/blob/master/images/simulate-iot-bluemix-connections.PNG)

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
Watson IoT Platform provides powerful application access to IoT devices and data to help you rapidly compose analytics applications, visualization dashboards, and mobile IoT apps. 

The steps in here will show how to deploy an instance of a Node-Red app named simulate-iot (or a name of your choice) with Watson IoT Platform service in your Bluemix environment. If you already have a service instance running, you can use that instance with the guide and skip this first step. Just make sure that you use the correct service name and Bluemix space when you proceed through the guides.

With or without a device, the simulated motor device can be replaced with any other device(s) that you want and build on top of what exist in this sample to be customized with your designs. Later more hardware code design will come up, so stay tuned.

We will set up a connected simulated motor and use it to send IoT data to Watson IoT Platform. This app self-registers a device with the platform and automatically sends well-formatted data. 

You can start and stop the motor and adjust the speed of the motor. Every change to the motor is sent to Bluemix in the form of an MQTT message that is displayed in the app. 

You can monitor the motor behavior by using the default dashboard cards. After setup of the card to read the speed event (d.speed), you can watch the chart in real-time how the values get updated with every event change coming in from the app. 

> ** The content in the blog post here is a high overview of the project. For more detailed instructions can be followed at: [https://github.com/IBM/manage-control-device-node-red](https://github.com/IBM/manage-control-device-node-red)**

[![live-demo](https://github.com/IBM/manage-control-device-node-red/blob/master/images/live-demo-btn.PNG)](https://simulate-iot.mybluemix.net/motor)  [![get-code](https://github.com/IBM/manage-control-device-node-red/blob/master/images/get-code-btn.PNG)](https://github.com/IBM/manage-control-device-node-red)

It's actually going in both directions, events from the Node-Red app to the IBM IoT cloud and vice versa.

As part of this journey, you will:

•	Build and deploy a simulated device sample. 

•	Create and deploy a Watson IoT Platform organization.

•	Have the simulated motor device connected to Watson IoT Platform. 

•	Monitor and visualize device data by using the Watson IoT Platform dashboards.

•	Receive the data events in JSON from Cloudant database displayed on the webpage.
        `{
          "d":{
            "id":"motor1",
            "ts":1507477920588,
            "ay":1.424,
            "running":true,
            "rpm":1.5,
            "speed":"1",
            "timestamp":"Sun, 08 Oct 2017 15:52:00 GMT",
            "msgCount":1
          }
        }`


## Related links

[https://console.bluemix.net/docs/services/IoT/iotplatform_overview.html#about_iotplatform](https://console.bluemix.net/docs/services/IoT/iotplatform_overview.html#about_iotplatform)
[https://console.bluemix.net/docs/services/IoT/reference/api.html#api_overview](https://console.bluemix.net/docs/services/IoT/reference/api.html#api_overview)
[https://www.coursera.org/learn/developer-iot?cm_mc_uid=&cm_mc_sid_50200000=](https://www.coursera.org/learn/developer-iot?cm_mc_uid=&cm_mc_sid_50200000=)
[https://developer.ibm.com/code/journey/detect-voltage-anomalies-in-household-iot-devices/](https://developer.ibm.com/code/journey/detect-voltage-anomalies-in-household-iot-devices/)
[https://www.coursera.org/learn/exploring-visualizing-iot-data?cm_mc_uid=&cm_mc_sid_50200000=](https://www.coursera.org/learn/exploring-visualizing-iot-data?cm_mc_uid=&cm_mc_sid_50200000=)

