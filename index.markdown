---
# Feel free to add content and custom Front Matter to this file.
# To modify the layout, see https://jekyllrb.com/docs/themes/#overriding-theme-defaults

layout: home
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

<h1 class="maintitle">Anarchiviste</h1>

<div style="display: flex; align-items: flex-start; gap: 30px; margin-bottom: 40px;">
  <div style="flex-shrink: 0;">
    <img src="{{ 'assets/pp.jpeg' | relative_url }}" width="200" style="border-radius: 8px;" alt="Matthieu Husson">
  </div>
  <div>
    <p><strong>Nerd - Bookworm - Research Engineer</strong></p>
    <p>Laboratoire Temps Espace (LTE), Paris Observatory–PSL</p>
    <p>I am playing with computer vision on historical data @ CNRS/Obspm</p>
    <p>
    You can find me on <a href="https://github.com/Anarchiviste" target="_blank">github</a> and <a href="https://gitlab.com/Anarchiviste" target="_blank">gitlab</a>
    </p>
  </div>
</div>

After studying history, archival science, and digital humanities, I am now a research engineer at the CNRS (French National Centre for Scientific Research). I work primarily on computer vision applied to historical sciences. I also work on the link between technological innovation and cultural transmission, focusing on peer-to-peer culture in the 2000s and 2010s.