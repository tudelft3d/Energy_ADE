> [!IMPORTANT]
> We are happy to announce that the next **Energy ADE 3.0 Workshop** will be held in **Stuttgart** on **11-12 March 2027**.<br/>
> Please find all details **[here](https://tudelft3d.github.io/Energy_ADE/_webpages/workshop_2027_03/index.html)**. 
> 
> All information and materials regarding the previous one, help in Delft in June 2026, are available [here](https://tudelft3d.github.io/Energy_ADE/_webpages/workshop_2026_06/index.html).

<p align="center"><br/><br/><br/><img src="logos/energy_ade_3_logo.jpg" width="600"><br/><br/><br/></p>

# Introduction

The **CityGML Energy Application Domain Extension** (or, in short: Energy ADE) offers an open and standardised data model to facilitate multi-scale Urban Energy Modelling applications.

The current version 3.0, still in active development, is based on and builds primarily upon version 1.0 of the [Energy ADE](https://www.citygmlwiki.org/index.php/CityGML_Energy_ADE), released in 2018, which has been already used in several national and international projects, mainly focusing on the simulation and computation of the building energy performance based on the integration of semantic 3D city models and other sources of information.

The technological innovations (e.g. the release of CityGML 3.0 in 2021) and the experiences and feedback collected since its release have contributed to forge several new ideas to improve and update the Energy ADE. Since 2024, work has been going on to harmonise and implement such ideas, with TU Delft and HFT Stuttgart being responsible for the first major development "sprint" in terms of conceptual data model (TU Delft) and implementation of the Java libraries (HFT Stuttgart). In the meantime, and in addition to the other DigiTwins4PEDs consortium members, several other partners have joined on a volunteer basis as enthusiastic contributors, early testers or technology enthusiasts.

This version of the Energy ADE 3.0 is currently based on and extends [CityGML 2.0](https://portal.ogc.org/files/?artifact_id=47842), but its development already keeps in consideration its future porting to [CityGML 3.0](https://docs.ogc.org/is/20-010/20-010.html)

The Energy ADE 3.0 has been recently presented at the **133rd OGC Member Meeting** in October 2025. You can download the slides [here](https://3d.bk.tudelft.nl/gagugiaro/pdf/2025_10_OGC_Energy_ADE_3.0.pdf).

# The Energy ADE 3.0 in a nutshell

The  Energy ADE 3.0 has a modular structure:
- The **Core module** defines additional attributes for the CityGML core::_CityObject and bldg::_AbstractBuilding classes. It also provides new abstract base classes for the other modules;
- The **Building physics module** defines additional attributes for the CityGML bldg::_BoundarySurface and bldg::_Opening classes. Additionally, it defines new classes to model the thermal hull of a building;
- The **Occupancy module** defines classes to model different usage zones and their occupants;
- The **Devices module** provides classes to model different types of energy-related devices that transform or store energy (e.g. solar collectors, storage devices, etc.);
- The **Layered construction module** enables the modelling of the composition of construction surfaces through different layers and their physical properties;
- The **Resources module** allows to model resources (energy, water, food, etc.) that an urban object may need, produce or store;
- The **Urban function areas module** allows to define spatial entities that allow to aggregate values;
- The **Weather station module** contains a class to model weather stations;
- The **Schedules module** includes different types of schedules;
- The **Time series module** contains classes for time series;
- The **CodeLists, Enumerations and DataTypes** modules contain support classes that are needed by all other modules.

Please refer to the [documentation](https://github.com/tudelft3d/Energy_ADE/blob/main/documentation/Energy_ADE_3.0_Specifications.pdf) for more details, as well as a detailed description of the changes between the Energy ADE 1.0 and the current version of the Energy ADE.

Besides the conceptual model, available as [UML diagrams](https://github.com/tudelft3d/Energy_ADE/blob/main/documentation/Energy_ADE_3.0_UML_diagrams.pdf) (and the accompanying specifications), additional resources are available, such as:

- **DDL scripts** to set up the 3D City Database automatically using the ADE Manager
- An **FME Workbench** that allows to import CityGML 2.0 + Energy ADE 3.0 data into the 3D City Database
- **Test datasets** that focus on different aspects/modules of the Energy ADE
- A **set of modelling rules and suggestions** explaining how to use certain classes of the Energy ADE 3.0 (please refer to the documentation)
- **Java-based libraries** are being developed by HFT Stuttgart to add support to the [citygml4j](https://github.com/citygml4j/citygml4j) APIs and to the CityGML [3D City Database Importer/Exporter](https://github.com/3dcitydb/importer-exporter). For practical reasons, they are currently hosted [here (citygml4j)](https://transfer.hft-stuttgart.de/gitlab/energy-ade/energy-ade-3-citygml4j) and [here (citydb)](https://transfer.hft-stuttgart.de/gitlab/energy-ade/energy-ade-3-3dcitydb). The latest package, including the Energy ADE 3.0 Java libraries for citygml4j, the 3DCityDB Importer/Exporter API, and the DDL scripts with schema mappings for full 3DCityDB Importer/Exporter plugin support, can be downloaded from [here](https://transfer.hft-stuttgart.de/gitlab/energy-ade/energy-ade-3-releases).
- OGC Web Feature Service (WFS) implementation of Energy ADE 3.0 as a product of Java-based libraries to support 3DCityDB. Installation guide is available [here](https://3dcitydb-docs.readthedocs.io/en/version-2024.0/wfs/installation.html). Make sure to follow Step 5: Install ADE extensions (optional).

# Further resources

- Are you struggling to read and understand UML? Download this **[UML crash course](https://3d.bk.tudelft.nl/gagugiaro/tutorials/pdf/UML_in_a_nuthshell.pdf)** providing you with the basics to "survive" 😉
- Looking for a quick install guide to set up the 3DCityDB 4.x? Check out the **Quick install guides** for [Windows](https://github.com/tudelft3d/3DCityDB-Tools-for-QGIS/blob/master/manuals/3dcitydb_install/3DCityDB_Suite_QuickInstall_Windows.pdf), [Ubuntu Linux](https://github.com/tudelft3d/3DCityDB-Tools-for-QGIS/blob/master/manuals/3dcitydb_install/3DCityDB_Suite_QuickInstall_Ubuntu.pdf) and [macOS](https://github.com/tudelft3d/3DCityDB-Tools-for-QGIS/blob/master/manuals/3dcitydb_install/3DCityDB_Suite_QuickInstall_macOS.pdf)!
- No idea on how to use FME with CityGML 2.0? Have a look at these **introductory tutorials** on [FME](https://3d.bk.tudelft.nl/gagugiaro/tutorials/pdf/FME_Form_for_beginners.pdf) and [Reading and Writing CityGML data](https://3d.bk.tudelft.nl/gagugiaro/tutorials/pdf/FME_CityGML.pdf) 💪

# Contact person:

- [Giorgio Agugiaro](mailto:g.agugiaro@tudelft.nl) @ TU Delft

# Main developers and contributors 

- Giorgio Agugiaro (TU Delft, The Netherlands): **Main developer**
- Rushikesh Padsala (HFT Stuttgart, Germany): **Main developer**
- Prabitha Prabhakaran (HFT Stuttgart, Germany): **Ex main developer**
- Matthias Betz (HFT Stuttgart, Germany): Contributor
- Volker Coors (HFT Stuttgart, Germany): Contributor
- Thomas H. Kolbe (TU Munich, Germany): Contributor
- Jérôme Kämpf (Idiap, Switzerland): Contributor
- Camilo León-Sánchez (TU Delft, The Netherlands): Contributor
- Simon Raming (RWTH Aachen, Germany): Contributor
- Maxim Shamovich (RWTH Aachen, Germany): Contributor
- Zhihang Yao (HFT Stuttgart, Germany): Contributor

<table align="center">
  <tr>
    <td align="center" valign="middle"><img src="logos/tudelft_logo.png" width="150"></td>
    <td align="center" valign="middle"><img src="logos/hft_logo.png" width="150"></td>
    <td align="center" valign="middle"><img src="logos/tum_logo.png" width="150"></td>
    <td align="center" valign="middle"><img src="logos/rwth_logo.png" width="150"></td>
    <td align="center" valign="middle"><img src="logos/idiap_logo.png" width="150"></td>
  </tr>
</table>

# Early testers and technology enthusiasts

- University of Antwerp, Belgium
- IREC - Institut de Recerca en Energia de Catalunya, Barlellona, Spain
- Infosolutions Sp. z o.o., Poland
- Wroclaw University of Environmental and Life Sciences, Poland
- FBK - Fondazione Bruno Kessler, Trento, Italy
- AIT - Austrian Institute of Technology, Austria
- Municipality of Rotterdam, Netherlands
- Municipality of Stuttgart, Germany
- Municipality of Wien, Austria
- Municipality of Wrozlaw, Poland
- Municipality of Sofia, Bulgaria

<table align="center">
  <tr>
    <td align="center" valign="middle"><img src="logos/uni_antwerpen_logo.png" width="100"></td>
    <td align="center" valign="middle"><img src="logos/irec_logo.png" width="100"></td>
    <td align="center" valign="middle"><img src="logos/infosolutions_logo.png" width="100"></td>
    <td align="center" valign="middle"><img src="logos/upwroc_logo.png" width="100"></td>
    <td align="center" valign="middle"><img src="logos/fbk_logo.png" width="100"></td>
    <td align="center" valign="middle"><img src="logos/ait_logo.png" width="100"></td>
  </tr>
  <tr>
    <td align="center" valign="middle"><img src="logos/rotterdam.png" width="100"></td>
    <td align="center" valign="middle"><img src="logos/stuttgart.png" width="100"></td>
    <td align="center" valign="middle"><img src="logos/wien.png" width="100"></td>
    <td align="center" valign="middle"><img src="logos/wroclaw.png" width="100"></td>
    <td align="center" valign="middle"><img src="logos/sofia.png" width="100"></td>
  </tr>
</table>

# License

The software resources available on this repository adopt the [Apache License 2.0](https://www.apache.org/licenses/LICENSE-2.0).<br/>
The documentation and the UML diagrams are released under the Creative Commons License [CC BY-NC-SA 4.0](https://github.com/user-attachments/assets/e124ad94-256d-4a5e-a42c-8b52b2ea9728)

# Scientific dissemination and citation

If you use the Energy ADE in scientific work, please cite one of our papers:

> [!NOTE]
> Till September 2025, the internal development version of the updated Energy ADE was called v. 2.0.<br/>
> Since October 2025, we use v. 3.0.

- Agugiaro, G., Padsala, R., 2026<br/>
**Further development of the CityGML Energy Application Domain Extension 3.0**.<br/>
ISPRS Int. Arch. Photogramm. Remote Sens. Spatial Inf. Sci., L-4/W2-2026, pp. 1–8<br/>
Link to [open-access paper (PDF)](https://doi.org/10.5194/isprs-archives-L-4-W2-2026-1-2026)<br/>

- Schlosser, D., Doi, H., Stoter, J., Agugiaro, G., 2026,
**Deriving and benchmarking Building Renovation Passport data requirements against CityGML and the Energy ADE**.
ISPRS Int. Arch. Photogramm. Remote Sens. Spatial Inf. Sci. L-4/W3-2026, pp. 151–158<br/>
Link to [open-access paper (PDF)](https://doi.org/10.5194/isprs-archives-L-4-W3-2026-151-2026)<br/>

- Padsala, R., Reber, A., Simon-Philipp, C., Coors, V., 2026<br/>
**An OGC standards-based Urban Digital Twin platform supporting co-creation of Positive Energy Districts: Case study of the Nordbahnhof district in Stuttgart, Germany**.<br/>
ISPRS Ann. Photogramm. Remote Sens. Spatial Inf. Sci., XI-4-2026, pp. 339-348
Link to [open-access paper (PDF)](https://doi.org/10.5194/isprs-annals-XI-4-2026-339-2026)<br/>

- Rahmawati, A., Gao, W., Sánchez, C. L., Agugiaro, G., 2026<br/>
**Scenario-based energy simulation of tree planting strategies to reduce the heating and cooling demand of buildings under 2050 climate conditions**.<br/>
ISPRS Int. Arch. Photogramm. Remote Sens. Spatial Inf. Sci., XLIX-B4-2026, pp. 513-520<br/>
Link to [open-access paper (PDF)](https://doi.org/10.5194/isprs-archives-XLIX-B4-2026-513-2026)<br/>

- Roman, O., Agugiaro, G., Arroyo Ohori, K., Bassier, M., Farella, E. M., Remondino, F., 2026<br/>
**Automatic 3D Building Model Generation for Energy Digital Twins**.<br/>
ISPRS Ann. Photogramm. Remote Sens. Spatial Inf. Sci., XI-1-2026, pp. 447-454<br/>
Link to [open-access paper (PDF)](https://doi.org/10.5194/isprs-annals-XI-1-2026-447-2026)<br/>

- Roman, O., Bassier, M., Agugiaro, G., Arroyo Ohori, K., Farella, E. M., Remondino, F., 2025<br/>
**Scan-to-EDTs: Automated Generation of Energy Digital Twins from 3D Point Clouds**.<br/>
Buildings, 15(22), 4060<br/>
Link to [open-access paper (PDF)](https://doi.org/10.3390/buildings15224060)<br/>
 
- Agugiaro, G., Padsala, R., 2025<br/>
**A proposal to update and enhance the CityGML Energy Application Domain Extension**.<br/>
ISPRS Ann. Photogramm. Remote Sens. Spatial Inf. Sci., X-4/W6-2025, pp. 1-8<br/>
Link to [open-access paper (PDF)](https://doi.org/10.3390/buildings15224060)<br/>

- Gao, W., León-Sánchez, C., Agugiaro, G., 2025<br/> 
**Data-driven energy simulations to evaluate positive energy district potential in Rotterdam**.<br/>
ISPRS Ann. Photogramm. Remote Sens. Spatial Inf. Sci., X-4/W7-2025, pp. 25-32<br/>
Link to [open-access PDF](https://doi.org/10.5194/isprs-annals-X-4-W7-2025-25-2025).<br/>

- Padsala, R., Falay-Schweiger, B., Hainoun, A., Coors, V., 2025<br/> 
**A Data-Driven Urban Digital Twin Approach for Evaluating Positive Energy District Potential Using OGC Standards in Stuttgart**.<br/>
ISPRS Int. Arch. Photogramm. Remote Sens. Spatial Inf. Sci., XLVIII-4/W16-2025, pp. 67–74<br/>
Link to [open-access PDF](https://doi.org/10.5194/isprs-archives-XLVIII-4-W16-2025-67-2025).<br/>

- Gebetsroither-Geringer, E., Padsala, R., Hainoun, A., Agugiaro, G., Biernat, S., Reber, A., Smetschka, B., Gao, W., Horak, D., Falay, B., Coors, V., 2025<br/>
**A participatory planning framework using urban digital twins supporting the co-creation of flexible, Positive Energy Districts**.<br/>
(Schrenk, M., Popovich, V.V., Zeile, P., Elisei, P., Beyer, C., Ryser, J., Trattnig, U., eds)<br/>
REAL CORP 2025 Proceedings/Tagungsband, pp. 65-76. Graz, Austria, 14-16 April 2025. ISBN 978-3-9504945-4-9.<br/>
Link to [open-access PDF](https://archive.corp.at/cdrom2025/papers2025/CORP2025_115.pdf).<br/>

- Bachert, C., León-Sánchez, C., Kutzner, T., Agugiaro, G., 2024<br/>
**Mapping the CityGML Energy ADE to CityGML 3.0 using a model-driven approach**.<br/>
ISPRS Int. Journal of Geo-Information, MDPI, 13(4)<br/>
Link to [open-access PDF](https://www.mdpi.com/2220-9964/13/4/121/pdf?version=1712227125).<br/>

- Agugiaro, G., Benner, J., Cipriano, P., Nouvel, R., 2018<br/>
**The Energy Application Domain Extension for CityGML: Enhancing interoperability for urban energy simulations**.<br/>
Open Geospatial Data, Software and Standards, 2018 3:2. SpringerOpen, United Kingdom<br/>
Link to [open-access PDF](https://opengeospatialdata.springeropen.com/counter/pdf/10.1186/s40965-018-0042-y.pdf).<br/>

# Funding

Development of the new Energy ADE started in spring 2024 within the European **[DigiTwins4PEDs](https://digitwins4peds.eu/)** project. The project is funded by the European Commission under the Horizon Europe Partnership scheme. The [DUT Call 2022](https://dutpartnership.eu/calls/dut-call-2022) also contributes to the Urban Transition Mission of Mission Innovation as part of the MICall 2022 initiative.

Development of the Energy ADE is continuing within the European **[FlexPED](https://flexped.eu/)** project. The project is funded by the European Commission under the Horizon Europe Partnership scheme. The [DUT Call 2024](https://dutpartnership.eu/calls/dut-call-2024) also contributes to the Urban Transition Mission of Mission Innovation as part of the MICall 2022 initiative.

In the Netherlands, research work is carried out within the **[RenoDAT](https://3d.bk.tudelft.nl/projects/renodat/)** project, funded by the Dutch Research Council. 

In addition, several other partners have joined on a volunteer basis as enthusiastic contributors, early testers or technology enthusiasts.
