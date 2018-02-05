Sacado del Excel de ejemplo que me pasaste, de la pestaña digital.

# Columnas que creo que tengo

* TRACK TITLE
* VERSION (del track, entiendo; subtitle en DDEX)
* RELEASE TITLE
* PRIMARY ARTIST: busco *1* main artist en el DDEX
* FEAT. ARTIST: junto todos los featured artists del DDEX
* AUTHORS: idem
* COMPOSER: idem
* ISRC CODE
* EAN
* GRID: No es necesario
* TRACK LENGHT
* RELEASE CATALOGUE NUMBER
* LABEL (lo saco del track, es un poco turbio porque está en unos detalles territoriales, lo saco del primer territorio que me sale en el track). 
<LabelName>Blanco y Negro Music</LabelName>
* GENRE (lo saco del track como el label. Puede haber varios, los junto con comas)

# Columnas que me faltan

* TRACK NUMBER: no lo veo por ningún lado... por el orden en el XML? Si
* VOLUME: tampoco lo veo; No te preocupes, el valor siempre será 1
* REMIXER: el XML de ejemplo que me has pasado no tiene... no sé si tienes alguno con remixer para que vea qué rol DDEX le ponen. Te mando uno por email; Recuerdo que se podían adjuntar archivos pero no recuerdo como.
* PRODUCTION YEAR. El production year lo marca el ISRC. Son las posiciones 6 y 7 del código ISRC. Lo ideal sería aislar estos dos número y añadir un 19 ó un 20. Lo ideal sería: Si las posiciones 67 son inferiores a 30, entonces 20, sino 19. 
Por ejemplo: NLF711709442= 2017
* PRODUCTION OWNER
<PLineText>
Armin Audio B.V. under exclusive license to Armada Music B.V
* COPYRIGHT OWNER
<PLineText>
Armin Audio B.V. under exclusive license to Armada Music B.V

Siempre es: Siempre es: buscar 'license'; Si aparece, es lo que queda a la derecha de 'license to'; Si no, el valor que aparece (Blanco y Negro Music, Blanco y Negro Latino, Blanco y Negro Pop...)

* TRACK TYPE: Obviarlo
* LYRICS LANGUAGE:
<LanguageOfPerformance>en</LanguageOfPerformance> 
* TITLE LANGUAGE
* PARENTAL ADVISORY: <ParentalWarningType>NotExplicit</ParentalWarningType> En el metadata aparece como Y/N. Supongo que en los DDEX aparecerá como 'NotExplicit' y 'Explicit'. Debería ser No y Yes respectivamente.
* TERRITORIES TO DELIVER
Este es el Territory Code.Se debe aplicar a todos los tracks del release.

<ReleaseDeal>
<DealReleaseReference>R0</DealReleaseReference>
<Deal>
<DealTerms>
<CommercialModelType>PayAsYouGoModel</CommercialModelType>
<Usage>
<UseType>PermanentDownload</UseType>
</Usage>
<TerritoryCode>AD</TerritoryCode>
<TerritoryCode>BR</TerritoryCode>
<TerritoryCode>BZ</TerritoryCode>
<TerritoryCode>CR</TerritoryCode>
<TerritoryCode>ES</TerritoryCode>
<TerritoryCode>GT</TerritoryCode>
<TerritoryCode>HN</TerritoryCode>
<TerritoryCode>MX</TerritoryCode>
<TerritoryCode>NI</TerritoryCode>
<TerritoryCode>PA</TerritoryCode>
<TerritoryCode>SV</TerritoryCode>


* RELEASE PRICE: NO aparece en el DDEX
* TRACK PRICE: NO aparece en el DDEX
* PUBLISHER
<PartyName>
<FullName>BNO Music Publishing</FullName>
</PartyName>
<IndirectResourceContributorRole>MusicPublisher</IndirectResourceContributorRole>
</IndirectResourceContributor>
<IndirectResourceContributor>
<PartyName>
<FullName>BMG Platinum Songs/Soundish</FullName>
</PartyName>
<IndirectResourceContributorRole>MusicPublisher</IndirectResourceContributorRole>
</IndirectResourceContributor>
<IndirectResourceContributor>
<PartyName>
<FullName>Cumbee Publishing</FullName>
</PartyName>
<IndirectResourceContributorRole>MusicPublisher</IndirectResourceContributorRole>
</IndirectResourceContributor>
<IndirectResourceContributor>
<PartyName>
<FullName>Kid Kite Publishing</FullName>
</PartyName>
<IndirectResourceContributorRole>MusicPublisher</IndirectResourceContributorRole>
</IndirectResourceContributor>
<IndirectResourceContributor>
<PartyName>
<FullName>Gadfly Songs</FullName>
</PartyName>
<IndirectResourceContributorRole>MusicPublisher</IndirectResourceContributorRole>
</IndirectResourceContributor>
<IndirectResourceContributor>
<PartyName>
<FullName>Nimra Music</FullName>
</PartyName>

* DIGITAL RELEASE DATE
<OriginalReleaseDate>2017-09-08</OriginalReleaseDate>
<OriginalDigitalReleaseDate>2017-09-08</OriginalDigitalReleaseDate>
* PHYSICAL RELEASE DATE
<OriginalReleaseDate>2017-09-08</OriginalReleaseDate>
<OriginalDigitalReleaseDate>2017-09-08</OriginalDigitalReleaseDate>
* SAMPLE START INDEX: 
<PreviewDetails>
<StartPoint>0.000</StartPoint>
<Duration>PT30S</Duration>
* UPC CODE: hace falta con el EAN? Se duplica el EAN y el UPC
* TRACK CATALOGUE NUMBER: 
<CatalogNumber Namespace="Blanco y Negro Music">MX 3451RRDJ</CatalogNumber>
* P LINE
<PLineText>
Armin Audio B.V. under exclusive license to Armada Music B.V
</PLineText>
</PLine>
* ARTIST DISPLAY: No aparece en el DDEX
* BUNDLE: No aparece en el DDEX