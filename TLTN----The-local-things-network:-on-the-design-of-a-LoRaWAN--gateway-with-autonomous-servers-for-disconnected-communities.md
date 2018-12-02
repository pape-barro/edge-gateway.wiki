# Scénarios and requirements:
We could consider some scenarios about Massamba the citizen, the little Mademba the schoolboy, Modou the farmer, Yoa the businessman, the Beninese state or the grandfather Tossa to better illustrate the needs.

Massamba is a citizen like any other and is always interested in the quality of the air around him. Throughout the city of Cotonou, strategic data collection and sharing points are observed. Massamba will be able to participate in a sharing point to obtain information. At the same time, little Mademba can also benefit from educational tools such as Wikipedia. Take the case of the Modou farmer living in Diamniadio (Dakar-Senegal) and who from an agricultural field located in the nearby village named Pout (Thies-Senegal). Imagine the case where he sowed sensors in his field to facilitate some tasks and wants to have an overview of the watering situation from home to allow him to decide whether it is useful to move or not, but has not enough money to subscribe to an Internet Services Provider. Take the case of Yao, a young businessman who has to manage several taxis in the city of Yamoussoukro (Ivory Coast). Yoa always needs to know the position of its taxis as well as their travel plans so that in case of request, that it is able to inform the nearest and this with or without access to Internet. In the case of the State of Benin, which wants to monitor electricity consumption of public institutions using digital meters, it will not be possible for him to expose his data on a server remote from his state. Finally, with regard to the poor grandfather Tossa who has a heart disease and who is equipped with a battery of hospital care to monitor it closely, a minimum period will be possible to be able to intervene urgently in case of a sign.

There are many possible scenarios. Some are more urgent and require real-time processing, others are private, others are informational, others educational and the rest is simply due to lack of resources. We can find people who can afford it and who can subscribe to the Internet, but the majority of them are not wealthy enough to afford it. some points of collection or information sharing can be isolated, which requires an autonomous means of energy supply. It is clear that the need is more related to an unconnected community, to less affluent people with needs that can be as immediate as necessary for their activities.

# Implementation architecture:
Two types of gateways are proposed, a single channel based on the RFM96W RF module [1] [2] and a concentrator (8 channels) based on the Semtech SX1301 chip [3] and implemented by IMST [4] under the name Ic880A. Both operate on industrial, scientific and medical radio bands (ISM band) [5]. They are based on LoRa Server, an open source LoRaWAN network server [6] offering a LoRa gateway bridge (publish the contents of UDP packets as JSON on MQTT), a LoRa server (responsible for the deduplication and processing of uplink frames received by the gateway (s), LoRaWAN Mac Layer processing and downlink data transmission planning), a LoRa application server (responsible for the device inventory part of a LoRaWAN infrastructure, join request processing, application payload processing and encryption) and a LoRa Geo Server. For each choice, a packet forwarder is required to retrieve the LoRa packets received by the gateway and transmit them to the gateway bridge using the IP/UDP protocol. Both procedures are similar with a few exceptions.

![architechture](https://github.com/pape-barro/edge-gateway/blob/master/html/web/img/gateway-arch.JPG)

Figure 1: Edge gateway architecture

For the full gateway, you need a LoRa gateway (based on the Hardware abstraction layer (HAL) driver) that will generate an output that will be interpreted by the Packet forwarder via a Serial Peripheral Interface (SPI) link to communicate with the LoRa Gateway Bridge . For the single channel, everything is included in the packet forwarder, including the HAL library. The firm must be adapted to the pines of the raspberry pi used to allow a good connection. For the full gateway, it was a question of writing a start.sh script (which allows not only to upgrade the firmware but also to install and execute the dependencies specified in the Mainfile and then launch the packet forwarder if all executions are successful (see figure 2)) and an edge-gateway.service service to start the process when the gateway starts.

![flow diagram](https://github.com/pape-barro/edge-gateway/blob/master/html/web/img/flow-diagram.JPG)

Figure 2: flow diagram (start.sh)

The Telegraf [7] tool is used to subscribe to the MQTT broker (Moquitto [8]), to collect the messages (in JSON format) transmitted by the LoRa App Server and to inject it into the InfluxDB times series database [9]. Thanks to Grafana (The open platform for beautiful analytics and monitoring) [10], measurements can be retrieved on influxDB for analysis and monitoring. 

Programming languages such as Python C, PHP, javascript, HTML and CSS as well as shell script et the Apache2 web server are also an important asset, especially for the proposal of a graphical interface for the choice (s) of use and for the useful services for communities.

Tools such as the hostapd (WiFi as an access point) and the dnsmasq (combines DHCP and DNS server) allows to set up access via Wi-Fi and therefore access the graphical interface of LoRa App Server ( http://IP:8080) for registering a node, grafana (http://IP:3000) to add parameters or see the evolution of the measurements, Graphical interface (http://IP: setting) for the choice (s) of use (see figure 3) et Useful services (http://IP) for communities and others (see figure 4)... .

![setting_ui](https://github.com/pape-barro/edge-gateway/blob/master/html/web/img/setting_ui.JPG)

Figure 3: Setting UI

![services_ui](https://github.com/pape-barro/edge-gateway/blob/master/html/web/img/service_ui.JPG)

Figure 4: services UI

# References:
* [1] hoperf RFM96W. http://www.hoperf.com/rf_transceiver/lora/RFM96W.html
* [2] Raspberry Pi+ LoRa(TM) Expansion Board. Uputronics: https://store.uputronics.com/index.php?route=product/product&product_id=68
* [3] Semtech SX1301. Wireless RF: https://www.semtech.com/products/wireless-rf/lora-gateways/SX1301
* [4] iC880A - LoRaWAN® Concentrator 868MHz. Wireless Solutions: https://wireless-solutions.de/products/radiomodules/ic880a.html
* [5] Industrial, Scientific and Medical Radio Band (ISM Band). techopedia: https://www.techopedia.com/definition/27785/industrial-scientific-and-medical-radio-band-ism-band
* [6] LoRa Server, open-source LoRaWAN network-server. https://www.loraserver.io/
* [7] Telegraf. influx data: https://www.influxdata.com/time-series-platform/telegraf/
* [8] Eclipse Mosquitto™. https://mosquitto.org/
* [9] InfluxDB. influx data: https://www.influxdata.com/time-series-platform/influxdb/
* [10] The open platform for beautiful . Grafana Labs : https://grafana.com/




