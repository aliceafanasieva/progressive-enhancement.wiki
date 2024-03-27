
IN een groepje gingen we m.b.v. https://caniuse.com/ testen wat voor CSS en HTML features in een browser worden ondersteund. 

### CSS

### 1. Z-index
Z-index wordt gebruik bij positionering van een element. Een element met een grotere stapelvolgorde staat altijd vóór een element met een lagere stapelvolgorde. 
Het wel altijd het beste om de natuurlijke volgorde van de elementen te behouden om code eenvoudig te houden en zo min mogelijk aanpassen van buitenaf om het niet te verwarend maken.   
Z-index wordt verder ookin alle browsers ondersteund.

<img width="1340" alt="image" src="https://github.com/aliceafanasieva/progressive-enhancement/assets/66431299/059fdcb2-1ba2-49d5-8e79-63e066abc4b1">

  
### 2. Overflow : hidden

<img width="1340" alt="image" src="https://github.com/aliceafanasieva/progressive-enhancement/assets/66431299/d7eae7bd-a703-4e4c-96c5-6306b674414d">

### Alternatieven   

**Contain: paint - Content cropping**

`contain: paint` laat de onderliggende elementen van child-element niet buiten de grenzen van parent-element weergeven.
Het blijkt dat dit attribuut in tegenstelling tot attribuut `overflow: hidden` niet wordt ondersteund door oudere versies van sommige browsers.

<img width="1340" alt="image" src="https://github.com/aliceafanasieva/progressive-enhancement/assets/66431299/29664136-60c4-4e11-846b-c804264754e8">


### 3. Transition
CSS-transitions zijn een manier om animaties aan elementen toe te voegen, door de waarde van een CSS-eigenschap te wijzigen voor een ingestelde tijd.

Het resultaat van can I use is wel positief en vrijwel alle browsers ondersteunen transitions. 
<img width="1340" alt="image" src="https://github.com/aliceafanasieva/progressive-enhancement/assets/66431299/b477d058-783a-4eec-9166-8cd60019a578">

### Risico's
Er is wel een risico bij het gebruiken van transitions, dat op de geavanceerde apparaten ze er waarschijnlijk goed uitzien, ongeacht de eigenschappen waarnaar wordt overgegaan, maar dan op meer beperkte apparaten, mobiele telefoons en tablets zal de gebruikerservaring er echter veel slechter uitzien.

### Alternatieven
`opacity` en `transform (translate, scale, rotate)` kunnen als alternatief worden gebruikt voor transitions. 

### HTML

### 4. Email, telephone & URL input types

![image](https://github.com/aliceafanasieva/progressive-enhancement/assets/66431299/9d76414e-c815-4b2b-a825-7a48b5545ebc)
 
### Input
Dit html element word ondersteund door de vrijwel alle browsers. Voor sommige browser is er geen informatie, zoals bij opera mini, uc browsers for mini, QQ Browser, Baidu Browser en KaiOS.

Waar rekening mee gehouden moet worden is dat de input in een formulier moet zitten met een action attribute.

### Search
Dit is de andere optie deze word minder goed ondersteund door de browsers dus het is aan te raden om input type "search" te gebruiken.

![image](https://github.com/aliceafanasieva/progressive-enhancement/assets/66431299/2fcb7cc8-d0da-4e45-9bc1-a36baec6dec0)

### 5. HTML element: button

De button word bij elke browser ondersteund behalve bij andere internet explorer versies maar daar is geen update meer van

Een andere optie om een button te maken is door een tag te gebruiken en die om te laten stijlen naar een button

![image](https://github.com/aliceafanasieva/progressive-enhancement/assets/66431299/3cd17e96-7cd9-4153-a20b-7b5bfa3fbc6d)

![image](https://github.com/aliceafanasieva/progressive-enhancement/assets/66431299/eecbd301-ee53-4f79-80b1-9d78239b3b1c)

![image](https://github.com/aliceafanasieva/progressive-enhancement/assets/66431299/2a587568-76b7-457a-b9fd-3facb75acfaf)

### Conclusie 
De enige browser die meestal problemen kan hebben met displaying

