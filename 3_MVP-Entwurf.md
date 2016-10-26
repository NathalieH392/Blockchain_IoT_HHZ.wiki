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

## 2.2 BPM
Text/Bild

# 3. Entwurf eines MVP (Minimum Viable Product)
Text Text Text

# 4. Entwurfsprinzipien
Text Text Text

# 5. Einordnung in IoT Architekturen
Text Text Text

# 6. Geschäftsrelevanter Beitrag der Applikation nach E. Fleisch
Text Text Text