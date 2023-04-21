# MTF_prediction

Here is the code used to perform the analysis of the paper. Inside the folders you can find the _awk_ files to obtain the proper transmembrane domain. Also, _tf_running_captum.py_ is the python modify version to obtain Captum interpretation.

### UniProtKB 2022_05 Version Used

#MEMBRANE PROTEINS

`
(organism_id:9606) AND (reviewed:true) AND (keyword:KW-0472) #human -> 7663
`

`
(organism_id:10090) AND (reviewed:true) AND (keyword:KW-0472) #mouse -> 6527
`

## FOR CYTOPLASMIC

#### Filter search from UniProt
`
(organism_id:9606) AND (reviewed:true) AND (ft_topo_dom:cytoplasmic) #human
`

`
(organism_id:10090) AND (reviewed:true) AND (ft_topo_dom:cytoplasmic) #mouse
`

#Download data GFF from Uniprot

#### Filter to obtain only Cytoplasmic domains

`
grep "Cytoplasmic" cytoplasmic.gff > cytoplasmic_filtered.gff
`

#### AWK to adapt to UniProt format

`
awk -F "\t" '{print $1"["$4"-"$5"]"}' cytoplasmic_filtered.gff > cytoplasmic_filtered_IDs.csv
`

#Download fasta with these coords with "Retrieve/ID mapping", from "UniProtKB AC/ID" to "UniProtKB", format: FASTA (saurce list)

#### Run DeepTFactor
ccccccccccccccccccccccccccccccccccccccccccc