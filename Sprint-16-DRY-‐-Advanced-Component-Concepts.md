# Advanced Component Concept

## Wat is een Component Library?

Het is een verzameling herbruikbare  generiek componenten  je aan een project kunt toevoegen, er bestaan vele standaard *component libaries* die je kunt downloaden en gebruiken.

Het gebruiken van een component library:
- Versnelt ontwikkeling door hergebruiken
- Zorgt voor consistentie in projecten
- Vergroot de onderhoudbaarheid
<br>
<br>  
## Meta naamgeving 

Een hiërarchische benadering om het over bepaalde soorten componenten te hebben. In principe is alles een component. Maar hoe noemen we:
- geneste componenten
- variaties op componenten
- samengestelde componenten
<br>
<br>  
## Functional Layering

**Inputs**:    
Componenten voor gebruikersinvoer, bijvoorbeeld knoppen of formulieren.

**Display**:   
Componenten voor het weergeven van informatie (tabellen en grafieken).

**Navigation**:   
Componenten voor navigatie, menu's, breadcrumbs of skip-to-content.

**Structural**:   
Layout-elementen die structuur bieden, grids, containers
<br>
<br>  
## Page-Selection-Component

**Pages**:   
Volledige pagina's of schermen met een specifieke context bestaand uit sections, bijvoorbeeld de homepage. 

**Sections**:   
Secties van een pagina bestaand uit componenten, bijvoorbeeld hero-banner, een content-sectie of een footer.

**Components**:   
Herbruikbare componenten binnen de secties, bijvoorbeeld knoppen, formulieren of kaarten.
<br>
<br>  
## De chaos bedwingen door...
...afspraken (conventies) te maken over:  
  
Naamgeving van componenten  
Naamgeving van variaties van componenten  
Naamgeving van *properties* binnen componenten  
Metanaamgevingen: componenten, patronen, etc...  
Indeling van de `$lib` folder  
<br>
<br>   
## Component Structuur:

### Lego

**Bricks**:   
Kleine, niet herbruikbare stukjes, een icoon of tekstblok.

**Blocks**:   
Herbruikbare basis componenten, een knop of een afbeelding.

**Assemblages**:   
Gecombineerde componenten met een specifieke functie, formulier of een kaart.

**Constructions**:   
Complexe pagina-secties of templates of dashboards.
<br>  
<br>   
### Presenter-Container

**Presentational Components**:   
UI-specifieke, stateless componenten die bepalen hoe data getoond wordt (bijvoorbeeld een afbeelding).

**Container Components**:   
Componenten die de presentational van data voorzien en hun gedrag bepalen.

**Compositions**:   
Combinatie van containers en presentational components die specifieke pagina-secties vormen.
<br>  
<br>  
### Atomic Design

**Atoms**:   
Basis bouwblokken van je pagina, HTML elementen zoals een `<label>`, `<input>` of `<button>`.

**Molecules**:   
Een groep atomen bij elkaar, bijvoorbeeld eeen zoekformulier met een label, input en een button.

**Organism**:   
Een groep moleculen die samen een sectie van je website vormen, zoals een header balk met een zoek formulier.

**Templates**:   
Een groep organismen die samen een paginatype vormen, zoals een overzichtspagina of detailpagina.

**Pages**:   
Ingevuld template met inhoud.

>Atomic Design is a method for creating design systems

Organismes can also be designed in sizes (Container Queries). For example:...

