===Purpose===
#Continue work from A2
#Analyze the differential expressed gene and over-representing threshold analysis
<br>
===Duration===
'''Estimate Duration''': ~12hr

'''Actual Duration''':~24hr<br>
'''Date Started''':2022-03-14
'''Date Finished''':2020-03-15
<br>
===Procedure===
#Reload the normalized data from assignment 1 from GEO with id GSE160499.
#Defining the sample groups, I separate the patient based on their level of expression high versus low
#Show the pre-normalizing result with boxplot and desnity plot 
#Visualize the post normalization data with MDS
#The next step is differential gene expression analysis
#Calculating p values based on high verses low expression using the R function glmQLFTest() and I choose BH method for multitest correction
#After differentiated gene expression analysis the result is visualized by volcano and heatmap
#The next step is to fo the Thresholded over-representation analysis section using Gprofiles
#I choose GO:BP,REAC and wiki pathways because they are very comprehensive
#G profiles is web-based analysis tool therefore I need to do the analysis on website and up;pad picture to R local folder
#Then I answer the questions in report and look through paper that support my evidence

===Result===
The detailed result will be shown in the report as post in code github
===Conclusion===

In some degree the over-representation results show the pathways about hematopoietic pathways which is a feature of AML patients. AML is a disease that result in abnormal comosition of hematopoietic cells. The upregulating in hemopoiesis pathway indicates that patients are have aberrant pattern of blood cells. In addition, the pathway that downregulating are pathways involves in cell proliferation and apoptosis.The paper had indicates that patients with  Nrf2 over expression have  ability to protect AML cells from apoptosis, therefore genes that involves in apoptosis is downregulated.

In the upregulating over-representing analysis result, there are many structural gene such as genes that involves in ECM. In Izzi et.al(2017)'s paper indicates that acute leukemia will change the microenvironment and give rise to leukemia clones.ECM genes played significant roles in shaping the stromal cell-derived extracellular matrix environment for lukemia stem cell that is suitable for give rise to leukemia stem cells.There are around 80 ECM genes are cahracteristizes as leukemia cells.

In conclusion the analysis result is consisted with the paper's finding.



===Cross-Reference===

1.Lecture modules:https://q.utoronto.ca/courses/248455/files/19147947?module_item_id=3463364
2.Liu, P., Ma, D., Wang, P. et al. Nrf2 overexpression increases risk of high tumor mutation burden in acute myeloid leukemia by inhibiting MSH2. Cell Death Dis 12, 20 (2021). https://doi.org/10.1038/s41419-020-03331-x
3.Edge R https://bioconductor.org/packages/release/bioc/html/edgeR.html
4. GEOmetadb https://bioconductor.org/packages/release/bioc/html/GEOmetadb.html
5.Izzi, V., Heljasvaara, R., & Pihlajaniemi, T. (2017). Understanding the extracellular matrix in acute myeloid leukemia. Haematologica, 102(11), 1807–1809. https://doi.org/10.3324/haematol.2017.174847 



