The integration of EPEver2MQTT in HomeAssistant has changed fundamentally. SoftWareCrash and Jarnsen did a Discover together. This means that no entries are required in the configuration.yaml to create the sensors.

# Requirements:


**1. MQTT broker installed in HomeAssistant**

https://youtu.be/44vWgvT_wQc


**2. EPEver2MQTT must be installed and MQTT configured.**

![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/524ef0fd-a454-4441-92b4-8452b32e2188)


**3. There must be data in the WebUI.**


![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/f0bdc972-77ab-447f-8716-2f34efd6b528)



# Integration in HomeAssistant:



**1. Check whether data is available in the WebUI!!**


![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/ff74152c-a282-4806-b60e-8373a4605cc8)



**2. Go to Settings**


![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/59967a8e-e5cd-4595-bb56-68a07adca7a7)

**3. Go to Configure and click HA Discovery on**

![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/118102b3-8d03-4c29-987f-87908871915a)

**4. Click Save settings, the ESP will do a reboot**

![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/d18b0abd-721b-4a93-ab7b-55bbaf254e4b)
![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/72fa6812-21ff-4800-8757-57f095b33fb3)





# Display in HomeAssistant


**1. As a device in MQTT list**

![image](https://github.com/Jarnsen/EPEver-HA-Discovery-Wiki/assets/15807572/e2529323-ea09-4f5b-bb1c-57806ee80639)



**2. The device itself**

![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/fdb01b83-3373-4861-a6b6-b0890a15d4b3)
![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/4be9e998-352a-46fc-a380-d19f8d836764)





**3. In the dashboard**

![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/c0322e9b-1f2e-4eeb-b82d-535642d53d72)
![image](https://github.com/Jarnsen/Solar2MQTT-Home-Assistant/assets/15807572/bcff0937-ddb3-4f6e-bb52-e20c20b0aa8c)


# If there no data in the dashboard, reboot Home Assistant!!!

thanks to @Jarnsen for the work!!!

