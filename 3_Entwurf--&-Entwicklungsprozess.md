# 1. Vorstellung der Projektidee
## 1.1 Hintergrund
Der "Use Case" den wir im Rahmen dieses Projektes bearbeiten, soll den PKW Verkauf - vor allem im Privatmarkt - deutlich transparenter machen. Derzeit kommt es häufig vor, dass ein Käufer getäuscht wird. Dies geschieht vor allem durch die Veränderung des Kilometerstandes. Laut einem Bericht in der [Computerwoche](http://www.computerwoche.de/a/blockchain-im-einsatz,3316539,2) wird der dadurch entstandene Schaden auf rund 6 Milliarden Euro geschätzt. 

## 1.2 Lösungsvorschlag
Deshalb haben wir uns überlegt, die KM Stände der Autos in einer Blockchain abzuspeichern, sodass zu jederzeit nachvollzogen werden kann wie der aktuelle KM-Stand aussieht. Somit wäre es unmöglich die KM-Stände im Nachhinein noch zu verändern. Angedacht ist, dass wir uns bestimme Orte überlegen, an denen alle 30 Tage der KM-Stand übertragen wird. Hier würden zum Beispiel Tankstellen, Werkstätten oder auch das eigene zu Hause dienen. Wichtig ist nur, dass es dort WLAN gibt. Sobald das Auto in die Reichweite des Routers/Hotspots gelangt, würde der aktuelle KM-Stand ausgelesen und übertragen werden. Hier würde dann mit Hilfe der _smart contract_ Technologie der übertragene KM-Stand verifiziert werden. Dies funktioniert so, dass überprüft werden würde, ob der übertragene KM-Stand höher als der zuletzt gespeicherte KM-Stand ist. Sofern dies der Fall ist, würde ein neuer Block generiert werden und zur Blockchain hinzugefügt werden.

## 1.3 Implementierung
Um den Use Case auch umsetzen zu können, haben wir uns eine Alternative überlegt und ersetzen den KM-Stand durch die Anzahl der Schritte auf einem Handy. Somit werden die Schritte vom Handy ausgelesen und in eine Blockchain geschrieben. In unserem Fall nutzen wir dafür die Google Fit API. Anschließend


# 2. Beschreibung der Anwendung
## 2.1 Canvas Modelle
Text/Bild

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
Text Text Text

# 4. Entwurfsprinzipien
Text Text Text

# 5. Einordnung in IoT Architekturen
Text Text Text

# 6. Geschäftsrelevanter Beitrag der Applikation nach E. Fleisch
Text Text Text