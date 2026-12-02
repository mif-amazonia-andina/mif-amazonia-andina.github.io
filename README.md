# Andean Amazon IFM Networks · Redes MIF Amazonía Andina

**Mapping of Integrated Fire Management stakeholder networks in Bolivia, Colombia, Ecuador and Peru**
**Mapeo de redes de actores del Manejo Integral del Fuego en Bolivia, Colombia, Ecuador y Perú**

**Version / Versión 1.1** · Bilingual / Bilingüe (ES · EN) · Output 1.1 / Producto 1.1 · AMAZONIA+ Programme / Programa AMAZONIA+

🌐 **Interactive viewer / Visor interactivo:** <https://mif-amazonia-andina.github.io/>

[English](#english) · [Español](#espanol)

---

<a id="english"></a>

## English

### About

*Andean Amazon IFM Networks* is an interactive viewer that maps the stakeholders involved in Integrated Fire Management (IFM) and wildfires in the Amazon regions of Bolivia, Colombia, Ecuador and Peru. It shows who funds, who implements and who is involved in the legal instruments in force and in international cooperation projects and initiatives.

Stakeholders from other countries are also shown when they appear in the sources, but the analysis focuses on the four countries named above.

The viewer was developed as Output 1.1 (Activity 1.1.1.2), “Development of network mapping in the four intervention countries through consultancy services”, under the AMAZONIA+ programme.

### Data at a glance

| Indicator | Value |
|---|---|
| Cooperation projects and initiatives | 196 |
| Legal and policy instruments in force | 24 |
| Stakeholders identified | 565 |
| Stakeholder–project or instrument links | 1,237 |
| Geographical scope | 4 countries plus the pan-Amazonian scope |

### Sections of the viewer

| Section | Content |
|---|---|
| **Home** | Overview, key figures, access to each section and a gallery of wildfires in the Andean Amazon. |
| **Projects and initiatives** | International cooperation projects and initiatives with their funders, implementers and partners. They can be filtered by country, stakeholder type, role, status, repository and start year. |
| **Legal instruments** | The 24 instruments in force, the stakeholders they mention, the articles that involve each one and a brief description of its role. |
| **Comparison** | Compares the stakeholders in the regulatory framework with those in international cooperation. |
| **Find a stakeholder** | Search for an institution to see the projects, initiatives and legal instruments in which it participates. |
| **Wildfires (ACTO)** | Embeds the Virtual Situation Room of the Amazon Regional Observatory (ARO) of the Amazon Cooperation Treaty Organization (ACTO). It has dashboards on burned area, VIIRS active fire detections and air quality. This is external content, displayed as published by ACTO. |
| **About** | Description, methodology, classification, notes, institutional framework, image credits, authors and citation. |

### Methodology

The information was compiled through three complementary sources:

1. **Review of international cooperation repositories.** IFM-related cooperation projects and initiatives were identified in the project registries and databases of:
   - International Aid Transparency Initiative (IATI)
   - Total Official Support for Sustainable Development (TOSSD)
   - Green Climate Fund (GCF)
   - Global Environment Facility (GEF)
   - Inter-American Development Bank (IDB)
   - Food and Agriculture Organization of the United Nations (FAO)
   - Amazon Cooperation Treaty Organization (ACTO)
2. **Request for information to stakeholders.** Institutions involved in IFM in the Amazon regions of the four countries were invited to submit their projects, initiatives and programmes for 2015–2026, together with the stakeholders involved. They could use either of two routes:
   - an online form, with support from the Universidad San Francisco de Quito (USFQ);
   - an Excel template, completed independently.

   In both cases, supporting documents were requested for each project. The request was disseminated through an infographic, which is reproduced in the *About* section, and **is now closed**. Records provided by institutional informants are marked “(institutional informant)” in the viewer.
3. **Review of legal instruments.** The 24 legal and policy instruments in force were identified in FAOLEX, the legislative and policy database of FAO.

**Selection of projects and initiatives.** A total of 1,043 unique records were screened: 1,022 from the seven repositories (ACTO 501, TOSSD 233, IATI 217, GCF 38, FAO 20, IDB 12 and GEF 1) and 21 provided by seven institutional informants. Each record was assessed against three criteria:
- **Thematic:** the record describes an IFM or wildfire project or initiative. Incidental mentions of fire (burns, structural or urban fires, waste burning, figurative expressions) were excluded.
- **Geographical:** the project is implemented in the Andean Amazon region of Bolivia, Colombia, Ecuador or Peru, or has a regional or global scope that includes these countries or relates to the Amazon. Records located only in other countries (including the Brazilian Amazon), with no country, or outside the Amazon region (the Chocó, the páramo or the Quito area) were excluded.
- **Temporal:** the project started between 2015 and 2026. For TOSSD, records reported between 2019 and 2024 were considered.

In all, 761 records were excluded and 282 were included. Because the same project could appear in several sources, languages or transactions, 86 records were consolidated, giving the 196 projects and initiatives shown in the viewer.

Each stakeholder is classified by type (e.g. Latin American government, multilateral organization, NGO, academia, Indigenous or community organization) and by role:
- **Legal instruments:** funder, implementer and partner.
- **Projects and initiatives:** the same three roles, plus the roles of the IATI standard (reporting organization, accountable organization, extending organization, channel of delivery and leading organization).

Stakeholder names are standardized in English.

### Using the viewer

**Language.** Use the **ES / EN** switch in the header. The viewer chooses the language in this order:
1. the link, if it includes a language;
2. the visitor's previous choice, stored in the browser;
3. the browser language.

**Direct links.** Every section has its own address. Add `en-` or `es-` to force the language:

| Section | Spanish | English |
|---|---|---|
| Home | `#inicio` | `#en-inicio` |
| Projects and initiatives | `#proyectos` | `#en-proyectos` |
| Legal instruments | `#normas` | `#en-normas` |
| Comparison | `#comparacion` | `#en-comparacion` |
| Find a stakeholder | `#actor` | `#en-actor` |
| Wildfires (ACTO) | `#incendios` | `#en-incendios` |
| About | `#acerca` | `#en-acerca` |

Example: <https://mif-amazonia-andina.github.io/#en-normas>

### Repository contents

```
.
├── index.html   # Complete viewer: HTML, CSS, JavaScript, data and images in a single file
└── README.md    # This file
```

### Deployment and local use

- **GitHub Pages:** in *Settings → Pages → Build and deployment*, select *Deploy from a branch* and choose the `main` branch, folder `/ (root)`. The viewer is served from `index.html`.
- **Local use:** open `index.html` in a recent browser (Chrome, Edge, Firefox or Safari). No server or build step is needed. The data, the cover image and the infographic are embedded in the file.
- **Internet connection:** needed for the charts (Chart.js), the web fonts, the gallery photographs and the ACTO viewer. Without it, the rest of the viewer still works.

### Technical notes

- **Single static file:** HTML, CSS and plain JavaScript, with no frameworks.
- **Embedded data:**
  - `window.MIF` holds the projects (`P`), stakeholder–project links (`PR`), legal instruments (`N`) and stakeholder–instrument links (`NR`).
  - `window.MIF_EN` holds the English translations of the data fields.
  - To update the data, regenerate these blocks.
- **External resources:**

  | Resource | Source |
  |---|---|
  | [Chart.js](https://www.chartjs.org/) 4.4.1 | cdnjs |
  | Montserrat and Inter fonts | Google Fonts |
  | Gallery photographs | Wikimedia Commons |
  | ACTO viewer | `otca.maps.arcgis.com` |

- **Accessibility:** alternative text, ARIA labels and the page title are updated when the language changes, and the viewer can be used with the keyboard.

### How to cite

> Herrera-Alvarez, X., Araujo, A., Chávez, G., Ramoni-Perazzi, P., & Rivas-Torres, G. (2026). *Andean Amazon IFM Networks: Mapping of Integrated Fire Management stakeholder networks in Bolivia, Colombia, Ecuador and Peru* (Version 1.1) [Interactive viewer]. COOPI – Cooperazione Internazionale; Universidad San Francisco de Quito; AMAZONIA+ Programme (European Union – AICS). https://mif-amazonia-andina.github.io/

Please indicate the version consulted when citing the viewer.

### Authors

Ximena Herrera-Alvarez, Andrea Araujo, Génesis Chávez, Paolo Ramoni-Perazzi and Gonzalo Rivas-Torres.

### Institutional framework and funding

This output falls within the Memorandum of Understanding signed between COOPI – Cooperazione Internazionale and the Universidad San Francisco de Quito (USFQ), as co-applicant.

It is funded by:
- the European Union, under the AMAZONIA+ programme (PROC/2024/GRA/001), through the grant awarded by the Italian Agency for Development Cooperation (AICS);
- the Tiputini Biodiversity Station of the Universidad San Francisco de Quito.

*This viewer was produced with the financial support of the European Union and AICS. Its contents are the sole responsibility of COOPI – Cooperazione Internazionale and the Universidad San Francisco de Quito (USFQ) and do not necessarily reflect the views of the European Union or AICS.*

### Credits

| Element | Credit |
|---|---|
| Cover image | NASA Earth Observatory / DSCOVR EPIC, 3 September 2024 (public domain). Cropped, colour-adjusted and with a sensor artefact removed. |
| National borders | [Natural Earth](https://www.naturalearthdata.com/) (public domain). |
| Amazon region (cover) | Approximate boundary drawn for this viewer. |
| Gallery | 13 photographs and satellite images from Wikimedia Commons, used under their Creative Commons licences. Full credits are given in the *About* section. |
| ACTO viewer | Content and data are the responsibility of ACTO and its Amazon Regional Observatory. |

### Version history

| Version | Date | Changes |
|---|---|---|
| 1.0 | 2026 | First public release: bilingual viewer (ES/EN), satellite cover image, *Wildfires (ACTO)* section and methodology with the request for information. |
| 1.1 | December 2026 | Updated project data: 196 projects and initiatives (3 added: two ECHO grants for Bolivia and the ACTO initiative on fire management at the Amazon Dialogues), corrected sources, status, dates and links for some projects, and a description of the record selection criteria and counts in the methodology. |

---

<a id="espanol"></a>

## Español

### Acerca del visor

*Redes MIF Amazonía Andina* es un visor interactivo que mapea los actores vinculados al Manejo Integral del Fuego (MIF) y a los incendios forestales en la Amazonía de Bolivia, Colombia, Ecuador y Perú. Muestra quién financia, quién implementa y quién se articula en las normas vigentes y en los proyectos e iniciativas de cooperación internacional.

También aparecen actores de otros países cuando figuran en las fuentes, pero el análisis se centra en los cuatro países citados.

El visor se elaboró como Producto 1.1 (Actividad 1.1.1.2), «Desarrollo del mapeo de redes en los cuatro países de intervención, a través de servicios de consultoría», en el marco del programa AMAZONIA+.

### Cifras principales

| Indicador | Valor |
|---|---|
| Proyectos e iniciativas de cooperación | 196 |
| Normas e instrumentos de política vigentes | 24 |
| Actores identificados | 565 |
| Vínculos actor–proyecto o norma | 1237 |
| Ámbito geográfico | 4 países y ámbito panamazónico |

### Secciones del visor

| Sección | Contenido |
|---|---|
| **Inicio** | Presentación, cifras principales, acceso a cada sección y galería de incendios en la Amazonía andina. |
| **Proyectos e iniciativas** | Proyectos e iniciativas de cooperación internacional con sus financiadores, implementadores y socios. Se pueden filtrar por país, tipo de actor, rol, estado, repositorio y año de inicio. |
| **Normas** | Las 24 normas vigentes, los actores que mencionan, los artículos que involucran a cada uno y una breve explicación de su rol. |
| **Comparación** | Compara los actores del marco normativo con los de la cooperación internacional. |
| **Buscar actor** | Búsqueda de una institución para ver en qué proyectos, iniciativas y normas participa. |
| **Incendios (OTCA)** | Inserta la Sala de Situación Virtual del Observatorio Regional Amazónico (ORA) de la Organización del Tratado de Cooperación Amazónica (OTCA). Tiene paneles de área quemada, focos de calor VIIRS y calidad del aire. Es contenido externo y se muestra tal como lo publica la OTCA. |
| **Acerca de** | Descripción, metodología, clasificación, notas, marco institucional, créditos de las imágenes, autores y cita. |

### Metodología

La información se reunió por tres vías complementarias:

1. **Revisión de repositorios de cooperación internacional.** Los proyectos e iniciativas de cooperación relacionados con el MIF se identificaron en los registros y bases de datos de proyectos de:
   - Iniciativa Internacional para la Transparencia de la Ayuda (IATI)
   - Apoyo Oficial Total para el Desarrollo Sostenible (TOSSD)
   - Fondo Verde para el Clima (GCF)
   - Fondo para el Medio Ambiente Mundial (GEF)
   - Banco Interamericano de Desarrollo (BID)
   - Organización de las Naciones Unidas para la Alimentación y la Agricultura (FAO)
   - Organización del Tratado de Cooperación Amazónica (OTCA)
2. **Solicitud de información a los actores.** Se invitó a las instituciones vinculadas al MIF en la Amazonía de los cuatro países a registrar sus proyectos, iniciativas y programas de 2015–2026 y los actores vinculados. Podían elegir una de dos vías:
   - un formulario en línea, con acompañamiento de la Universidad San Francisco de Quito (USFQ);
   - una plantilla Excel, de forma autónoma.

   En ambos casos se pidieron documentos de respaldo de cada proyecto. La solicitud se difundió mediante una infografía, que se reproduce en la sección *Acerca de*, y **ya está cerrada**. En el visor, los registros aportados por informantes institucionales llevan la indicación «(informante)».
3. **Revisión normativa.** Las 24 normas e instrumentos de política vigentes se identificaron en FAOLEX, la base de datos legislativa y de políticas de la FAO.

**Selección de proyectos e iniciativas.** Se evaluaron 1043 registros únicos: 1022 de los siete repositorios (OTCA 501, TOSSD 233, IATI 217, GCF 38, FAO 20, BID 12 y GEF 1) y 21 aportados por siete instituciones informantes. Cada registro se revisó con tres criterios:
- **Temático:** el registro describe un proyecto o una iniciativa de MIF o de incendios forestales. Se excluyeron las menciones incidentales del fuego (quemaduras, incendios estructurales o urbanos, quema de residuos, expresiones figuradas).
- **Geográfico:** el proyecto se ejecuta en la región andino-amazónica de Bolivia, Colombia, Ecuador o Perú, o tiene un alcance regional o global que los incluye o se vincula a la Amazonía. Se excluyeron los registros ubicados solo en otros países (incluida la Amazonía de Brasil), sin país declarado o fuera de la región amazónica (el Chocó, el páramo o el entorno de Quito).
- **Temporal:** el proyecto se inició entre 2015 y 2026. En TOSSD se consideraron los registros reportados entre 2019 y 2024.

Se excluyeron 761 registros y se incluyeron 282. Como un mismo proyecto podía figurar en varias fuentes, idiomas o transacciones, se consolidaron 86 registros, de modo que el visor reúne 196 proyectos e iniciativas.

Cada actor se clasifica por tipo (por ejemplo, gobierno latinoamericano, organismo multilateral, ONG, academia, organización indígena o comunitaria) y por rol:
- **Normas:** financiador, implementador y socio.
- **Proyectos e iniciativas:** esos mismos tres roles y, además, los del estándar IATI (organización informante, responsable, extensor, canal y organización líder).

Los nombres de los actores están estandarizados en inglés.

### Uso del visor

**Idioma.** Use el selector **ES / EN** de la cabecera. El visor elige el idioma en este orden:
1. el enlace, si indica un idioma;
2. la última elección del usuario, guardada en el navegador;
3. el idioma del navegador.

**Enlaces directos.** Cada sección tiene su propia dirección. Añada `en-` o `es-` para forzar el idioma:

| Sección | Español | Inglés |
|---|---|---|
| Inicio | `#inicio` | `#en-inicio` |
| Proyectos e iniciativas | `#proyectos` | `#en-proyectos` |
| Normas | `#normas` | `#en-normas` |
| Comparación | `#comparacion` | `#en-comparacion` |
| Buscar actor | `#actor` | `#en-actor` |
| Incendios (OTCA) | `#incendios` | `#en-incendios` |
| Acerca de | `#acerca` | `#en-acerca` |

Ejemplo: <https://mif-amazonia-andina.github.io/#es-normas>

### Contenido del repositorio

```
.
├── index.html   # Visor completo: HTML, CSS, JavaScript, datos e imágenes en un solo archivo
└── README.md    # Este archivo
```

### Publicación y uso local

- **GitHub Pages:** en *Settings → Pages → Build and deployment*, elija *Deploy from a branch* con la rama `main` y la carpeta `/ (root)`. El visor se sirve desde `index.html`.
- **Uso local:** abra `index.html` en un navegador reciente (Chrome, Edge, Firefox o Safari). No necesita servidor ni compilación. Los datos, la imagen de portada y la infografía van incluidos en el archivo.
- **Conexión a internet:** hace falta para los gráficos (Chart.js), las tipografías, las fotografías de la galería y el visor de la OTCA. Sin conexión, el resto del visor funciona igual.

### Notas técnicas

- **Archivo estático único:** HTML, CSS y JavaScript sin frameworks.
- **Datos incluidos en el archivo:**
  - `window.MIF` contiene los proyectos (`P`), los vínculos actor–proyecto (`PR`), las normas (`N`) y los vínculos actor–norma (`NR`).
  - `window.MIF_EN` contiene las traducciones al inglés de los campos de datos.
  - Para actualizar los datos hay que regenerar esos bloques.
- **Recursos externos:**

  | Recurso | Origen |
  |---|---|
  | [Chart.js](https://www.chartjs.org/) 4.4.1 | cdnjs |
  | Tipografías Montserrat e Inter | Google Fonts |
  | Fotografías de la galería | Wikimedia Commons |
  | Visor de la OTCA | `otca.maps.arcgis.com` |

- **Accesibilidad:** los textos alternativos, las etiquetas ARIA y el título de la página se actualizan al cambiar de idioma, y el visor se puede usar con el teclado.

### Cómo citar

> Herrera-Alvarez, X., Araujo, A., Chávez, G., Ramoni-Perazzi, P., & Rivas-Torres, G. (2026). *Redes MIF Amazonía Andina: Mapeo de redes de actores del Manejo Integral del Fuego en Bolivia, Colombia, Ecuador y Perú* (Versión 1.1) [Visor interactivo]. COOPI – Cooperazione Internazionale; Universidad San Francisco de Quito; Programa AMAZONIA+ (Unión Europea – AICS). https://mif-amazonia-andina.github.io/

Al citar el visor, indique la versión consultada.

### Autores

Ximena Herrera-Alvarez, Andrea Araujo, Génesis Chávez, Paolo Ramoni-Perazzi y Gonzalo Rivas-Torres.

### Marco institucional y financiamiento

El producto se enmarca en el Memorándum de Entendimiento suscrito entre COOPI – Cooperazione Internazionale y la Universidad San Francisco de Quito (USFQ), en calidad de cosolicitante.

Se financia con:
- fondos de la Unión Europea, en el marco del programa AMAZONIA+ (PROC/2024/GRA/001), mediante la subvención otorgada por la Agencia Italiana de Cooperación para el Desarrollo (AICS);
- fondos de la Estación de Biodiversidad Tiputini de la Universidad San Francisco de Quito.

*Este visor ha sido elaborado con el apoyo financiero de la Unión Europea y de la AICS. Su contenido es responsabilidad exclusiva de COOPI – Cooperazione Internazionale y de la Universidad San Francisco de Quito (USFQ) y no refleja necesariamente la opinión de la Unión Europea ni de la AICS.*

### Créditos

| Elemento | Crédito |
|---|---|
| Imagen de portada | NASA Earth Observatory / DSCOVR EPIC, 3 de septiembre de 2024 (dominio público). Recortada, con ajuste de color y sin un artefacto del sensor. |
| Límites nacionales | [Natural Earth](https://www.naturalearthdata.com/) (dominio público). |
| Región amazónica (portada) | Límite aproximado elaborado para este visor. |
| Galería | 13 fotografías e imágenes satelitales de Wikimedia Commons, usadas según sus licencias Creative Commons. Los créditos completos están en la sección *Acerca de*. |
| Visor de la OTCA | El contenido y los datos son responsabilidad de la OTCA y de su Observatorio Regional Amazónico. |

### Historial de versiones

| Versión | Fecha | Cambios |
|---|---|---|
| 1.0 | 2026 | Primera versión pública: visor bilingüe (ES/EN), portada satelital, sección *Incendios (OTCA)* y metodología con la solicitud de información. |
| 1.1 | Diciembre de 2026 | Actualización de los datos de proyectos: 196 proyectos e iniciativas (3 nuevos: dos subvenciones ECHO para Bolivia y la iniciativa de la OTCA sobre manejo del fuego en los Diálogos Amazónicos), corrección de fuentes, estado, fechas y enlaces de algunos proyectos, y descripción de los criterios y cifras de selección de registros en la metodología. |
