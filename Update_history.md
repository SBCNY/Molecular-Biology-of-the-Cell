<b>Update history</b><br>
November 27, 2026
<br>
- The beta version of MBCO v2 has been added to MBC PathNet and to the 'MBCO_datasets' folder in the main directory. Please look at our referenced bioRxiv preprint for details.
- We added the new menu 'Enrich2Net' that allows upload of external enrichment results to generate SCP networks and figures.
- The 'SCP networks' menu now offers options to draw nodes and pie charts without black borders and to label SCPs with abbreviations instead of full names.
- The 'Enrichment' menu now allows to sort predicted pathways for non-MBCO ontologies in bardiagrams by level or depth as well.

November 27, 2026
- The Molecular-Biology-of-the-Cell repository, as updated on October 1, 2026, has been archived on Zenodo (https://DOI.org/10.5281/zenodo.24582877).

October 1, 2026
- An error occurring during the preparation of more recent Gene Ontology datasets was fixed.
  
February 16, 2026
- An error occurring during the preparation of more recent Reactome datasets was fixed.

December 01, 2025
- MBC PathNet has been published in Bioinformatics Advances. We updated the publication link in the application.

July 25, 2025
- Updates in content and format of the explanation texts and guidance tours
- Updates in the command-line arguments
  
June 6, 2025
- For a brief introduction of our application we generated a website (www.iyengarlab.org/pathnet/) and added the link to the 'Tips'-menu.
  
June 3, 2025
-	We added the new menu ‘Ontologies / Species’ that allows selection of 11 species for the 8 selectable ontologies (or ontology namespaces). If gene-pathway annotations do not exist for a species of interest, the application will map human gene-pathway annotations to the species of interest using NCBI and, if available for the selected species, MGI orthologues.
-	We provide Windows and Linux command line code for the download of all third-party datasets used by any functionality of our application.
-	We introduced a tour for each menu as well as an overall tour and mini tour, explaining the main functionalities of the application.
-	Besides generating networks that can be visualized using the yED Graph Editor, the application can now also generate networks and style files for import into Cytoscape.
-	After every data upload the application will save the last selections within the ‘Read data’-menu including the input data directory for automatic reimport after restart.
-	After each analysis, the application saves all selected parameters into the ‘Input_data’ subdirectory within the specified results directory for potential reimport by the functionalities of the ‘Read data’-menu. This parameter file will now also contain the specified ‘Results’ directory. Since the application always searches for that parameter file within any specified data directory, established parameter settings can be easily applied to any dataset, by copying that text file into the specified data directory, with or without external modification.
-	We introduced the button ‘Clear, read & analyze’ that allows a complete cycle of data upload and analysis. In combination with automatic import of read data selections of the last data upload and provided parameter settings, this button allows customized data analysis without any further manual interventions.
-	For further automation, the application can now be completely executed from the command line, using supplied parameter settings, mimicking activation of the ‘Clear, read & analyze’-button.
-	The parent child hierarchy of MBCO subcellular processes (SCPs) is enriched by weighted interactions between functionally related SCPs that were predicted from text mining results. These interactions form the basis for the dynamic enrichment algorithm. The ‘Ontology / Species’ menu now enables exploration of those interactions by generating networks that display the top selected percentages of level-2 and level-3 interactions. 
-	If expressed SCP genes are added to SCPs that are also connected by parent child relationships, each gene will only be added to the youngest child to improve clarity. We have modified the algorithm so that a gene expressed in a dataset of interest that maps to a predicted SCP of that dataset is now added to the youngest child SCP predicted by any dataset, rather than only by the same dataset. 

February 19, 2025
- The dataset "LINCS DToxS / predicTox examples" was added as another example dataset.

December 23, 2024
- Within the menu 'SCP networks' the user can select if font sizes of node labels should increase with increasing SCP node sizes. If selected, the user can now define the range of font sizes by specifying minimum and maximum values.
  
November 12, 2024
- For network visualization, we now enforce use of the point separator for writing decimals in graphml files to ensure compatibility with the tested English versions of the yED graph editor in areas where it is common to use the comma separator.
- Updates in the explanation texts

October 15, 2024
- SCP networks generated by our application can be visualized using the graph editor yED. Within yED you can zoom out five times from the 1:1 level before pie charts are visualized as gray squares and node labels disappear. This might limit the number of nodes that can simultaneously be investigated on smaller screens. To offer more flexibility, we now added a text box to the 'SCP networks' menu that allows specification of the font sizes for node labels, in addition to the text box for the specification of node diameters that we added in July.

October 06, 2024
- The ‘Read data’ menu allows specification of names that label the columns within the user-supplied files and will be mapped to the related field within the application. Specified ‘Custom 1’ or ‘Custom 2’ names will be saved, if they allowed successful data upload, and automatically loaded at the next start of the application.
- Optimization of internal algorithms for faster processing of large datasets.
- The application now additionally accepts Reactome and two user-supplied custom ontologies that can be selected using the ‘Enrichment’ menu.
- Within the ‘Enrichment’ menu the user can now define minimum and maximum sizes for Gene Ontology (GO) terms (i.e., biological processes, cellular components and molecular functions). Only terms meeting those cutoffs will be analyzed for enrichment of user-supplied gene lists and used for integration of predicted terms into GO hierarchical networks. Selected cutoffs are applied after population of parent terms with genes of their child terms across all three namespaces. For consistent enrichment results under different size cutoffs, we now re-add all genes of the selected namespace as background genes, if they were removed, because they only map to terms missing the selected cutoffs.
- GO term networks will be generated from the GO directed acyclic graph using parent-child relationships. The ‘SCP networks’ menu now also allows to select to additionally include regulatory relationships. The population of parent terms with the genes of their child terms is not affected by this selection.
- Since networks of pathway relationships of other ontologies can be very large, the user can now specify within the ‘SCP networks’ menu to connect predicted pathways only by pathway nodes lying between them, instead of adding all ancestor pathways that fulfill selected size requirements.

July 05, 2024
-	The graphical interface of the application was updated to address Linux/Mono-related requirements.
-	Generated SCP networks visualize each SCP as a pie chart, where each slice represents one dataset for which the SCP was predicted with significance. It can now be selected that the slice and node areas are proportional to each -log10(p-value) and the sum of all -log10(p-values) of those datasets, respectively. -log10(p-values) predicted by dynamic enrichment analysis will be split equally among all contributing SCPs and multiple split -log10(p-values) for the same SCP will be summed up. Similarly to -log10(p-values), all other selections will also define proportionalities towards the node areas. 
-	A new button allows to select if the text sizes of node labels should increase with increasing node areas.
-	The user can now specify the maximum diameter of an SCP node and if SCP node areas should be scaled uniquely or consistently across different integration groups (i.e., networks) for the same enrichment algorithm (i.e., dynamic or standard).
-	(We also changed the network parameter organization, so that parameters related to node sizes will not be read from saved parameter settings generated with previous versions of the application.) 
-	The dataset order of pie charts (starting at 3h) will now follow the 'Dataset order #' that can be changed using the menu 'Organize Data'.
-	The saved input data file in the results folder 'Input_data' will now also contain the column 'Dataset order #', allowing re-import of the numbers using the functionalities of the 'Read data' menu under selection of the 'MBCO'-column names.
-	Since both Windows and Linux (via Mono) can open the same version, we removed the folder "MBCO_linux_application". Simply execute Mono on the exe-file within the 'MBCO_windows_application' folder.

December 26, 2023
- Updates in bardiagram figures and text boxes
- Update of Tips menu panel

May 25, 2023
- Dataset-specific colors can be uploaded using the functionalities of the menu 'Read data'. It is now possible to define colors in hexadecimal numbers that will be mapped to the closest C# colors by the application. This allows visualization of MBCO enrichment results in the same colors used within other languages, e.g. R or Python. Simply convert the color names to hexadecimal numbers (e.g. using 'col2hex' that is part of the R-'gplots' library) and add these as a new column to the dataset file.

May 23, 2023
- The menu panel 'Set data cutoffs' was redesigned.

March 20, 2023
- Heatmaps allow quick comparison of -log10(p-values) or ranks between the different datasets. If a heatmap contains too many rows (SCPs) and/or columns (datasets), it is split into multiple heatmap blocks. The blocks are now indexed by their position and first sorted by columns, then by rows, allowing easier comparison of the results for the same SCP accross all datasets.
- If the option to visualize only SCPs of interest is selected, the user can now define significance criteria for the heatmap. Fields containing significant -log10(p-values) or ranks will be colored in red or blue. All other fields will be colored in white.

January 13, 2023
- Updates in the menu panel 'Read data' and the explanatory descriptions of the included functionalities.

December 23, 2022
- Additional explanation buttons were added that open descriptions of the included functionalities.

December 20, 2022
- The MBCO application has been compiled on a Linux system using Mono ('mono-project.com') that is "an open source implementation of Microsoft's .NET Framework", "sponsored by Microsoft". To run the linux version, download the compiled 'mono-xsp4' package from 'mono-project.com' and open the application in the terminal with the command 'mono Molecular_Biology_of_the_Cell_Ontology.exe'.
- The graphical library that generates bardiagrams, heatmaps, timelines and network piecharts was switched to ZedGraph. Besides Windows ZedGraph also supports Linux (and Mac) operating systems.
- A new interface was generated that allows investigation of the results within the desktop application.
- The sodium-glucose transmembrane transport ontology was added as a specialized MBCO dataset.
- Pathway networks can also be generated using Gene Ontology. Download and unzip the files 'go-basic.obo' and 'goa_human.gaf' from 'geneontology.org' and copy them into the folder 'GO_datasets'.
- User-defined parameter settings are be specified, saved and re-imported independently for each ontology.
- More explanation buttons were added to the application.

December 5, 2022
- The graphical interface of the application was redesigned, so that all elements adapt to the current screen resolution. In addition, height, width and color scheme can also be adjusted by the user.
- The menu panel 'Organize data' now also allows addition of the dataset order numbers to the dataset names.

October 11, 2022
- The functionalities of the menu panel ‘Read data’ were updated. It is not necessary any longer to define a column that specifies a dataset name.

October 1, 2022
- Besides saving datasets and background genes in the results subfolder ‘Input_data’ we now save the user-selected parameter settings as well. Use of the   functionalities in the menu panel ‘Read data’ will now also re-import the saved parameter settings into the application, allowing quick reproduction of generated   results and recapitulation of parameter settings. 

September 27, 2022
- In the menu panel ‘Select SCPs’ we introduced the option to automatically add or remove all ancestor and/or offspring SCPs of user-selected SCPs. This allows easy   and quick investigation of how experimental gene lists map to complete MBCO parent-child SCP branches.
- The menu panel ‘Define own SCPs’ was updated, including an increase in the size of the list box ‘Genes of the following SCPs will be added to SCP [My SCP]’.
- The menu panel ‘Tips’ was updated.


September 24, 2022
- If the checkbox ‘Read all files in directory’ in the menu panel ‘Read data’ is selected, pressing the ‘Read’-button will read all data files in a given directory. We   extended this functionality, so that all files that contain background genes (i.e., files that end with the label “_bgGenes”) will also be read. Additionally, the   lists of background genes will be automatically assigned to those datasets that contain the same file name without the “_bgGenes” addition. This automatic extension   mimics the manual addition of the background genes, using the ‘Read’- and ‘Automatically assign background genes’-buttons in the menu panel ‘Background genes’.
- The menu panel ‘Background genes’ was updated.
- Memory usage during the generation of PDFs was optimized.


September 20, 2022
- The menu panel 'Example data' was updated.
- A new checkbox was introduced in the menu panel 'Set data cutoffs' that allows permanent removal of not significant genes from the user-supplied
  datasets. Removal of long lists of not significant genes (that will be ignored for enrichment analysis) can speed up the time needed for data organization or analysis.
- Subcellular processes (SCPs) in the network diagrams are visualized as circles to document their integration into the MBCO hierarchy or inferred MBCO networks. If  the same SCP is predicted based on multiple datasets, each dataset will be represented by a different slice. The thickness of the black lines that separate these slices from each other will now be adjusted to the number of slices. This ensures that the color of each slice can still be identified and will not be overlaid by the separation lines, even if the number of slices is very high (>20 or >30).
- The output in the 'Selected parameter' file was updated.
- Empty entries in the text boxes for specification of substring indexes (panel 'Organize data') will be ignored.
- The menu panel 'Select SCPs' allows selection of SCPs that will be shown in all result files (bar diagrams, heatmaps, timelines and SCP-networks), independently of their significance. We updated this functionality, so that the user can specify multiple groups of SCPs at the same time. Our pipeline will generate one set of result files for each group and add the group name to the file names. 
- Since a main purpose of the 'Select SCPs' functionality lies in the visualization of the experimental genes that map to the selected SCPs, we introduced the new checkbox 'Add genes' to this panel. This checkbox becomes visible, once the checkbox 'Ignore significance cutoffs' is selected. The new checkbox is identical with the checkbox 'Add genes' in the menu panel 'SCP-networks', section 'Standard enrichment analysis'. If the new checkbox is checked, all experimental genes that map to the selected SCPs will be added to the network.

July 25, 2022
- The menu panel 'Tips' was updated.
- Two rare conditions that caused an interruption during the generation of bardiagrams or SCP networks were fixed.

June 30, 2022
- To quickly assign integration groups or colors in the menu panel ‘Organize Data’ the user can group multiple datasets together based on shared characteristics,  such as Up/Down statuses, time points or substrings within their names. It is now possible to define multiple substrings by defining multiple substring indexes. The indexes need to be separated by commas. All datasets with the same substrings at the indexed positions will be grouped together.
- The script now writes the data submitted to enrichment analysis as multiple files into the results folder 'Input_data' using the file names specified in the column 'Source'. Similarly, the lists of experimental background genes are written into that folder as well. To repeat a previous analysis, the user can simply read those files using the regular read pipeline in the menu ‘Read data’ (using the ‘MBCO’ column names). The list of background genes can be added using the read and assignment pipeline in the menu panel ‘Background genes’. This way the scripts also avoids automatic screening for some columns that are part of the saved input data files (e.g., column ‘Source’).
- Any rows in an uploaded data file that contain zeros in the column assigned to the 1st value will be removed right after the upload.
- A dataset in an uploaded file is now defined by the same name, Up/Down status, timepoint and integration group. Consequently, rows with the same name, Up/Down status and timepoint combination but different integration groups will be assigned to different datasets.
- Additional buttons will change their color to light blue when pressed. Color will be set back to dark blue, once the requested action is finished.

June 19, 2022
- The pipeline now allows analysis of datasets with the same name, Up/Down status and timepoint, as long as they are assigned to different integration groups.
- The menu panel ‘Tips’ was introduced.
- If a file that assigns multiple integration groups or colors to the same dataset (as defined by a unique dataset name, Up/Down status and timepoint combination) is uploaded, the script will warn the user with an error message and ignore the upload (instead of throwing an exception during an internal correctness check). A similar warning already exists, if the same dataset contains the same gene symbol multiple times.
- The menu panel ‘SCP networks’ was updated.
- The output within the file ‘Selected_parameter’ was updated.
- If an uploaded dataset file contains only zero values within the column that is assigned to the 1st Value in the ‘Read data’ menu, the script will warn the user with an error message and ignore the upload.
- If no column name is specified for the 1st values, all 1st values in the uploaded data files will be set to 1.
- If MBCO dataset files are missing or corrupted, the script will ask the user to download the MBCO application again.

June 11, 2022
- The new check box 'Connect all related SCPs' under ‘Dynamic enrichment analysis’ in the menu panel 'SCP-networks' allows the user to specify visualized SCP-connections in the networks derived from dynamic enrichment analysis. Unchecked, only those SCPs will be connected that were combined to form a context-specific higher level-SCP that meets the significance criteria, defined in the menu panel ‘Enrichment’. These combined SCPs label the same bar in the bardiagram charts for dynamic enrichment analysis. The results text file that documents the significant predictions for dynamic enrichment analysis, lists these SCPs as one entry in the column ‘SCP’, separated by dollar signs. Since an SCP can be part of multiple higher-level SCPs, it can be connected to more than two other SCPs. If the check box is checked, any SCPs will be connected, as long as their interaction is among the top percentages of considered SCP interactions, no matter if they are part of the same significant context-specific higher level-SCP or not. If checked, SCPs will also be connected across different datasets. The top percentages of considered SCP interactions are the same as those used for the dynamic enrichment analysis algorithm and can be modified in the menu panel ‘Enrichment’. 

June 08, 2022
- Any user input for an enrichment, data significance or network parameter that lies outside of the available parameter ranges (e.g., a maximum p-value > 1) will change the text box color to orchid, indicating that those entries will be ignored.
- The text boxes labeled "Top % of SCP interactions for dynamic enrichment analysis" in the menu panel 'Enrichment' allow optimization of the dynamic enrichment algorithm. Changing these values will update the background infered SCP-networks for the next analysis that form the basis of the dynamic enrichment algorithm.

May 15, 2022
- The dataset ‘KPMP reference tissue atlas’ was added as a new example dataset.


