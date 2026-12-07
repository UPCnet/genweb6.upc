Changelog
=========


1.44 (unreleased)
-----------------

- Nothing changed yet.


1.43 (2026-12-07)
-----------------

* [FIX] Dependabot: websocket-driver 0.7.5 → 0.8.3 y cross-spawn 7.0.6 → 7.1.2 (alertas #80-#87) [Iago López]

1.42 (2026-12-04)
-----------------

* [UPD] Imagenes con el nuevo color corportativo [Iago López]
* [FIX] Accesibilidad: pie de contacto sin role="contentinfo" duplicado y botones de cerrar traducidos [Iago López]
* [FIX] Accesibilidad (WCAG 2.2 AA): avisos de ventana nueva y etiquetas de formularios [Iago López]
  - Aviso «s'obre en una finestra nova» en el pie de contacto (Directori UPC) y en Notícies UPC; el icono de enlace externo ya no es un enlace vacío.
  - Formularios internos (crear Genweb, paquetes, utilidades) con etiquetas y sin identificadores repetidos.
* [FIX] Panel UPC: no truncar el idioma de los correos de contacto al guardar [Iago López]
  Desde collective.z3cform.datagridfield 3.0.1 la columna Choice del datagrid
  llega ya convertida a string y no como lista; el [0] dejaba 'c' en vez de 'ca'
  y fallaba con ConstraintNotSatisfied. Solo se desempaqueta si llega como lista.

1.41 (2026-11-16)
-----------------

* [ADD] Google Maps API Key in contact settings to use Maps Embed API [Clàudia Andreu]

1.40 (2026-11-02)
-----------------

* Merge remote-tracking branch 'origin/develop' [pmarinas]
* [FIX] Actualizar dependencias npm para cerrar alertas de Dependabot [Iago López]
*  [Iago López]
* Acotar overrides a la versión mayor que esperan grunt (js-yaml 3) y [Iago López]
* postcss (nanoid 3), y subir los mínimos a las versiones parcheadas. [Iago López]
* [UPD] Cambiar URL SSO [Iago López]

1.39 (2026-07-15)
-----------------

* [FIX] Add accessible names to footer social links and upcnews icon (WCAG 1.12) [Clàudia Andreu]
*  [Clàudia Andreu]
* Replace empty icon links with descriptive visually-hidden text and a [Clàudia Andreu]
* decorative external-url span in the UPC news portlet. [Clàudia Andreu]
* [FIX] Move social networks heading from CSS to HTML fieldset [Clàudia Andreu]
*  [Clàudia Andreu]
* Replace ::before content in the UPC control panel with a translatable [Clàudia Andreu]
* fieldset label and style the rendered h2, per accessibility audit 1.6. [Clàudia Andreu]

1.38 (2026-04-21)
-----------------

* [UPD] Registrar iconos que se usan en los tipos de contenido creados [Iago López]
* [ADD] Crear vista export-packets-json para extraer todos los contenidos packet de tipo reserca en un json [Iago López]
* [UPD] Retirar cambio de filtrar como el Tiny contenido existentes [Iago López]

1.37 (2026-04-07)
-----------------

* [UPD] Peticiones a grau y masters añadir url desde donde se llama [Iago López]
* [UPD] Contenidos existentes añadir filtro de safe_html_transform, ahora se tiene en cuenta la configuracion de filter-controlpanel [Iago López]

1.36 (2026-02-11)
-----------------

* [FIX] npm audit [Iago López]

1.35 (2026-01-28)
-----------------

* [ADD] Añadir setup metadades [Iago López]

1.34 (2025-11-25)
-----------------

* [RENDIMIENTO] List meta tags comentar la llamada a getMemberInfo para evitar consultas LDAP innecesarias [Pilar Marinas]
* [UPD] Cambiar permiso para ver la vista configure [Iago López]

1.33 (2025-11-14)
-----------------

* [FIX] Add .DS_Store a gitignore [Pilar Marinas]
* [UPD] Actualizar correos a donde se envian las peticiones de evento para la UPC [Iago López]

1.32 (2025-09-12)
-----------------

* [FIX] title iframe contact map [Iago López]

1.31 (2025-07-01)
-----------------

* [UPD] Cambiar URL CAS [«Iago]
* [UPD] SEO title + description [«Iago]

1.30 (2025-06-18)
-----------------

* [UPD] Subir timeout de 2 a 5 en los contenidos existentes [«Iago]

1.29 (2025-06-03)
-----------------

* [FIX] Continguts existents - donde llamamos el BeautifulSoup [«Iago]
* [UPD] Traducciones contenido existente [«Iago]
* [UPD] reduced timeout and [ADD] user feedback for empty response [Clàudia Andreu]

1.28 (2025-03-26)
-----------------

* [UPD] Cambiar literales [Iago López]

1.27 (2025-03-25)
-----------------

* [UPD] Cambiar literal pie contacto, dónde [Iago López]
* [FIX] .po [Iago López]
* [MERGE] branch upc_controlpanel_changes [Iago López]
* [UPD] contact feedback message [Clàudia Andreu]
* [UPD] Estilos + literales upc controlpanel [Iago López]
* [UPD] Literales contenido UPC [Iago López]
* [UPD] Reorganizar y cambiar literales controlpanel contacto [Iago López]

1.26 (2025-03-10)
-----------------

* [UPD] SSO PRE condition [Iago López]

1.25 (2025-03-07)
-----------------

* [ADD] default logo_alt and logo_url for en and es [Clàudia Andreu]

1.24 (2024-12-10)
-----------------

* [ADD] SEO behavior [Iago López]

1.23 (2024-07-17)
-----------------

* [UPD] Cambiar traduccion footer [Iago López]

1.22 (2024-06-19)
-----------------

* Added configure message on contingut upc [ruben.padilla.mateu]

1.21 (2024-05-28)
-----------------

* Merge branch 'master' of github.com:UPCnet/genweb6.upc [ruben.padilla.mateu]
* FIX html on site titles and set correct recipients [ruben.padilla.mateu]

1.20 (2024-05-28)
-----------------

* FIX Get site title [ruben.padilla.mateu]
* Merge branch 'master' of github.com:UPCnet/genweb6.upc [ruben.padilla.mateu]
* Simplify email message building [ruben.padilla.mateu]

1.19 (2024-05-27)
-----------------

* Merge branch 'master' of github.com:UPCnet/genweb6.upc [ruben.padilla.mateu]
* FIX send richtext from the event [ruben.padilla.mateu]

1.18 (2024-05-22)
-----------------

* Merge branch 'master' of github.com:UPCnet/genweb6.upc [ruben.padilla.mateu]
* FIX image being None [ruben.padilla.mateu]

1.17 (2024-05-22)
-----------------

* Some minor changes [ruben.padilla.mateu]
* FIX images not being setted in the created event [ruben.padilla.mateu]
* Added event creation on webupcpre [ruben.padilla.mateu]
* Added event creator class [ruben.padilla.mateu]

1.16 (2024-04-08)
-----------------

* [UPD] Cambiar permiso visualización viewlet enviar a agenda UPC [Iago López]

1.15 (2024-03-07)
-----------------

* [FIX] packet timeout error [Iago López]
* [ADD] Viewlet enviar evento a la agenda UPC [Iago López]
* [UPD] Cambiar posicion contentleadimage [Iago López]

1.14 (2024-02-20)
-----------------

* [UPD] viewlets.xml [Iago López]
* [UPD] Literal [Iago López]

1.13 (2024-01-31)
-----------------

* [Fix] Traducció - Directorio UPC [Iago López]
* [FIX] viewlet contacto solucionar que no se viera el contacto personalizado cuando un objeto no tiene bien puesto el idioma [Iago López]
* [FIX] viewlet contacto solucionar que no se viera el contacto personalizado cuando un objeto no tiene bien puesto el idioma [Iago López]
* [FIX] Codificación mensaje contact [Iago López]

1.12 (2024-01-15)
-----------------

* Add IDexteritySchema a nuestros contenidos para que si hay imagen haga del plone.app.caching.purge.py el purge class ScalesPurgePaths [Pilar Marinas]

1.11 (2024-01-09)
-----------------

* fix_record_upc [Pilar Marinas]
* [UPD] View get_controlpanels_settings - Mejora de control de errores [Iago López]

1.10 (2023-12-18)
-----------------

* [ADD] View get_controlpanels_settings [Iago López]

1.9 (2023-12-04)
----------------

* Comentar ram.cache porque la hace por zcX y el resto tiene datos incorrectos y añadir purge_all varnish [Pilar Marinas]

1.8 (2023-11-24)
----------------

* [UPD] viewlets.xml [Iago López]

1.7 (2023-11-23)
----------------

* [FIX] Cache signatura footer [Iago López]

1.6 (2023-11-20)
----------------

* Posición viewlet genweb.important [Iago López]

1.5 (2023-11-13)
----------------

* Más espacio para el menu superior [Iago López]
* [FIX] No mostrar un punto si no funciona https://bus-soa.upc.edu/SCP/ [Iago López]

1.4 (2023-10-27)
----------------

* Activar viewlet plone.analytics [Pilar Marinas]

1.3 (2023-10-10)
----------------

* Añadir nombre de la unidad en el contacto [Iago López]
* [FIX] Que no pete el contacto si no informan bien un icono [Iago López]
* Cambios contacto [Iago López]
* FIX traducción [Iago López]

1.2 (2023-09-21)
----------------

* setuphandlers [Iago López]

1.1 (2023-09-20)
----------------

* [UPD] setuphandlers [Iago López]
* Fix grunt issues [Ruben Padilla Mateu]
* [FIX] Grunt issues [Ruben Padilla Mateu]

1.0 (2023-09-07)
----------------

- Initial release.
  []
