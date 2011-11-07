Inleiding
Voor de implementatie van de enhanced (=javascript) versie van de Geografische Zoek- en Toondienst (GEOZET) wordt gebruik gemaakt van de volgende bibliotheken:
• jQuery 1.4.2
• Ext JS 3.2.1
• OpenLayers 2.9.1
• GeoExt 0.7
Daarnaast is er een nieuwe bibliotheek in het leven geroepen, genaamd Geozet. Deze Geozet bibliotheek vormt het belangrijkste onderdeel van de implementatie van de GEOZET enhanced versie.
jQuery en Ext JS worden zonder aanpassingen gebruikt, op OpenLayers en GeoExt zijn aanpassingen doorgevoerd. Deze worden verderop besproken, respectievelijk in de secties OpenLayers en GeoExt.
Voor Ext JS, OpenLayers en GeoExt zijn build profielen opgezet, die ervoor zorgen dat een zo minimaal mogelijke versie van bibliotheek gebruikt wordt, waarin alleen die zaken zitten die gebruikt worden door de GEOZET enhanced versie. De meeste build profielen zijn gebaseerd op jsbuild, meer informatie over jsbuild is te vinden op:
http://github.com/whitmo/jstools
￼
Subversion structuur
Deze beschrijving gaat met name in op het deel van subversion wat van belang is voor de javascript versie, dus niet op algehele structuur.
Op het hoofdniveau zijn de volgende directories van belang:
• src, hierin staan de javascript bronbestanden
• jsbuild, hierin staan de bestanden en scripts om een minified javascript versie te kunnen maken
• geozet-webapp, hierin staat uiteindelijk de code voor de war waarbinnen de javascript versie gaat draaien (onder static/js)
src directory
Onder de src directory bevindt zich de broncode van de Geozet bibliotheek, alsmede de broncode voor 3 overige javascript bestanden (te vinden in een directory genaamd misc), te weten: init.js, settings.js en coreonly.js. De Geozet bibliotheek is qua structuur opgezet analoog aan een gecombineerd model van OpenLayers en ExtJS. De directories die beginnen met een hoofdletter, zoals Control, Format, zijn volgens de OpenLayers conventie. Directories die beginnnen met een kleine letter, zoals widgets en plugins, zijn conform de Ext JS conventie.
jsbuild directory
De jsbuild directory bevat de build profielen voor alle onderliggende componenten. Middels het shell script build-all.sh kunnen alle bestanden gemaakt worden. Het gaat dan om:
1. een build profiel voor Ext JS (te vinden in de directory ext) zodat alleen die delen van Ext JS die daadwerkelijk gebruikt worden in het Geozet.js bestand terecht komen. Aangezien er geen anonymous Ext JS svn toegang is (hiervoor is een abonnement nodig), zijn de benodigde bestanden uit Ext JS 3.2.1 in subversion geplaatst onder ext/lib. Dit gaat om een aantal packages en de jquery adapter.
2. een build profiel voor OpenLayers. OpenLayers 2.9.1 is een via svn:externals opgenomen in subversion. Het build profiel maakt gebruik van de Python build tools van het OpenLayers project, en dus niet van jsbuild, wat gebruikt wordt voor alle overige componenten.
3. een build profiel voor GeoExt. GeoExt 0.7 is via een svn:externals opgenomen in subversion.
4. het full build profiel voegt uiteindelijk alles samen tot 1 bestand genaamd Geozet.js
5. de misc directory, build profielen voor de bestanden init.js, settings.js en coreonly.js
jQuery, de OpenLayers addins LoadingPanel en ScaleBar en de overrides op OpenLayers en GeoExt staat onder full/lib.
geozet-webapp
Onder geozet-webapp/src/main/webapp/static/js/ komen uiteindelijk de javascript bestanden run- time te staan. Het gaat om init.js, settings.js, coreonly.js en Geozet.js. Omdat we settings.js
aanpasbaar willen houden (hierin staat in principe alle configuratie voor de applicatie), is het niet mogelijk om alles in 1 javascript file te packen. De volgorde in de HTML is:
• Geozet.js • settings.js • init.js
OpenLayers
GEOZET is gebaseerd op de standaard OpenLayers bibliotheek versie 2.9.1, met de volgende aanpassingen (deze zijn allemaal opgenomen in het bestand ol_overrides.js):
1. voorkom memory leaks in OpenLayers controls, doordat deze een referentie behouden naar this.div, zie ook: http://trac.openlayers.org/ticket/2850
2. in sommige gevallen vuurt OpenLayers geen loadend event af voor tiles, dit heeft te maken met de volgorde van event handlers, die in IE vrij random is, terwijl OpenLayers uitgaat van een bepaalde volgorde, zie ook: http://trac.openlayers.org/ticket/2806
3. OpenLayers moet geen request afvuren als op het XMLHttpRequest object abort is aangeroepen, zie ook: http://trac.openlayers.org/ticket/2065
4. OpenLayers.Util.createImage is overschreven omdat er alt teksten nodig waren op de img tags ten behoeve van webrichtlijnen
5. Probleem in de Drag handler met document.onselectstart zie ook
http://trac.openlayers.org/ticket/2735
6. Maak het mogelijk dat de overview map control geen box tekent op het niveau waarop heel Nederland zichtbaar is, zie ook: http://trac.openlayers.org/ticket/2761
7. Maak het mogelijk dat een Renderer niet in de OpenLayers namespace zit, zie ook:
http://trac.openlayers.org/ticket/2669
8. Zorg dat de eraseGeometry functie van de Renderer ook het featureId meekrijgt, zie ook:
http://trac.openlayers.org/ticket/2693
9. Implementeer een HTTP GET interface voor het WFS Protocol, zie ook:
http://trac.openlayers.org/ticket/2718
Wanneer OpenLayers wordt geupgrade naar OpenLayers 2.10 dan kunnen de volgende overrides verwijderd worden: 3, 5, 7, 8.
Verder worden de volgende 2 OpenLayers addins gebruikt: • LoadingPanel
• ScaleBar
￼￼￼￼￼￼￼￼
GeoExt
Er wordt gebruik gemaakt van GeoExt 0.7, met 1 aanpassing daarop welke te vinden is in het bestand geoext_overrides.js.
De enige wijziging heeft betrekking op een javascript error bij het reloaden/afsluiten van de pagina in Internet Explorer. Het bijbehorende GeoExt ticket is:
http://trac.geoext.org/ticket/357
￼
Geozet
Viewer
De hoofdklasse van de Geozet bibliotheek is Viewer.js. Deze instantieert de hele applicatie op het moment dat de DOM klaar is. De applicatie bestaat grofweg uit:
• het OpenLayers Map object welke de configuratie voor de kaart bevat
• de popup
• de widget voor de vlakgerichte (overige) bekendmakingen
• de overzichtskaart
• de SelectFeature control welke zorgt voor de aansturing van de popover en popup
• de widget welke de interactie met de geocoder verzorgt (Search)
• het legenda panel (filter opties met checkboxes)
• het kaart panel
• de panzoombar Control
De Geozet bibliotheek bevat 2 controls, te weten: Geozet.Control.ScaleBar en Geozet.Control.Click. De eerste is afgeleid van de OpenLayers addin OpenLayers.Control.ScaleBar, maar kent een aantal aanpassingen ten behoeve van de specifieke layout eisen van Geozet.
De control Geozet.Control.Click heeft een OpenLayers.Handler.Click waarop een functie gehangen kan worden. In het Geozet geval is dat een functie om de popup te sluiten als er in de kaart geklikt wordt.
Format
De Format directory bevat de applicatie code om met een OpenLS service te kunnen communiceren. Dit gaat zowel om het opstellen van de POST requests als het parseren van de responses. Dit gaat dus het geocoderen. De widget Geozet.Search maakt gebruik van deze klassen voor de communicatie met de PDOK geocoder.
￼
Renderer
Normaal gesproken worden vector lagen in OpenLayers middels 1 van de standaard renderers weergegeven in de browser. Dit zijn: VML, SVG en Canvas.
Omdat het Geozet project strenge eisen heeft aan accessbility, is er voor gekozen om een eigen renderer te schrijven, welke anchor tags in de DOM wegschrijft met daarin fysieke image tags. Op deze manier zijn alle features middels toetsenbord benaderbaar. De Geozet.Renderer.Anchor is de klasse die dit mogelijk maakt.
De representatie is verschillend voor cluster iconen en normale features.
Hieronder volgt de HTML representatie van een normaal feature:
<a title="Prinses Irenelaan 5 (11 augustus 2010) - aanvraag
bouwvergunning (Wonen en leefomgeving)" href="#"
id="OpenLayers.Feature.Vector_128" class="" style="left: 168px; top:
189px;"><img alt="Wonen en leefomgeving" src="static/img/wonen.png"></a>
Het gaat dus om een anchor met in het title attribuut dezelfde tekst als die in de popover getoond wordt. De id van het anchor is een referentie naar het bijbehorende OpenLayers.Feature.Vector object. Dit anchor wordt door de Renderer gepositioneerd. Het anchor bevat een fysiek image, dit omdat er middels css problemen waren om een print versie te maken in IE6 en IE7. De enige manier om dit cross-browser voor mekaar te krijgen was een fysieke <img> tag gebruiken.
Een cluster feature wordt alsvolgt in de DOM gerepresenteerd:
<a title="4 bekendmakingen. Op deze locatie zijn meerdere bekendmakingen"
href="#" id="OpenLayers.Feature.Vector_464" class="cluster-1"
style="left: 274px; top: 250px;"><img alt="Meerdere bekendmakingen"
src="static/img/cluster-1.png"><span>4</span></a>
Een cluster icoon heeft dus naast de DOM structuur van een normaal feature nor een span element na het <img> zitten, waarin het aantal subfeatures staat. Dit is dus als het ware het label van het betreffende feature. De class van de anchor zorgt voor een proportionele grootte van de clusters op basis van het aantal subfeatures. Het aantal posities van het aantal subfeatures bepaalt de waarde van cluster-X, dus bij 129 subfeatures wordt de class cluster-3.
De Anchor Renderer is alleen in staat om punt features te tekenen. Voor server-side cluster lagen is de StyleMap alsvolgt gedefinieerd:
            styleMap: new OpenLayers.StyleMap(
                {
                    'default': {
                        cluster: true,
                        serverside: true,
                        cssClass: "cluster",
                        label: "${totaal_aantal}"
} }
)
Dit betekent dus dat voor deze features style.cluster true is, en dat de Renderer op basis daarvan de juiste weergave kan kiezen. De cssClass verwijst naar de categorie van het betreffende feature, en is dus in feit de key in Geozet.config.classificationInfo. Label bepaalt welk attribuut van het feature gebruikt wordt voor de weergave van de labels (aantallen subfeatures). Middels style.serverside
worden server-side clusters onderscheiden van client-side clusters. Dit is nodig omdat server-side clusters van 1 legitiem zijn, terwijl client-side clusters van 1 niet voor mogen komen, die moeten dan de representatie krijgen van het onderliggende subfeature.
De StyleMap voor de bekendmakingen met een punt locatie ziet er alsvolgt uit:
    styleMap: new OpenLayers.StyleMap(
        {
            'default': {
                cssClass: "${categorie}",
                label: "${count}",
                popupActive: "${active}"
} }
)
Dit betekent dat het attribuut categorie gebruikt wordt om te bepalen welk image gebruikt moet worden voor de representatie van het feature. Het attribuut count wordt gebruikt voor labels bij client-side clusters, en popupActive geeft aan of een feature momenteel een popup heeft open staan. Er kan maximaal 1 feature zijn met een openstaande popup. Het active attribuut wordt vanuit Geozet.Popup aangestuurd.
Het toepassen van de Anchor Renderer op een OpenLayers.Layer.Vector gaat alsvolgt:
new OpenLayers.Layer.Vector(null, {
    ..
    renderers: [Geozet.Renderer.Anchor],
    rendererOptions: {
        iconSize: Geozet.config.iconSize,
        imgPath: Geozet.config.imgPath,
        classificationInfo: Geozet.config.classificationInfo
} }
De Renderer verwacht dus de volgende opties mee te krijgen:
• iconSize, een object met de image sizes per categorie, bijvoorbeeld cluster-3 is 31 bij 31 pixels
• imgPath, de relatieve url waarop de images te vinden zijn, in zowel png als gif vorm (gif ten behoeve van IE6)
• classificationInfo: een object met per categorie een beschrijvende titel (label)
Strategy
In OpenLayers termen bepalen strategies hoe de communicatie met de service verloopt, normaal gesproken om data op te halen. Echter strategies kunnen ook voor andere doeleinden ingezet worden, bijvoorbeeld om features te sorteren in een bepaalde volgorde voordat deze worden toegevoegd aan de kaartlaag.
De Geozet bibliotheek bevat 4 custom strategies:
1. Cluster, dit is een aangepaste versie van OpenLayers.Strategy.Cluster, voor client-side clustering;
2. ServerSideCluster, deze strategy zorgt ervoor dat de aantallen (labels) in de server-side clusters kloppen met de filters;
3. Sort, deze strategy zorgt ervoor dat de features in een logische volgorde de kaartlaag binnen komen, en dan vervolgens in die logische volgorde getekend worden, zodat de TAB volgorde logisch is bij het bedienen van de applicatie middels toetsenbord.
4. ThemeVisibility, deze zorgt ervoor dat features die niet beantwoorden aan de lijst met filters een style object krijgen met display “none”, zodat de Renderer weet dat deze niet getekend hoeven te worden, en zodat de Cluster strategy weet dat deze features niet meegenomen moeten worden in de optelling.
Een belangrijk punt om op te merken is het feit dat er binnen deze applicatie gekozen is om middels style.display “none” aan te geven dat features tijdelijk niet meedoen. Dit is een andere benadering dan de in OpenLayers 2.10 geïntroduceerde OpenLayers.Strategy.Filter, welke features in een soort van cache bewaart, en dus alleen de features doorlaat die ook daadwerkelijk aan het filter voldoen. In een toekomstige versie van de Geozet viewer zou deze Filter strategy ingezet kunnen worden, er zijn echter op het moment van schrijven nog bekende problemen wanneer de Filter strategy met de Cluster strategy gecombineerd wordt, welke niet eenvoudig oplosbaar zijn en een behoorlijke ontwikkelinspanning vergen. Echter de gekozen oplossing in OpenLayers 2.10 is wel een stuk zuiverder dan de gekozen Geozet oplossing, en verdient dus uiteindelijk wel de aanbeveling.
Plugins
In de plugins directory bevindt zich 1 klasse, te weten de ResizeMap plugin. Dit is een anchor rechtsbovenin de kaart om de kaart te vergroten. Wanneer de kaart vergroot is, luistert deze ook naar browser resize events om zichzelf aan te passen.
Widgets
De widgets directory van de Geozet bibliotheek bevat 5 klassen:
• Legend, dit is de filter sectie van de applicatie om categorieën aan en uit te zetten;
• PanZoomBar, dit is de component linksboven op de kaart met knoppen om in- en uit te zoomen en de kaart te verschuiven, alsmede een ZoomSlider;
• Popup, deze widget bevat de code voor zowel de popover als de popup;
• Search, bevat alle interactie met de PDOK geocoder middels de twee zoekformulieren van
de applicatie;
• Vlakgericht, de widget welke de Java servlet aanroept om de vlakgerichte bekendmakingen op te halen op basis van de huidige extent van de kaart, en de resultaten te presenteren in een lijstvorm.
Overige javascript bestanden
Init.js
Dit bestand bevat de applicatie code om de containers aan te maken binnen de DOM, zoals de containers voor de copyright tekst en de schaalbalk. De code van dit bestand kan reeds uitgevoerd worden voor de DOM klaar is.
Coreonly.js
Dit is een stukje javascript om vanuit de core versie naar de enhanced versie te kunnen gaan.
Settings.js
Dit is een belangrijk bestand, maar daarin alle settings voor de applicatie. Deze paragraaf zal deze instellingen toelichten. Het namespace prefix van de instellingen (Geozet.config) is weggelaten in onderstaande tabel.
￼￼Instelling ￼ ￼ ￼ Toelichting
￼￼￼imgPath De relatieve url naar de directory waarin de images te vinden zijn die gebruikt moeten worden voor de features
￼￼￼bekendmakingenWFS De online resource van de Web Feature Service welke de bekendmakingen feature types serveert
￼￼￼WMSC De online resource van de WMS-C service voor de achtergrondkaart
￼￼￼gazetteer De online resource van de PDOK geocoder
￼￼￼vlakgerichteBekendmakingenService De online resource van de servlet van de geozet webapp om de vlakgerichte bekendmakingen op te zoeken
￼￼￼classificationInfo
Een object met als keys de categorie uit de Thema Indeling Overheid.nl. De onderliggende objecten hebben een displayClass, dat was de css klasse die gebruikt moet worden door de legenda, en een label, wat de omschrijving geeft welke te gebruiken is in de legenda en in de popup. Als showCheckbox false is, dan betekent dit dat er geen checkbox getoond moet worden voor het betreffende item.
￼￼￼popupAttributes Een mapping voor attributen welke in de popup gebruikt worden, zodat flexibel omgegaan kan worden met eventuele
datamodel wijzigingen.
￼￼￼templates
Een object met Ext.Template of Ext.XTemplate objecten welke gebruikt worden om HTML op te bouwen in de popover, popup en de vlakgerichte bekendmakingen widget. Normaal gesproken wordt een template aangeroepen middels de functie applyTemplate, welke als argument een object meekrijgt. Als in de template dan iets staat als {foo} en het object bevat een property foo, dan wordt de waarde daarvan gebruikt.
￼￼￼iconSize Een object met de grootte van de images, o.a. om om te kunnen gaan met de proportionele cluster symbolen
￼￼￼legendUlCls De css klasse die op de <ul> van de legenda gebruikt moet worden.
￼￼￼attributionDiv De identifier van de div die gebruikt moet worden om de
￼￼￼copyright in te tonen middels OpenLayers.Control.Attribution
￼￼￼overviewDiv De identifier van de div die gebruikt moet worden om de overzichtskaart in te tonen.
￼￼￼overview Een object met opties welke meegegeven moeten worden aan de constructor van OpenLayers.Control.OverviewMap.
￼￼￼scaleBar Een object met opties welke meegegeven moeten worden aan de constructor van Geozet.Control.ScaleBar.
￼￼￼map Een object met opties welke meegegeven moeten worden aan de constructor van OpenLayers.Map.
￼￼￼mapPanel Een object met opties welke meegegeven moeten worden aan de constructor van het GeoExt.MapPanel.
￼￼￼backgroundLayer Dit is het OpenLayers.Layer object wat gebruikt moet worden als achtergrondkaart.
￼￼￼clusterLayer Een object met opties voor de vector laag welke gebruikt wordt per cluster categorie, dus op provincie, gemeente en
wijk niveau.
￼￼￼BekendmakingenLayer Een object met opties voor de vector laag op het diepste niveau.
￼￼￼mapDiv De identifier van de div waarin de kaart getoond moet worden.
￼￼￼legendDiv De identifier van de div waarin de legenda getoond moet worden.
￼￼￼panZoomBarDiv De identifier van de div waarin de panzoombar getoond moet worden.
￼￼￼panZoomBarOptions Opties om mee te geven aan de constructor van de PanZoomBar.
￼￼￼clusterZoom Een object met zoom levels waar heen gezoomd moet worden als iemand op een server-side cluster klikt.
￼￼￼zoomScale Een object met zoom levels waar heen gezoomd moet worden als een adres gevonden is.
￼￼￼mapAutoHeight Moet de hoogte van de kaart uitvullen?
￼￼￼mapAutoWidth Moet de breedte van de kaart uitvullen?
￼￼￼staticMapSize De minimum breedte en hoogte van de kaart in pixels.
￼￼￼sortHeight Bij het sorteren worden features ingedeeld in rijen van X pixels. sortHeight bepaalt de hoogte van de rijen.
￼￼￼urlitems Parameters uit de url (voor de vriendelijke urls) in volgorde van belangrijkheid
￼￼￼containers Een object met keys per containers en een boolean waarde die aangeeft of bepaalde elementen van de viewer wel of niet
zichtbaar moeten zijn.
￼￼￼coreOnly Url naar de core versie.
￼Tabel 1 Een overzicht van de gebruikte instellingen in de enhanced versie.
OpenLayers.Lang.nl in settings.js bevat de language dictionary voor alle strings in de Graphical User Interface. De keys van de dictionary dienen nooit gewijzigd te worden, de values kunnen desgewenst aangepast worden.
