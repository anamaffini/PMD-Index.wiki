PMD Index Plugin
-----

**The PMD Index plugin**, integrated into QGIS as a processing toolbar plugin, employs graph theory to compute a range of metrics that extract properties and hierarchies from spatial networks. Developed by [Ana Luisa Maffini](https://github.com/anamaffini) and [Gustavo Maciel Gonçalves](https://github.com/gustavo-m-goncalves) in the [Urban Systems Research Group](https://www.ufrgs.br/sistemas-urbanos/en/) at the Federal University of Rio Grande do Sul (UFRGS) in Brazil as an extension of the established GAUS algorithms (Dalcin and Krafta, 2021), this plugin is implemented using the Python programming language.

Potential Movement
--
**Potential Movement** (PM) is defined as the frequency with which streets in the urban street network are a part of the shortest paths of a population group when heading to urban facilities. In this context, the potential movement can serve as an indicator of potential population flows in urban network systems.

For the calculations, the PMD Index plugin takes into account the locations of origins and destinations to estimate potential movements. It employs weights based on the size of destination locations (i.e.: attractiveness, magnitude) and the size of origin locations (i.e.: number of people or households) to create a tension (attractiveness) between oriented pairs of spatial entities (from origin to destination).

The metrics seek to assess inequalities in Potential Movement between at least two population groups in a city. It does so by comparing the PM values of the different population groups with a general value of what the PM (GPM) could be if the entire population of the city was considered.


***
Dalcin, G. and Krafta, R. (2021). GAUS: Graph Analysis of Urban Systems. Versão 1.0. Porto Alegre: Universidade Federal do Rio Grande do Sul.
