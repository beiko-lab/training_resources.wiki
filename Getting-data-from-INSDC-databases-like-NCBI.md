You have many options for getting data out of the main sequencing databases such as NCBI-GenBank/EBI-ENA/DDBJ (collectively known as the [INSDC](http://www.insdc.org/) databases.  These are summarised [here](https://www.ncbi.nlm.nih.gov/guide/howto/dwn-records/) among other places.

1. Manually browsing the relevant sub-database e.g. gene, protein, assembly, refseq etc. via the [web search](https://www.ncbi.nlm.nih.gov/search/)

2. Using the [batch-entrez](https://www.ncbi.nlm.nih.gov/sites/batchentrez) service to query using a list of accessions.

3. Using the [NCBI command-line tools](https://www.ncbi.nlm.nih.gov/home/tools/) including:
   - [entrez-direct](https://www.ncbi.nlm.nih.gov/books/NBK179288/) is a general set of composable tools to perform all the entrez functions
   - [sra-toolkit](https://trace.ncbi.nlm.nih.gov/Traces/sra/sra.cgi?view=toolkit_doc) a set of tools for specifically downloading raw sequencing data.

4. Within a script using the entrez programming libraries built into [biopython](https://biopython.org/docs/latest/api/Bio.Entrez.html?highlight=entrez#module-Bio.Entrez) or [bioperl](https://bioperl.org/howtos/EUtilities_Cookbook_HOWTO.html)

5. Via the new [NCBI datasets](https://www.ncbi.nlm.nih.gov/datasets/) web interface and tools, this is still being actively developed but is very powerful.