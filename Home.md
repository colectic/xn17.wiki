# Releases


## v1.8.0-19.06.07
* Canvi del link del botó "Publica un esdeveniment" al block del filtres de la pàgina d'Agenda.
* Modificat l'ample de la columna de la newsletter, sent ara del 100% amb un mínim de 295px
* Fixat l'ample de la columna dreta a 295px.
* Forçat l'ample de la imatge de dos banner a la newsletter d'Actualitat.
* Actualitzat l'enllaç del banner de Voluntariat a la newsletter.
* Afegit un codi custom al hook_preprocess_html() per afegir una nova class al body, entre dues dates definides (Dia Mundial de la Dona)
* Afegits els estils SCSS necessaris per afegir un llacet lila al costat del logotip de XN.

## v1.7.2-19.02.28
* Fix mides caixes home i opinió
* Fix mida destacats home

## v1.7.1-19.02.06
* CSS de filtre "en línia" a l'agenda

## v1.7-19.02.05
* **Nova versió responsive**
* Afegit enllaç extern als monogràfics de portada
* Modificat el banner de la pàgina de FAQs
* Correcció d'un enllaç al butlletí "A l'Abast".

## v1.6-18.12.12
* Afegits estils CSS per als headings inserits dins el cos del articles de notícies i de recursos.

## v1.5-18.12.11
* Revert estils de bloc d'opinio. Amagat modul wewbinar_mails
* Corregits alguns desperfectes a la maquetació mobile de la Home.
* Corregit el responsive (< 480px) de la portada.
* Des del calendari de la Home, t'envia a la pàgina d'Agenda amb la data que has selccionat prèviament i fa un auto-submit
* Refactorització de l'arxiu xn17.script.js
* Desenvolupats novament els menús fixes i el que hi ha com a capçalera de les pàgines, amb suport de cookies i funcionant en qualsevol escenari.
* Canviat el plantejament del menús fixes i el seu funcionament.
* Dos contenidors ocults a la page.tpl en comptes de només un. D'aquesta manera estalviem fer appendTo's quan s'està fent scroll a la pàgina i el codi és més senzill.
* Afegit suport d'estat de menu per cookies.
* Versió final dels nous menús, sense suport de cookies pels estats (desplegat/replegat).
* Implementat els menus de Noticies & Recursos a pàgines interiors.
* Afegits estils pel botó d'edició de l'Entitat.
* Corregit un margin-bottom que feia que el footer quedés separat del final del document.
* Corregit l'intercanvi entre el menú Notícies i el menú Recursos a la Homepage

## v1.4-18.10.30
* Afegit opinió a la home
* Corregit des de zero el CSS de la capçalera de cada pàgina (front & not-front, collapsed & expanded, block & pane).
* Afegit codi que controla el submenu quan està muntat en un pane en comptes d'un block.
* Corregit el funcionament del toggler del menu del subportals.
* Feta la nova maquetació de la pàgina de webinars i dels formularis d'inscripció a webinars.
* Creat un nou formulari d'inscripció a un webinar
* Afegit un nou camp d'imatge a la BBDD per afegir la imatge d'inscripció com a capçalera de la pàgina.
* Modificacions fetes als estils de les pàgines d'Agenda.

## v1.3-18.10.08 
* Fix per forçar l'ample de les imatges del carrusel de la Home a omplir el 100% de l'ample disponible.

## v1.2-18.10.08 
* Maquetaciò de les pàgines d'Entitats, Agenda d'Entitats i Notícies d'Entitats.
* Maquetació de la pàgina de Webinars.
* Corregit el funcionament en el desplegament i repleglament del menù principal.
* Afegit link a Butlletins al footer, header (àrea de les xarxes socials) i al menù principal.

## v1.1-18.09.28 
* Re-importats els estils de CSS

## v1.0-18.09.28 
* Modificada pàgina d'entitats i publica