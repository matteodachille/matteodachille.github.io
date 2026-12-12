---
layout: page
title: Publications
order: 1
---
<!-- - TOC
{:toc} -->

(Titles link to the journal versions. Click on YYMM.NNNNN - <i class="ai ai-hal ai-align-center-1x"></i> - <i class="ai ai-researchgate ai-align-center-1x"></i> - <i class="ai ai-academia ai-align-center-1x"></i> - <i class="fa fa-file-pdf-o" aria-hidden="true"></i>&nbsp; to access/download preprints)
{: style="font-size: 15.5px; margin-left: 0px" }

{% assign list_wip = site.data.pubs | where: 'upcoming', true %}
{% assign list_prep = site.data.pubs | where: 'preprint', true %}
{% assign list = site.data.pubs | where: 'published', true %}

<div style="height:0.25em;"></div>

#### Preprints
<div style="height:0.5em;"></div>

<dl>
{% assign count = list_prep.size | plus: list.size %}
<!--{% if count != 0 %}
  ### Preprints
  {% endif %}-->
{% for pub in list_prep %}
<dd style="margin-left:0; display:flex; align-items:baseline;margin-bottom:16px;">
    <span style="width:30px; margin-left:-30px; margin-right:5px;text-align:right; font-size:11.5pt; flex-shrink:0;">
        {{ count }}.
    </span>
    <div>
      <b style="font-size:13.5pt;">{{ pub.title }}</b><br/>
      {% if pub.authors %}
      <span style="font-size:12.5pt;">with {{ pub.authors }}.</span>
    {% endif %}
  <span style="font-size:12pt;"><a href="{{ pub.arxivurl }}" target="_blank" rel="noopener noreferrer">{{ pub.arxivcode }}</a>{% if pub.halurl %} - <a href="{{ pub.halurl }}" target="_blank" rel="noopener noreferrer"><i class="ai ai-hal ai-align-center-1x"></i></a>{% endif %}{% if pub.rg %} - <a href="https://www.researchgate.net/publication/{{ pub.rg }}" target="_blank" rel="noopener noreferrer"><i class="ai ai-researchgate ai-align-center-1x"></i></a>{% endif %}{% if pub.academia %} - <a href="https://www.academia.edu/{{ pub.academia }}" target="_blank" rel="noopener noreferrer"><i class="ai ai-academia ai-align-center-1x"></i></a>{% endif %} - <a href="{{  site.baseurl }}{{ pub.pdf }}" target="_blank" rel="noopener noreferrer"><i class="fa fa-file-pdf-o" aria-hidden="true"></i></a></span> {% if pub.submitted %}
  <span style="font-size:12.5pt;margin-left:5px;"><i>Submitted</i></span>
  {% endif %}
  <br/>
{% if pub.abstract %}
  <details>
    <summary style="font-size:11.5pt;"><i>Abstract</i> </summary>
    <p style="font-size:11pt;">{{ pub.abstract }}</p>
    </details>
{% endif %}
{% if pub.accepted %}<span style="font-size:12.5pt;">Accepted on <b>{{ pub.accjourn }}</b></span><br/>{% endif %}
  </div>
  <br/>
</dd>
{% assign count = count | plus: -1 %}
{% endfor %}
</dl>

<div style="height:0.75em;"></div>

#### Published in peer-reviewed journals
<div style="height:0.5em;"></div>
<dl>
{% assign list = site.data.pubs | where: 'published', true %}
{% assign count = list.size %}
{% for pub in list %}

<dd style="margin-left:0; margin-bottom:1em; display:flex; align-items:baseline;">
    <span style="width:30px; margin-left:-30px; margin-right:5px; text-align:right; font-size:11.5pt; flex-shrink:0;">
        {{ count }}.
    </span>

    <div>
        <a href="{{ pub.doi }}" target="_blank" rel="noopener noreferrer" style="color:#4169e1; font-size:13.5pt;">
            {{ pub.title }}
        </a><br/>

        {% if pub.authors %}
        <span style="font-size:12.5pt;">
            with {{ pub.authors }}.
        </span>
        {% endif %}

        <span style="font-size:12.5pt;">
            <b>{{ pub.journal }}</b>
            {% if pub.volume %}{{pub.volume}}{% endif %}{% if pub.pages %}, {{pub.pages}}{% endif %}{% if pub.year %}, {{pub.year}}{% endif %}.
        </span>
        <br/>
        <span style="font-size:12pt;">
            <a href="{{ pub.arxivurl }}" target="_blank" rel="noopener noreferrer">{{ pub.arxivcode }}</a>

            {% if pub.halurl %}
            - <a href="{{ pub.halurl }}" target="_blank" rel="noopener noreferrer">
                <i class="ai ai-hal ai-align-center-1x"></i>
              </a>
            {% endif %}

            {% if pub.rg %}
            - <a href="https://www.researchgate.net/publication/{{ pub.rg }}" target="_blank" rel="noopener noreferrer">
                <i class="ai ai-researchgate ai-align-center-1x"></i>
              </a>
            {% endif %}

            {% if pub.academia %}
            - <a href="https://www.academia.edu/{{ pub.academia }}" target="_blank" rel="noopener noreferrer">
                <i class="ai ai-academia ai-align-center-1x"></i>
              </a>
            {% endif %}

            - <a href="{{ site.baseurl }}{{ pub.pdf }}" target="_blank" rel="noopener noreferrer">
                <i class="fa fa-file-pdf-o" aria-hidden="true"></i>
              </a>
        </span>

        {% if pub.abstract %}
        <details>
            <summary style="font-size:11.5pt;"><i>Abstract</i></summary>
            <p style="font-size:11pt;">{{ pub.abstract }}</p>
        </details>
        {% endif %}


    </div>
