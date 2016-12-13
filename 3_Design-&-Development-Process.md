# 1. Presentation of Idea "MileChain"
## 1.1 Background <br>
The 'use case' of the project aims at making selling of private-owned cars more transparent. As of now it often happens that the buyer gets fooled by the seller because of conscious changes to the mileage status. According to a report in the [Computerwoche](http://www.computerwoche.de/a/blockchain-im-einsatz,3316539,2), the resulting damage can be estimated at round about six billion euros per year.
<br><br>
**Source:** [Heise] (https://www.heise.de/newsticker/meldung/Initiative-aus-Niedersachsen-Car-Pass-gegen-Tachoschwindel-3492251.html)
<br><br><br>
## 1.2 Proposed Solution <br>
That is why we have considered storing the mileage status of cars in a blockchain so that at any time the current mileage status can be tracked and reviewed. Thus, it would be impossible to change them afterwards. It is important that we determine certain places where the mileage status is transferred. The neighborhood and the parking lot of the current employing company are taken as examples here. The only important thing is that there needs to be WLAN or any other internet connectivity in the cars. As soon as the car gets in the range of the neighborhood or parking spot at the workplace and stays there for more than 30 minutes, the current mileage status would be read and transmitted with the help of surrounding cars. Then, the transferred mileage status would be verified with the aid of the _smart_ _contract_ technology. This works in such a way that it would be checked whether the transferred mileage number is higher than the last stored mileage number plus it is checked of the difference between the two numbers is reasonable (that means if the time between two mileage status is 7 seven days, and the mileage status only increased by 10 km - this leads to an alert within the blockchain community and no consensus). If so, a new block would be generated and added to the blockchain. This would be repeated each time a car comes into the range of a receiver. If the owner wants to sell the car, the buyer looks at the mileage status using the blockchain technology included in the MileChain App or the "verified by MileChain" symbol on online car marketplaces like autoscout24.de and be sure everything is correct. Thus, the private sale would be more secure and transparent than ever before.
<br><br><br>
##1.3 Application of Blockchain Characteristics to MileChain Use Case
![](https://i.imgsafe.org/ec60921fb2.jpeg)
<br><br>
**Source:** [Blockchain Technology] (https://github.com/NathalieH392/Blockchain_IoT_HHZ/wiki/1_Introduction#12-blockchain-technology)
<br><br><br>
# 2. Definition of the Minimal Viable Product (MVP) <br>

##2.1 Product Vision Board <br>
As a first step, the product vision board is built to define the vision. The vision is created by elaborating on the target group and their anticipated (validated by tests) needs. To overcome those needs a product with its capabilities is explained.
<br>
![](https://i.imgsafe.org/ea468ac1aa.jpg)
<br><br>
##2.2 Lean Canvas Model <br>
The Lean Canvas Model takes the reader from the actual problem of the user to the solution with its key metrics and the USP, which is in the center of the whole framework. The unfair advantage is a component, which cannot be copied by competitors quickly. Furthermore, channels and segments are defined for marketing activities. Costs and revenue streams are listed below to ensure financial visibility.
<br>
![](https://i.imgsafe.org/fbd136db2e.jpg)
<br><br>
##2.3 Value Proposition Canvas <br>
The Value Proposition Canvas indeed develops out of the Lean Canvas. It focuses on the customer's job, his pains and gains and what the solution/product changes.
<br>
![](https://i.imgsafe.org/ea555e5258.jpg)
<br><br>
**Source:** [Expressive Product Design] (http://www.expressiveproductdesign.com/value-proposition-canvas/)
<br><br><br>
##2.4 Subject-based Business Process Modelling <br>
![](https://i.imgsafe.org/ece3c9d8eb.jpg)
<br><br>
Our first scenario describes a used car purchase online. We have identified five roles who are involved in this.
The car owner has to register on a webpage ([www.milechain.de](bit.ly/milechain)) and integrates the current mileage stats in a community. The car owner has to pay a monthly use fee on milechain.de. The next step would be that the miner receive a certain date and mileage status to verify the car mileage. 
If the car owner wants to sell his car, he has to upload his car to a partner website like autoscout24.de, which uses our widget. The potential car buyer is looking for a car on the platform and is interested in seeing the verified mileage status of the used car. 
He send a request to see the verified status (mileage history) and if it is positive the car buyer can contact the car owner. If it is negative the potential car buyer get a notification. 
<br><br>
![](https://i.imgsafe.org/ecd5af22c6.jpg)
<br><br>
Our second scenario describes an offline used car purchase. The first steps are similar to our online use case. We defined 4 roles who are involved.
After the car owner has registered on [www.milechain.de](bit.ly/milechain) and integrated the mileage status. He has to pay a monthly fee. 
The miner receives money for proofing mileage date regulary. His task is to verify the car mileage status.  If the car owner wants to sell a car and finds a buyer there is an option that the buyer can request via an app the verified mileage stats (history). The blockchain application only checks the mileage history and if it could be possible. The car owner approves the request and sends the verified mileage to the car buyer if it is verified/true. 
<br><br><br>
# 4. Design Principles
<br>
**Design Patterns are reusable Solutions to common Problems**
<br>
Design Patterns provide well known ways to solve design problems commonly encountered in a particular discipline or problem domain. As an example, three different design patterns to handle traffic flow at a road intersection are stop signs, traffic lights, and roundabout. Each have advantages and disadvantages specific to particular traffic patterns and other contextual factors.
<br>
IoT presents design problems in many areas and at many levels in the system. There are many diverse use cases, with different resource constraints, and with many standards, products, and technologies available. How do we determine which are appropriate, what the specific advantages and disadvantages are without a context from which to evaluate their use?
<br>
<br>
**Source:** [Design Patterns for an Internet Of Things] (http://iot-datamodels.blogspot.de/2014/05/design-patterns-for-internet-of-things.html)
<br><br>
<br>
For more Design Principles in Blockchain Use Cases see<br>
* [Design Principles for Bitcoin] (https://www.linkedin.com/pulse/block-chain-series-part-2-bitcoin-design-principles-dieter-halfar)
* [Design Principles for Connected Car Scenario] (http://www.vamsitalkstech.com/?cat=2)
<br>

In the following, the Design Principles for IoT and Blockchain Appliances are adopted to the MileChain Use Case. The defined principles are the basis for further development and implementation of the Blockchain appliance (see [4_Prototypical implementation of the MVP with Node Red] (https://github.com/NathalieH392/Blockchain_IoT_HHZ/wiki/4_Prototypical-implementation-of-the-MVP-with-Node-Red)).
<br><br>
<br>
**Design Principles for IoT Appliances**
* _Invisibility:_ The Blockchain technology operates "invisibly" in the background, that means the user doesn't use it separately, i.e. in addition to the vehicle (a GUI is only required to access the Blockchain data in order to check its integrity e.g. before a private car purchase).<br>
* _Manual Override:_ This principle does not apply to Blockchain applications. The car users cannot manually override the automated settings set by the Blockchain technology - i.e. the mileage data - as this would collide with the Blockchain principle of Integrity.<br>
* _Feedback:_ Although the Blockchain technology operates in invisible and cannot manually be overrode, the Blockchain technology and its status still need to be transparent and accountable. That means car owners and prospect buyers of vehicles need to be able to access the Blockchain data.
<br>

**Source:** [Selected Design Principles (Page 35)] (http://kfrusrv1.reutlingen-university.de/moodle/pluginfile.php/10316/mod_resource/content/0/05_IoT_Anwendungen.pdf)
<br>
<br>

**Design Principles for Blockchain based Appliances** <br>
* _Networked Integrity:_ The Mileage Blockchain is spread out over several community members, i.e. car owners. Therefore it is called "networked". The participants in the Mileage Blockchain economy are incentivized to maintain "integrity", as every interaction is indelibly recorded.<br>
* _Distributed Power:_ No single car holder or organization has outsized control over the whole Mileage Blockchain or access to an outsized amount of mileage data.<br>
* _Value as Incentive:_ All stakeholders have aligned incentives. As one participant works for his own selfish interests (i.e. participating in the Blockchain economy for private re-selling of one's used car at a higher value) this benefits the whole (i.e. growing number of users and miners).<br>
* _Security:_ Because of the distributed nature of Blockchain technology across the MileChain Community, there's no central point of failure.<br>
* _Privacy:_ People get to be in complete control of their data, as there is no central authority aiming at collecting, mining and monetizing data as it is the case with other (IoT) technologies.<br>
* _Rights preserved:_ Rights and freedoms are clear and enforceable, as they become part of the Blockchain (e.g. rights of miners, i.e. neighborhood / colleague cars). Transactions (i.e. adding the vehicle's new mileage to the Blockchain) are only allowed to proceed when predefined benchmarks have been reached and agreed upon by all parties (miners, i.e. neighborhood & colleague cars).<br>
* _Inclusion:_ Every car holder or prospective car buyer in the world should have the ability to participate in the global Mileage Blockchain economy (provided some technical requirements, such as e.g. a WiFi enabled car).<br>

**Source:** [The 7 Design Principles of a Blockchain Economy] (https://steemit.com/steemit/@antifragile/the-7-design-principles-of-a-blockchain-economy)
<br><br><br>

# 5. IoT Architecture Classification
<br>
![](https://picload.org/image/raooapwo/iotarchitecture.png)
<br><br>
The explanation of the above shown IoT Architecture can be found in the following table:
![](https://picload.org/image/raooapcd/architecture_tabelle.png)
<br><br>

# 6. Business relevant Value
(according to E. Fleisch: [What is the Internet of Things? An Economic Perspective](https://www.researchgate.net/publication/46016701_What_is_the_Internet_of_Things_An_Economic_Perspective))<br><br>

![](https://picload.org/image/raocrpig/fleisch1.jpg)
![](https://picload.org/image/raocrpwl/fleisch2.jpg)