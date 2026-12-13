---
layout: page
title:  "Curriculum vitæ"
permalink: /about/
---
<head>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Micro+5&display=swap" rel="stylesheet">
</head>

<style>
:root{
    --pixelFont: "Micro 5", sans-serif ;
    --titleFontSize : 500% ;
}

.publication{
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    align-items: flex-start;
}

.publicationImage{
    flex: 0 0 150px;
}

.publicationImage img {
    display: block; 
    width: 100%;
    border-radius: 5px;
    transition: transform 0.2s ease, box-shadow 0.2s ease;
}

.publicationImage a {
    display: block; 
    border-radius: 5px; 
    overflow: hidden; 
}

.publicationImage a:hover img {
    transform: scale(1.02);
    box-shadow: 0 4px 12px rgba(0,0,0,0.2);
}

.maintitle{
    font-family: var(--pixelFont);
    font-size : var(--titleFontSize);
}
</style>

<h1 class="maintitle">Who am I ?</h1>

Currently a Master's student in Archival Studies and Digital Humanities (TNAH) at the École nationale des chartes, I work at the intersection of the humanities and computer science. I am involved in projects combining technological innovation and cultural transmission, focusing on peer-to-peer culture since the 2000s. I am seeking professional opportunities in the fields of data engineering and digital humanities.

---
<h1 class="maintitle">Experiences</h1>

### Research engineer at LTE

_Observatoire de Paris --- Université PSL - Paris --- 2026-2028_

### Research engineer intern for the IMAGINE laboratory

_École nationale des ponts et chaussées --- Laboratoire IMAGINE-LIGM (ENPC-CNRS) --- 01/04/2026-31/07/2026_

Under the direction of Ségolène Albouy, I laid the foundations for the creation of an [historical dataset for training detection artificial intelligence models](https://github.com/Anarchiviste/GenHisDoc).

### Temporary research assistant for the EMAN Williams Sassine project.

_Institut des textes et manuscrits modernes (ENS-CNRS) --- 15/04/2025-15/07/2025_

Under the direction of Elisabeth Degon and Richard Walter, I set up the digital library of the archives of the author [Williams Sassine on the EMAN website](https://eman-archives.org/francophone/collections/show/343).

### Research engineer intern for the EMAN Senghor project.
_Institut des textes et manuscrits modernes (ENS-CNRS) --- 15/04/2025-15/07/2025_

Under the direction of Claire Riffard and Richard Walter, and with the international research group Léopold Sédar Senghor, I established the [digital library of the poet-president's archives on EMAN](https://eman-archives.org/Senghor/). My role was to edit the databases and then upload them to the Senghor website.

---
<h1 class="maintitle">Education</h1>

### Master Archives - Technologies numériques appliquées à l’histoire.

_École nationale des chartes --- Université PSL - Paris ---  2024-2026_

Archival training specializing in digital humanities and heritage data engineering. Production of a research paper on the emerging field of library science and archival science within digital cultural property piracy communities, under the supervision of Emmanuelle Bermès. This year's research topic was awarded a grant from the French Archivists Association and will lead to the publication of a scholarly article in La Gazette des archives.

_Data processing (SQL, Pandas, and XQuery) --- Natural language processing (Python and LLM) and AI applied to the humanities --- Scientific publishing (LaTeX, TEI, and XSLT) --- Web development (Flask, JavaScript, ORM)_

### Master Histoire - Histoire des faits politiques et religieux des civilisations contemporaines.

_Paris IV Faculté des Lettres --- Sorbonne Université - Paris --- 2021-2023_

Training in the scientific method in history through the production of a [research paper](https://centrehistoire19esiecle.pantheonsorbonne.fr/memoires-maitrise-et-m2-soutenus-depuis-lan-2000) in historical sociology on the life of seminarians of the Company of Priests of Saint-Sulpice from 1801 to 1905, under the direction of Jacques-Olivier Boudon, at the center for 19th-century history.

_Sociology and historical statistics --- Scientific writing --- Documentary research --- Archive digitization_

---

<h1 class="maintitle">Publications</h1>

<div class="publication">
  <div class="publicationImage">
    <a href="https://github.com/Anarchiviste/M-moire_TNAH_1" target="_blank">
      <img src="{{ 'assets/aaf.jpeg' | relative_url }}" alt="">
    </a>
  </div>
  <div style="flex: 1; min-width: 250px;">
    <h4> (Forthcoming), Cultural Piracy: The Treasure Trove of Amateur Digital Archiving </h4>
    <p><strong> The Archivists' Gazette, 2026</strong></p>
  </div>
</div>

<div class="publication">
  <div class="publicationImage">
    <a href="https://github.com/Anarchiviste/M-moire_TNAH_1" target="_blank">
      <img src="{{ 'assets/halshs.logo.fr.png' | relative_url }}" alt="">
    </a>
  </div>
  <div style="flex: 1; min-width: 250px;">
    <h4> (Forthcoming), Preparing an expert annotation campaign with the Aikon project</h4>
    <p><strong>HAL,  2027</strong></p>
  </div>
</div>