# The Cat's Pajamas: Adaptive coat variation in feral cats across Australia

Fabian C. Salgado-Roa<sup>1,2,\*</sup>, Natalie J. Briscoe<sup>3,\*</sup>, Hugh McGregor<sup>4,\*</sup>, Lois Peyton Jones<sup>1</sup>, Madeleine Shah-Scott<sup>1</sup>, Leslie Ng<sup>1,5</sup>, Zachary Amir<sup>6,7</sup>, Tom Bruce<sup>6,8</sup>, Sarah Comer<sup>9,15</sup>, Ben Corey<sup>10</sup>, Hugh Davies<sup>11</sup>, Stuart Dawson<sup>12</sup>, Tim S. Doherty<sup>13,23</sup>, Graham Finlayson<sup>14</sup>, Bruce Greatwich<sup>10</sup>, Michelle L. Hall<sup>14,15</sup>, Rowena Hamer<sup>16,17</sup>, Bronwyn Hradsky<sup>3</sup>, Rosemary Hohnen<sup>18,19</sup>, Stephen Kearney<sup>13</sup>, Alex Kutt<sup>15</sup>, Kristina Macdonald<sup>18</sup>, Peter McDonald<sup>21</sup>, Darren McHugh<sup>22</sup>, Vivianna Miritis<sup>23</sup>, Harry A. Moore<sup>24,14</sup>, Katherine Moseby<sup>25</sup>, Steve Murphy<sup>26</sup>, Alex Nankivell<sup>3,27</sup>, Georgina Neave<sup>18</sup>, Caitlyn Pink<sup>28</sup>, Vishnu Ramachandran Menon<sup>3</sup>, Karajarri Rangers<sup>29</sup>, Nyangumarta Rangers<sup>30</sup>, Tiwi Rangers<sup>31</sup>, Matthew Rees<sup>3,32</sup>, Jesse Rowland<sup>33</sup>, Cyril Scomparin<sup>15</sup>, Danielle Stokeld<sup>21,22</sup>, Duncan Sutherland<sup>34,17</sup>, Pat Taggart<sup>13</sup>, Darcy J. Watchorn<sup>35,36</sup>, Rosie Willacy<sup>37</sup>, Michael Wysong<sup>38</sup>, Tyrone Lavery<sup>1</sup>, Ben L. Phillips<sup>39</sup>, Michael Kearney<sup>1</sup>, Sarah Legge<sup>18,40,Ψ</sup>, Devi Stuart-Fox<sup>1,Ψ</sup>, Jonathan Losos<sup>41,Ψ</sup>


<sup>\*</sup> Joint first authors  
<sup>Ψ</sup> Joint senior authors

_For affiliation details check the main manuscript_

Invasive species provide the opportunity to test hypotheses about rapid evolutionary adaptation to new environments. Domestic cats were first introduced to Australia in the late eighteenth century and quickly spread to cover the continent, in the process occupying habitats as disparate as deserts, tropical rainforests and snowy temperate mountains. Here we test the hypothesis that natural selection has shaped coat color frequencies in these different environments. We implemented four methodological approaches detailed here: 

![](https://raw.githubusercontent.com/fcsalgado/cats_pj/main/images/image_github.png)

## Environmental predictors of color frequencies
We tested whether environmental variables – canopy cover, low vegetation cover and solar radiation – predict color frequencies using two types of analyses:

* Multiple matrix regressions (MMR), code available [here](https://fcsalgado.github.io/cats_pj/htmls/models_newlayer_0s.html)
* Dirichlet–multinomial models, code available [here](https://fcsalgado.github.io/cats_pj/htmls/cat_colour_models.html)

We also explored the effect of distance to the nearest town on the frequency or rare color variants (code available [here](https://fcsalgado.github.io/cats_pj/htmls/distance_to_town.html)) and whether soil coloration is associated with changes in frequency of the main coat colors (code available [here](https://fcsalgado.github.io/cats_pj/htmls/soil_color_zeros.html)).

* code for data preparation is available [here](https://fcsalgado.github.io/cats_pj/htmls/extract_climatic_variables.html)

## Evaluating camouflage of cat coat colors
we analyzed multispectral images of black, ginger and tabby taxidermied cats taken in habitats that differed in canopy cover: closed forest, open eucalyptus woodlands with moderate canopy cover, and open habitats. We modelled the appearance of the cats to predators and prey that may use color vision to detect cats: wedge-tailed eagle (_Aquila audax_) to represent birds of prey, the domestic dog (_Canis familiaris_). Code to replicate our results is available [here]().

## Evaluating thermal costs of cat coat colors

We explored the thermoregulatory implications of differences in coat color, we used biophysical modelling. We estimate hourly body temperatures and energy and water requirements when solar reflectivity of fur was set to the measured mean dorsal values for each coat color. Code to replicate these analyses is available [here]().

## Deficit of tortoiseshell/calico and link to thermal advantages of being ginger
Orange coloration in cats is X-linked: males require one copy of the orange allele to be ginger, whereas females generally require two. Heterozygous females develop tortoiseshell/calico pelage patterns through random X-chromosome inactivation. This inheritance pattern allowed us to estimate orange allele frequencies, and corresponding expected phenotype frequencies, from observed phenotypic frequencies under an assumed Hardy-Weinberg (HW) model and a 1:1 sex ratio. We tested whether our data conformed to HW model expectations or whether there was an overabundance of ginger or tortoiseshell/calico cats. Code is available [here](https://fcsalgado.github.io/cats_pj/htmls/distance_to_town.html).