</dd>




  {% assign count = count | plus: -1 %}
{% endfor %}
</dl>


<!--
### In preparation

<dl>
{% assign count = list_wip.size | plus: list.size | plus: list_prep.size %}
{% if count != 0 %}
  ### Preprints
  {% endif %}

{% for pub in list_wip %}
  <dd style="margin-left: 30px;"><p style='margin-left: -30px !important;
  position: absolute;'>[{{ count }}]</p>&nbsp; {{ pub.title }} <i>with {{ pub.authors }}</i>, {{ pub.year }}</dd>
{% assign count = count | plus: -1 %}
{% endfor %}
</dl>
-->

<br/>

#### Co-authors

(chronological order)
{: style="font-size: 15.5px; margin-left: 0px" }

[Sergio Caracciolo](http://pcteserver.mi.infn.it/~caraccio/){:target="_blank" rel="noopener noreferrer"}, [Gabriele Sicuro](https://gsicuro.github.io/){:target="_blank" rel="noopener noreferrer"}, [Enrico M. Malatesta](https://didattica.unibocconi.eu/docenti/cv.php?rif=227138&cognome=MALATESTA&nome=ENRICO_MARIA){:target="_blank" rel="noopener noreferrer"}, [Vittorio Erba](https://vittorioerba.github.io/){:target="_blank" rel="noopener noreferrer"}, [Andrea Sportiello](https://lipn.univ-paris13.fr/~sportiello/index_eng.html){:target="_blank" rel="noopener noreferrer"},
 [Dario Benedetto](http://brazil.mat.uniroma1.it/dario/){:target="_blank" rel="noopener noreferrer"}, [Emanuele Caglioti](https://sites.google.com/site/ecaglioti/){:target="_blank" rel="noopener noreferrer"}, [Arnaud Le Ny](https://perso.math.u-pem.fr/leny.arnaud/){:target="_blank" rel="noopener noreferrer"}, [Aernout C.D. van Enter](http://www.math.rug.nl/~aenter/){:target="_blank" rel="noopener noreferrer"}, [Nicolas Curien](https://www.imo.universite-paris-saclay.fr/~nicolas.curien/){:target="_blank" rel="noopener noreferrer"}, [Nathanaël Enriquez](https://www.imo.universite-paris-saclay.fr/~nathanael.enriquez/){:target="_blank" rel="noopener noreferrer"}, [Russell Lyons](https://rdlyons.pages.iu.edu/){:target="_blank" rel="noopener noreferrer"}, [Meltem Ünel](https://sites.google.com/view/meltemunel/main){:target="_blank" rel="noopener noreferrer"}, [Paul Melotti](https://www.imo.universite-paris-saclay.fr/~paul.melotti/){:target="_blank" rel="noopener noreferrer"}, [Vanessa Jacquier](https://research-portal.uu.nl/en/persons/vanessa-jacquier/){:target="_blank" rel="noopener noreferrer"}, [Wioletta M. Ruszel](https://www.uu.nl/staff/WMRuszel){:target="_blank" rel="noopener noreferrer"}, [Loren Coquille](https://www-fourier.ujf-grenoble.fr/~coquilll/){:target="_blank" rel="noopener noreferrer"}, [Jan Grebík](https://grebikj.github.io/){:target="_blank" rel="noopener noreferrer"}, [Ali Khezeli](https://alikhezeli.github.io/){:target="_blank" rel="noopener noreferrer"}, [Konstantin Recke](https://sites.google.com/view/konstantin-recke/){:target="_blank" rel="noopener noreferrer"}, [Amanda Wilkens](https://www.math.cmu.edu/~awilkens/){:target="_blank" rel="noopener noreferrer"}, [Francesco Mattesini](https://francescomattesini.github.io/){:target="_blank" rel="noopener noreferrer"}, [Dario Trevisan](https://web.dm.unipi.it/trevisan/it/){:target="_blank" rel="noopener noreferrer"}, [Christoph Thäle](https://sites.google.com/view/christophthaele){:target="_blank" rel="noopener noreferrer"}
 {: style="font-size: 16.5px; margin-left: 0px" }


<br/>

### Other documents

#### PhD Thesis


 **Statistical properties of the Euclidean random assignment problem** <br/> 2020, Université Paris-Saclay. Manuscript: [<i class="ai ai-hal" aria-hidden="true"></i>](https://tel.archives-ouvertes.fr/tel-03098672v1){:target="_blank" rel="noopener noreferrer"} - [<i class="ai ai-researchgate ai-align-center-1x" aria-hidden="true"></i>](https://www.researchgate.net/publication/348317683_Statistical_Properties_of_the_Euclidean_Random_Assignment_Problem){:target="_blank" rel="noopener noreferrer"} - <a href="#" target="_blank" rel="noopener noreferrer"><i class="fa fa-file-pdf-o" aria-hidden="true"></i></a><br/>
 Co-Directors: [William Jalby](https://scholar.google.fr/citations?user=9m0DLJQAAAAJ&hl=fr){:target="_blank" rel="noopener noreferrer"}, [Olivier Rivoire](https://www.college-de-france.fr/site/en-cirb/rivoire.htm){:target="_blank" rel="noopener noreferrer"} and [Andrea Sportiello](https://lipn.univ-paris13.fr/~sportiello/index_eng.html){:target="_blank" rel="noopener noreferrer"} <br/> Jury: [Michel Ledoux](https://en.wikipedia.org/wiki/Michel_Ledoux){:target="_blank" rel="noopener noreferrer"} (_président_), [Charles Bordenave](http://www.i2m.univ-amu.fr/perso/charles.bordenave/start){:target="_blank" rel="noopener noreferrer"} (_rapporteur_), [Massimiliano Gubinelli](https://www.maths.ox.ac.uk/people/massimiliano.gubinelli){:target="_blank" rel="noopener noreferrer"} (_rapporteur_), [Guilhem Semerjian](http://www.phys.ens.fr/~guilhem/){:target="_blank" rel="noopener noreferrer"} (_examinateur_), [Lenka Zdeborová](https://en.wikipedia.org/wiki/Lenka_Zdeborov%C3%A1){:target="_blank" rel="noopener noreferrer"} (_examinatrice_), [Sergio Caracciolo](http://pcteserver.mi.infn.it/~caraccio/){:target="_blank" rel="noopener noreferrer"} (_membre invité_)
{: style="font-size: 16.5px; margin-left: 0px" }


#### MSc Thesis

   **On two linear assignment problems: random assignment and Euclidean bipartite matching** <br/>
   2016, University of Milan. Manuscript: [<i class="ai ai-researchgate ai-align-center-1x" aria-hidden="true"></i>](https://dx.doi.org/10.13140/RG.2.1.1725.2082){:target="_blank" rel="noopener noreferrer"} - [<i class="ai ai-academia ai-align-center-1x" aria-hidden="true"></i>](https://www.academia.edu/25062627/On_Two_Linear_Assignment_Problems_Random_Assignment_and_Euclidean_Bipartite_Matching){:target="_blank" rel="noopener noreferrer"} - [<i class="fa fa-file-pdf-o" aria-hidden="true"></i>]({{ site.baseurl }}downloads/masterthesis.pdf){:target="_blank" rel="noopener noreferrer"} <br/>
 Supervisor: [Sergio Caracciolo](http://pcteserver.mi.infn.it/~caraccio/){:target="_blank" rel="noopener noreferrer"} <br/>
 External rapporteur: [Gabriele Sicuro](https://gsicuro.github.io/){:target="_blank" rel="noopener noreferrer"}
 {: style="font-size: 16.5px; margin-left: 0px" }

#### BSc Thesis

 **La teoria di Schwarz-Christoffel e il Biliardo Quantistico Poligonale** <br/>
 2012, University of Milan. Manuscript (in Italian): [<i class="ai ai-researchgate ai-align-center-1x" aria-hidden="true"></i>](https://dx.doi.org/10.13140/RG.2.1.2101.6403){:target="_blank" rel="noopener noreferrer"} - [<i class="ai ai-academia ai-align-center-1x" aria-hidden="true"></i>](https://www.academia.edu/2506378/La_Teoria_di_Schwarz_Christoffel_e_il_Biliardo_Quantistico_Poligonale){:target="_blank" rel="noopener noreferrer"} - [<i class="fa fa-file-pdf-o" aria-hidden="true"></i>]({{ site.baseurl }}downloads/bscthesis.pdf){:target="_blank" rel="noopener noreferrer"}<br/>
 Supervisor: [Luca Guido Molinari](http://wwwteor.mi.infn.it/~molinari/){:target="_blank" rel="noopener noreferrer"}
{: style="font-size: 16.5px; margin-left: 0px" }
