# 1. Presentation of Idea "MileChain"
## 1.1 Background
The 'use case' of the project aims at making selling of private-owned cars more transparent. As of now it often happens that the buyer gets fooled by the seller because of conscious changes to the mileage status. According to a report in the [Computerwoche](http://www.computerwoche.de/a/blockchain-im-einsatz,3316539,2), the resulting damage can be estimated at round about six billion euros.

More information: https://www.heise.de/newsticker/meldung/Initiative-aus-Niedersachsen-Car-Pass-gegen-Tachoschwindel-3492251.html

## 1.2 Proposed Solution
That is why we have considered storing the mileage status of cars in a blockchain so that at any time the current mileage status can be tracked and reviewed. Thus, it would be impossible to change them afterwards. It is important that we determine certain places where the mileage status is transferred. The neighborhood and the parking lot of the current employing company are taken as examples here. The only important thing is that there needs to be WLAN connectivity in the cars. As soon as the car reaches the range of the router / hotspot and stays there for more than 30 minutes, the current mileage status would be read and transmitted. Then, the transferred mileage status would be verified with the aid of the _smart_ _contract_ technology. This works in such a way that it would be checked whether the transferred mileage number is higher than the last stored mileage number. If so, a new block would be generated and added to the blockchain. This would be repeated each time a car comes into the range of a receiver. If the owner wants to sell the car, the buyer could compare the mileage status using the blockchain technology included in the MileChain App or the "verified by MileChain" symbol on online car marketplaces like autoscout24.de and be sure everything is correct. Thus, the private sale would be more secure and transparent than ever before.

##1.3 Application of Blockchain Characteristics to MileChain Use Case

## 1.4 Implementation
In order to implement the use case, we have considered an alternative and replace the mileage status by the number of steps on a mobile phone. Thus, the steps are read out from the mobile phone and written into a blockchain. In our case, we use the Google Fit API of an Android Smartphone. Afterwards...

- Node Red as an example
- Blockchain Service on Bluemix

**Hier kommt noch das Bild aus Box rein, dass an den beiden Tagen schön gemalt werden muss**


# 2. Beschreibung der Anwendung
## 2.1 Canvas Modelle
Picture/Text

## 2.2 S-BPM
Ich würde hier wieder S-BPM nehmen, so wie in dem Modul IT Management. Hier eine kleine Beschreibung:
Ein Bei­spiel für eine Me­tho­dik: S-BPM

Sub­jekt­ori­en­tier­tes Busi­ness Pro­cess Ma­nage­ment (S-BPM) ist eine Me­thode, um Ge­schäfts­pro­zesse zu be­schrei­ben und aus­zu­füh­ren. Sie be­rück­sich­tigt den ge­leb­ten Pro­zess in­klu­sive der Kom­mu­ni­ka­tion zwi­schen den Be­tei­lig­ten. S-BPM ver­kürzt so­wohl die Ana­lyse als auch die Ent­wick­lungs- und Im­ple­men­tie­rungs­zeit von Pro­zes­sen, wo­durch sich Kos­ten­vor­teile rea­li­sie­ren las­sen. Ent­schei­dend ist da­bei die Kom­ple­xi­täts­re­duk­tion: Im Ge­gen­satz zur klas­si­schen prä­di­ka­tori­en­tier­ten Pro­zess­mo­del­lie­rung be­grenzt S-BPM die Zahl der Ele­mente auf fünf:

* Fo­kus­sie­rung auf die Be­tei­lig­ten: S-BPM stellt die am Pro­zess be­tei­lig­ten Per­so­nen, Or­ga­ni­sa­ti­ons­ein­hei­ten oder Com­pu­ter in den Mit­tel­punkt des Ge­sche­hens.
* Ein­fach­heit durch Re­du­zie­rung: Die In­ter­ak­tion zwi­schen den Sub­jek­ten er­folgt durch den Austausch von Nach­rich­ten. Für je­des Sub­jekt wird de­fi­niert, wel­che Funk­tio­nen es aus­füh­ren muss, um die Kom­mu­ni­ka­tion mit den an­de­ren Sub­jek­ten des Pro­zes­ses zu er­mög­li­chen. Da­durch lässt sich die An­zahl der für eine voll­stän­dige und ein­deu­tige Pro­zess­be­schrei­bung er­for­der­li­chen Ele­mente dras­tisch re­du­zie­ren.
* Top fea­ture bot­tom up: Die Pro­zess­mo­del­lie­rung kann prak­tisch mit der De­fi­ni­tion der Hand­lun­gen ei­nes be­lie­bi­gen Sub­jek­tes be­gin­nen. Durch De­fi­ni­tion wei­te­rer Sub­jekte und der Kom­mu­ni­ka­tion zwi­schen ih­nen kann der Pro­zess stu­fen­weise bot­tom up be­zie­hungs­weise von der Pe­ri­phe­rie zur Zen­trale er­wei­tert wer­den.
* S-BPM kul­ti­viert: Glo­bale Un­ter­neh­men ste­hen zu­neh­mend vor der Heraus­for­de­rung, in ei­ner grund­sätz­lich ein­heit­li­chen un­ter­neh­mens­wei­ten Pro­zess­ar­chi­tek­tur re­gio­nale und kul­tu­relle Un­ter­schiede zu be­rück­sich­ti­gen. Sol­che Spe­zi­fika kön­nen mit­hilfe der S-BPM-Me­tho­dik ein­fach er­fasst und pro­zes­sual be­schrie­ben wer­den.
* Em­pa­thie in Pro­zess­de­sign und Ad­ap­tion: Die sub­jekt­ori­en­tierte Pro­zess­sicht ge­stattet je­dem Pro­zess­be­tei­lig­ten, sich nur mit den für ihn re­le­van­ten Schritten zu be­schäf­ti­gen. Diese ein­fa­che Struk­tur mit nur we­ni­gen Ele­men­ten er­laubt es – auch ohne tiefe Kennt­nisse in Pro­zess­de­sign –, den Pro­zess in kur­zer Zeit zu ver­ste­hen und da­mit auch prak­tisch ar­bei­ten zu kön­nen.

# 3. Entwurf eines MVP

**Product Vision Board**
As a first step, the product vision board is built to define the vision. The vision is created by elaborating on the target group and their anticipated (validated by tests) needs. To overcome those needs a product with its capabilities is explained.

![](https://i.imgsafe.org/ea468ac1aa.jpg)

**Lean Canvas Model**
The Lean Canvas Model takes the reader from the actual problem of the user to the solution with its key metrics and the USP, which is in the center of the whole framework. The unfair advantage is a component, which cannot be copied by competitors quickly. Furthermore, channels and segments are defined for marketing activities. Costs and revenue streams are listed below to ensure financial visibility.

![](https://i.imgsafe.org/ea468471ea.jpg)

**Value Proposition Canvas**
The Value Proposition Canvas indeed develops out of the Lean Canvas. It focuses on the customer's job, his pains and gains and what the solution/product changes.

![](https://i.imgsafe.org/ea555e5258.jpg)
Source: http://www.expressiveproductdesign.com/value-proposition-canvas/

# 4. Design Principles

**Design Patterns are reusable Solutions to common Problems**

Design Patterns provide well known ways to solve design problems commonly encountered in a particular discipline or problem domain. As an example, three different design patterns to handle traffic flow at a road intersection are stop signs, traffic lights, and roundabout. Each have advantages and disadvantages specific to particular traffic patterns and other contextual factors.

IoT presents design problems in many areas and at many levels in the system. There are many diverse use cases, with different resource constraints, and with many standards, products, and technologies available. How do we determine which are appropriate, what the specific advantages and disadvantages are without a context from which to evaluate their use?

(Source: [Design Patterns for an Internet Of Things](http://iot-datamodels.blogspot.de/2014/05/design-patterns-for-internet-of-things.html))

For more Design Principles in Blockchain Use Cases see<br>
* [Design Principles for Bitcoin] (https://www.linkedin.com/pulse/block-chain-series-part-2-bitcoin-design-principles-dieter-halfar)
* [Design Principles for Connected Car Scenario] (http://www.vamsitalkstech.com/?cat=2)

In the following, the Design Principles for IoT and Blockchain Appliances are adopted to the MileChain Use Case. The defined principles are the basis for further development and implementation of the Blockchain appliance (see [4_Prototypical implementation of the MVP with Node Red] (https://github.com/NathalieH392/Blockchain_IoT_HHZ/wiki/4_Prototypical-implementation-of-the-MVP-with-Node-Red)).

**Design Principles for IoT Appliances**
* _Invisibility:_ The Blockchain technology operates "invisibly" in the background, that means the user doesn't use it separately, i.e. in addition to the vehicle (a GUI is only required to access the Blockchain data in order to check its integrity e.g. before a private car purchase).<br>
* _Manual Override:_ This principle does not apply to Blockchain applications. The car users cannot manually override the automated settings set by the Blockchain technology - i.e. the mileage data - as this would collide with the Blockchain principle of Integrity.<br>
* _Feedback:_ Although the Blockchain technology operates in invisible and cannot manually be overrode, the Blockchain technology and its status still need to be transparent and accountable. That means car owners and prospect buyers of vehicles need to be able to access the Blockchain data.<br>

(Source: [Selected Design Principles (Page 35)] (http://kfrusrv1.reutlingen-university.de/moodle/pluginfile.php/10316/mod_resource/content/0/05_IoT_Anwendungen.pdf))

**Design Principles for Blockchain based Appliances**
* _Networked Integrity:_ The Mileage Blockchain is spread out over several community members, i.e. car owners. Therefore it is called "networked". The participants in the Mileage Blockchain economy are incentivized to maintain "integrity", as every interaction is indelibly recorded.<br>
* _Distributed Power:_ No single car holder or organization has outsized control over the whole Mileage Blockchain or access to an outsized amount of mileage data.<br>
* _Value as Incentive:_ All stakeholders have aligned incentives. As one participant works for his own selfish interests (i.e. participating in the Blockchain economy for private re-selling of one's used car at a higher value) this benefits the whole (i.e. growing number of users and miners).<br>
* _Security:_ Because of the distributed nature of Blockchain technology across the MileChain Community, there's no central point of failure.<br>
* _Privacy:_ People get to be in complete control of their data, as there is no central authority aiming at collecting, mining and monetizing data as it is the case with other (IoT) technologies.<br>
* _Rights preserved:_ Rights and freedoms are clear and enforceable, as they become part of the Blockchain (e.g. rights of miners, i.e. neighborhood / colleague cars). Transactions (i.e. adding the vehicle's new mileage to the Blockchain) are only allowed to proceed when predefined benchmarks have been reached and agreed upon by all parties (miners, i.e. neighborhood & colleague cars).<br>
* _Inclusion:_ Every car holder or prospective car buyer in the world should have the ability to participate in the global Mileage Blockchain economy (provided some technical requirements, such as e.g. a WiFi enabled car).<br>

(Source: [The 7 Design Principles of a Blockchain Economy] (https://steemit.com/steemit/@antifragile/the-7-design-principles-of-a-blockchain-economy))

# 5. IoT Architecture Classification
![](http://blog.cobia.net/cobiacomm/wp-content/uploads/2014/05/iot-refarch.png)
[Quelle](http://wso2.com/whitepapers/a-reference-architecture-for-the-internet-of-things/)

## 1. The Device Layer
The bottom layer of the architecture is the device layer. Devices can be of various types, but in order to be considered as IoT devices, they must have some communications that either indirectly or directly attaches to the Internet. Examples of direct connections are
* Arduino with Arduino Ethernet connection
* Arduino Yun with a Wi-Fi connection
* Raspberry Pi connected via Ethernet or Wi-Fi
* Intel Galileo connected via Ethernet or Wi-Fi Examples of indirectly connected device include
* ZigBee devices connected via a ZigBee gateway
* Bluetooth or Bluetooth Low Energy devices connecting via a mobile phone
* Devices communicating via low power radios to a Raspberry Pi

Each device typically needs an identity. The identity may be one of the following:
* A unique identifier (UUID) burnt into the device (typically part of the System-on-Chip, or provided by a secondary chip)
* A UUID provided by the radio subsystem (e.g. Bluetooth identifier, Wi-Fi MAC address)
* An OAuth2 Refresh/Bearer Token (this may be in addition to one of the above)
* An identifier stored in nonvolatile memory such as EEPROM

For the reference architecture we recommend that every device has a UUID (preferably an unchangeable ID provided by the core hardware) as well as an OAuth2 Refresh and Bearer token stored in EEPROM.

The specification is based on HTTP; however, (as we will discuss in the communications section) the reference architecture also supports these flows over MQTT.

## 2. The Communications Layer

The communication layer supports the connectivity of the devices. There are multiple potential protocols for communication between the devices and the cloud. The most wellknown three potential protocols are
* HTTP/HTTPS (and RESTful approaches on those)
* MQTT 3.1/3.1.1
* Constrained application protocol (CoAP)

Let's take a quick look at each of these protocols in turn.

HTTP is well known, and there are many libraries that support it. Because it is a simple textbased protocol, many small devices such as 8-bit controllers can only partially support the protocol – for example enough code to POST or GET a resource. The larger 32-bit based devices can utilize full HTTP client libraries that properly implement the whole protocol.

There are several protocols optimized for IoT use. The two best known are MQTT6 and CoAP7. MQTT was invented in 1999 to solve issues in embedded systems and SCADA. It has been through some iterations and the current version (3.1.1) is undergoing standardization in the OASIS MQTT Technical Committee8. MQTT is a publish-subscribe messaging system based on a broker model. The protocol has a very small overhead (as little as 2 bytes per message), and was designed to support lossy and intermittently connected networks. MQTT was designed to flow over TCP. In addition there is an associated specification designed for ZigBee-style networks called MQTT-SN (Sensor Networks).

CoAP is a protocol from the IETF that is designed to provide a RESTful application protocol modeled on HTTP semantics, but with a much smaller footprint and a binary rather than a text-based approach. CoAP is a more traditional client-server approach rather than a brokered approach. CoAP is designed to be used over UDP.

For the reference architecture we have opted to select MQTT as the preferred device communication protocol, with HTTP as an alternative option.

The reasons to select MQTT and not CoAP at this stage are
* Better adoption and wider library support for MQTT;
* Simplified bridging into existing event collection and event processing systems; and
* Simpler connectivity over firewalls and NAT networks

However, both protocols have specific strengths (and weaknesses) and so there will be some situations where CoAP may be preferable and could be swapped in.

In order to support MQTT we need to have an MQTT broker in the architecture as well as device libraries. We will discuss this with regard to security and scalability later.

One important aspect with IoT devices is not just for the device to send data to the cloud/ server, but also the reverse. This is one of the benefits of the MQTT specification: because it is a brokered model, clients connect an outbound connection to the broker, whether or not the device is acting as a publisher or subscriber. This usually avoids firewall problems because this approach works even behind firewalls or via NAT.

In the case where the main communication is based on HTTP, the traditional approach for sending data to the device would be to use HTTP Polling. This is very inefficient and costly, both in terms of network traffic as well as power requirements. The modern replacement for this is the WebSocket protocol9 that allows an HTTP connection to be upgraded into a full two-way connection. This then acts as a socket channel (similar to a pure TCP channel) between the server and client. Once that has been established, it is up to the system to choose an ongoing protocol to tunnel over the connection.

For the reference architecture we once again recommend using MQTT as a protocol with WebSockets. In some cases, MQTT over WebSockets will be the only protocol. This is because it is even more firewall-friendly than the base MQTT specification as well as supporting pure browser/JavaScript clients using the same protocol.

Note that while there is some support for WebSockets on small controllers, such as Arduino, the combination of network code, HTTP and WebSockets would utilize most of the available code space on a typical Arduino 8-bit device. Therefore, we only recommend the use of WebSockets on the larger 32-bit devices.

## 3. The Aggregation/Bus Layer

An important layer of the architecture is the layer that aggregates and brokers communications. This is an important layer for three reasons:

* The ability to support an HTTP server and/or an MQTT broker to talk to the devices;
* The ability to aggregate and combine communications from different devices and to route communications to a specific device (possibly via a gateway)
* The ability to bridge and transform between different protocols, e.g. to offer HTTPbased APIs that are mediated into an MQTT message going to the device.

The aggregation/bus layer provides these capabilities as well as adapting into legacy protocols. The bus layer may also provide some simple correlation and mapping from different correlation models (e.g. mapping a device ID into an owner’s ID or vice-versa).

Finally the aggregation/bus layer needs to perform two key security roles. It must be able to act as an OAuth2 Resource Server (validating Bearer Tokens and associated resource access scopes). It must also be able to act as a policy enforcement point (PEP) for policy-based access. In this model, the bus makes requests to the identity and access management layer to validate access requests. The identity and access management layer acts as a policy decision point (PDP) in this process. The bus layer then implements the results of these calls to the PDP to either allow or disallow resource access.

## 4. The Event Processing and Analytics Layer

This layer takes the events from the bus and provides the ability to process and act upon these events. A core capability here is the requirement to store the data into a database. This may happen in three forms. The traditional model here would be to write a serverside application, e.g. this could be a JAX-RS application backed by a database. However, there are many approaches where we can support more agile approaches. The first of these is to use a big data analytics platform. This is a cloud-scalable platform that supports technologies such as Apache Hadoop to provide highly scalable mapreduce analytics on the data coming from the devices. The second approach is to support complex event processing to initiate near real-time activities and actions based on data from the devices and from the rest of the system.

Our recommended approach in this space is to use the following approaches:
* Highly scalable, column-based data storage for storing events
* Map-reduce for long-running batch-oriented processing of data
* Complex event processing for fast in-memory processing and near real-time reaction and autonomic actions based on the data and activity of devices and other systems
* In addition, this layer may support traditional application processing platforms, such as Java Beans, JAX-RS logic, message-driven beans, or alternatives, such as node.js, PHP, Ruby or Python.

## 5. Client/External Communications Layer

The reference architecture needs to provide a way for these devices to communicate outside of the device-oriented system. This includes three main approaches. Firstly, we need the ability to create web-based front-ends and portals that interact with devices and with the event-processing layer. Secondly, we need the ability to create dashboards that offer views into analytics and event processing. Finally, we need to be able to interact with systems outside this network using machine-to-machine communications (APIs). These APIs need to be managed and controlled and this happens in an API management system.

The recommended approach to building the web front end is to utilize a modular front-end architecture, such as a portal, which allows simple fast composition of useful UIs. Of course the architecture also supports existing Web server-side technology, such as Java Servlets/ JSP, PHP, Python, Ruby, etc. Our recommended approach is based on the Java framework and the most popular Java-based web server, Apache Tomcat.

The dashboard is a re-usable system focused on creating graphs and other visualizations of data coming from the devices and the event processing layer.

The API management layer provides three main functions:
* The first is that it provides a developer-focused portal (as opposed to the userfocused portal previously mentioned), where developers can find, explore, and subscribe to APIs from the system. There is also support for publishers to create, version, and manage the available and published APIs;
* The second is a gateway that manages access to the APIs, performing access control checks (for external requests) as well as throttling usage based on policies. It also performs routing and load-balancing;
* The final aspect is that the gateway publishes data into the analytics layer where it is stored as well as processed to provide insights into how the APIs are used.

## 6. Device Management
Device management (DM) is handled by two components. A server-side system (the device manager) communicates with devices via various protocols and provides both individual and bulk control of devices. It also remotely manages software and applications deployed on the device. It can lock and/or wipe the device if necessary. The device manager works in conjunction with the device management agents. There are multiple different agents for different platforms and device types.

The device manager also needs to maintain the list of device identities and map these into owners. It must also work with the identity and access management layer to manage access controls over devices (e.g. who else can manage the device apart from the owner, how much control does the owner have vs. the administrator, etc.)

There are three levels of device: non-managed, semi-managed and fully managed (NM, SM,FM).

Fully managed devices are those that run a full DM agent. A full DM agent supports:
* Managing the software on the device
* Enabling/disabling features of the device (e.g. camera, hardware, etc.)
* Management of security controls and identifiers
* Monitoring the availability of the device
* Maintaining a record of the device’s location if available
* Locking or wiping the device remotely if the device is compromised, etc.

Non-managed devices can communicate with the rest of the network, but have no agent involved. These may include 8-bit devices where the constraints are too small to support the agent. The device manager may still maintain information on the availability and location of the device if this is available.
Semi-managed devices are those that implement some parts of the DM (e.g. feature control, but not software management).

## 7. Identity and Access Management

The final layer is the identity and access management layer. This layer needs to provide the following services:
* OAuth2 token issuing and validation
* Other identity services including SAML2 SSO and OpenID Connect support for identifying inbound requests from the Web layer
* XACML PDP
* Directory of users (e.g. LDAP)
* Policy management for access control (policy control point)

The identity layer may of course have other requirements specific to the other identity and access management for a given instantiation of the reference architecture. In this section we have outlined the major components of the reference architecture as well as specific decisions we have taken around technologies. These decisions are motivated by the specific requirements of IoT architectures as well as best practices for building agile, evolvable, scalable Internet architectures. Of course there are other options, but this reference architecture utilizes proven approaches that are known to be successful in real-life IoT projects we have worked on.


# 6. Geschäftsrelevanter Beitrag der Applikation nach E. Fleisch
Text Text Text