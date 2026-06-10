Welkom bij de wiki van de synthesizer! Het grote idee is om verouderde documentatie hier te vervangen met de actuele. Als stukjes niet meer van toepassing zijn, haal ze lekker weg! Dat houd het overzichtelijk voor de groepjes in de volgende projecten.  

# Introductie

Tijdens het PIB-project van 2024/2025 is er een synthesizer gemaakt. Aan het einde van het project werkten echter nog niet alle onderdelen zoals bedoeld en was de documentatie nogal een zooitje. De documentatie was verspreid opgeslagen en ontbrak er een centrale plek waar alle informatie terug te vinden was. Hierdoor stond de synthesizer uiteindelijk ongebruikt in het lab en werd er niet meer aan verder gewerkt.

In 2026 is daarom, onder begeleiding van Bart Snijder, tijdens de minor elektronica een vervolgproject gestart. Het doel van dit project is om de bestaande synthesizer te herstellen en te verbeteren. Daarbij wordt eerst alle beschikbare documentatie verzameld en geplaatst in deze openbare GitHub (mapje documentatie 2024/2025), en de belangrijkste / meest actuele informatie gefilterd in deze wiki zodat toekomstige groepen eenvoudig verder kunnen werken aan het project.

Daarnaast worden de onderdelen die nog niet werken onderzocht en gerepareerd, problemen waar wij niet aan toe gekomen zijn staat onder issues, en het lijkt ons handig als die traditie wordt doorgevoerd voor goed overzicht! Het uiteindelijke doel van het 2026 project is om de synthesizer weer werkend te krijgen en daadwerkelijk geluid te laten produceren. Op deze manier wordt niet alleen het bestaande werk behouden, maar wordt er ook een goede basis gelegd voor toekomstige uitbreidingen.


#Uitleg per module (met bijvoorbeeld schemas)
gate standaard 10ms 5v lange pulse 

##ADSR Envelope generator
<img width="1302" height="758" alt="Attack" src="https://github.com/user-attachments/assets/fec0ea78-0400-43a2-a497-f84082a3ff77" />

Verwijzen naar issues (dat de volgende groepen weten waar ze mee verder kunnen gaan)

## **Status:**
### **Notities VCO:**
VCO module lijkt alles aan te kloppen na testen

### **Notities Eindversterker:**
Eindversterker module lijkt alles aan te kloppen na testen,

### **Notities Input:**
Input module lijkt alles aan te kloppen na testen MAAR! is nog digitaal.

### **Notities Sequencer:** 
(!) Sequencer leek te werken, maar we weten niet hoe we hem instellen.

### **Notities LFO:**
**(7-5-2026)** De LFO werkt momenteel alleen via output 2. Output 1 zit aan de onderzijde en is niet aangesloten op het breadboard. Het lijkt erop dat de huidige module onder tijdsdruk is ontworpen, waarbij de focus lag op één werkend kanaal.

Om beide kanalen werkend te krijgen, zijn de meest voor de hand liggende opties:

1. Een tweede vergelijkbaar bordje maken.
2. Een nieuwe PCB ontwerpen met ondersteuning voor beide kanalen.

**Raadpleeg de documentatie van de LFO 2024/2025 om te bepalen welke optie het meest praktisch is.**


### **Notities ADSR:**
ADSR zijn nog onbekende fouten. 

### **Notities Mixer:**
Actieve mixer van maken.

### **Notities VCA:**
VCA lijkt geen goeie input te krijgen doordat er niet gebufferd wordt.

### **Notities Power amp + power supply:**
De voeding die binnenkomt op de 18VAC 50Hz, voedingkabels lijken per module te verschillen, als de module niet meer werkt, zekering checken, deze brand snel door (uit ervaring). Mosfet (uitzoeken welke!) wordt ook vrij warm  

