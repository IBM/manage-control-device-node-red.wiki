## Short Name

Transform the way you do device management using Internet of Things

## Short Description

Build an IoT project and expand it to a real business using IBM Bluemix services and leverage the IoT platform to proactively maintain it. This application will create a simulated motor and use the Watson IoT Platform to monitor changes in the system such as it stopping or starting or increasing speed. Use the IoT Platform dashboard as a way to to do continuous monitoring.

## Offering Type
* Emerging Technologies

## Introduction

During a hackathon or at an early stage startup companies usually they start with a sampe app such as this and expand to include all other features that makes them different. This sample app will get you started on how to connect devices easily while you're taking care of these hardware. 

This journey take you step-by-step, through the process of connecting devices to Watson IoT Platform, monitoring and acting on device data. This scenario involves a simulated motor device - but pick your device of choice.

We will set up a connected motor that is simulated and use it to send IoT data to Watson Data Platform. No skill level is needed as long as you're determined of accessing the world of fun - the IoT.

## Authors
* IBM Watson IoT Team

## Code

* [https://github.com/IBM/simulate-iot](https://github.com/IBM/simulate-iot)

## Demo
* Adding shortly

## Flow
![Architecture design flow](https://github.com/hovig/simulate-iot/blob/master/images/simulate-iot.png) 

## Architecture

1. Create and deploy a Node-Red app from Bluemix catalog and Watson IoT Platform organization by using Cloud Foundry CLI
2. Build and deploy the simulate-iot sample app (copy/paste the flow json in the app editor https://simulate-iot.mybluemix.net/red)
3. Monitor and visualize device data by using the Watson IoT Platform dashboards

**Included components**

* IBM Bluemix
* Internet of Things Platform
* Cloudant DB

**Featured technologies**
* IoT
* Node-Red
* Cloud Foundry
* Javascript
* HTML
* CSS

## Blog post 
With or without a device, the simulated motor device can be replaced with any other device(s) that you want and build on top of what exist in this sample to be customized with your designs. Later more hardware code design will come up, so stay tuned.

Watch the chart in real-time getting updated with every event coming from the app. It's actually going in both directions, events from the Node-Red app to the IBM IoT cloud and vice versa.

As part of this journey, you will:

•	Create and deploy a Watson IoT Platform organization by using Bluemix CLI.

•	Build and deploy a simulated device sample.

•	Connect the simulated motor device to Watson IoT Platform.

•	Monitor and visualize device data by using the Watson IoT Platform dashboards.


## Related links

[https://console.bluemix.net/docs/services/IoT/iotplatform_overview.html#about_iotplatform](https://console.bluemix.net/docs/services/IoT/iotplatform_overview.html#about_iotplatform)
[https://console.bluemix.net/docs/services/IoT/reference/api.html#api_overview](https://console.bluemix.net/docs/services/IoT/reference/api.html#api_overview)
[https://www.coursera.org/learn/developer-iot?cm_mc_uid=&cm_mc_sid_50200000=](https://www.coursera.org/learn/developer-iot?cm_mc_uid=&cm_mc_sid_50200000=)
[https://developer.ibm.com/code/journey/detect-voltage-anomalies-in-household-iot-devices/](https://developer.ibm.com/code/journey/detect-voltage-anomalies-in-household-iot-devices/)
[https://www.coursera.org/learn/exploring-visualizing-iot-data?cm_mc_uid=&cm_mc_sid_50200000=](https://www.coursera.org/learn/exploring-visualizing-iot-data?cm_mc_uid=&cm_mc_sid_50200000=)

