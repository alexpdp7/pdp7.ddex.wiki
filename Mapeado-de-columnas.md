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
* TRACK LENGHT
* RELEASE CATALOGUE NUMBER
* LABEL (lo saco del track, es un poco turbio porque está en unos detalles territoriales, lo saco del primer territorio que me sale en el track). 
<LabelName>Blanco y Negro Music</LabelName>
* GENRE (lo saco del track como el label. Puede haber varios, los junto con comas)
* TRACK NUMBER: según el orden del XML
* PRODUCTION YEAR. El production year lo marca el ISRC. Son las posiciones 6 y 7 del código ISRC. Lo ideal sería aislar estos dos número y añadir un 19 ó un 20. Lo ideal sería: Si las posiciones 67 son inferiores a 30, entonces 20, sino 19. 
Por ejemplo: NLF711709442= 2017
* PARENTAL ADVISORY: He cogido que si es 'NotExplicit' ponga "No", y para todo lo demás "Yes" (porque hay más tipos)
* UPC CODE: hace falta con el EAN? Se duplica el EAN y el UPC

# Columnas que me faltan

Ver https://github.com/alexpdp7/pdp7.ddex/projects/1

* TITLE LANGUAGE
* RELEASE PRICE: NO aparece en el DDEX
* TRACK PRICE: NO aparece en el DDEX
* SAMPLE START INDEX: 
```
<PreviewDetails>
<StartPoint>0.000</StartPoint>
<Duration>PT30S</Duration>
```
* ARTIST DISPLAY: No aparece en el DDEX

* BUNDLE: No aparece en el DDEX
