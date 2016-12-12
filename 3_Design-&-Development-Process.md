# 1. Presentation of Idea "MileChain"
## 1.1 Background
The 'use case' of the project aims at making selling of private-owned cars more transparent. As of now it often happens that the buyer gets fooled by the seller because of conscious changes to the mileage status. According to a report in the [Computerwoche](http://www.computerwoche.de/a/blockchain-im-einsatz,3316539,2), the resulting damage can be estimated at round about six billion euros.

More information: https://www.heise.de/newsticker/meldung/Initiative-aus-Niedersachsen-Car-Pass-gegen-Tachoschwindel-3492251.html

## 1.2 Proposed Solution
That is why we have considered storing the mileage status of cars in a blockchain so that at any time the current mileage status can be tracked and reviewed. Thus, it would be impossible to change them afterwards. It is important that we determine certain places where the mileage status is transferred. The neighborhood and the parking lot of the current employing company are taken as examples here. The only important thing is that there needs to be WLAN connectivity in the cars. As soon as the car reaches the range of the router / hotspot and stays there for more than 30 minutes, the current mileage status would be read and transmitted. Then, the transferred mileage status would be verified with the aid of the _smart_ _contract_ technology. This works in such a way that it would be checked whether the transferred mileage number is higher than the last stored mileage number. If so, a new block would be generated and added to the blockchain. This would be repeated each time a car comes into the range of a receiver. If the owner wants to sell the car, the buyer could compare the mileage status using the blockchain technology included in the MileChain App or the "verified by MileChain" symbol on online car marketplaces like autoscout24.de and be sure everything is correct. Thus, the private sale would be more secure and transparent than ever before.

##1.3 Application of Blockchain Characteristics to MileChain Use Case
![](https://i.imgsafe.org/ec60921fb2.jpeg)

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
![](https://picload.org/image/raooapwo/iotarchitecture.png)

The explanation of the above shown IoT Architecture can be found in the following table:
![](https://picload.org/image/raooapcd/architecture_tabelle.png)

# 6. Geschäftsrelevanter Beitrag der Applikation nach E. Fleisch
Text Text Text