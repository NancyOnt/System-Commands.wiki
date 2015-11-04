We can get information of a tabular table with **'cut'**:
 
cut '-f' -d$'\t'

example

cat TablaInfoRiboswitches | cut -f2 -f10 -d$'\t'

'cut' is use to get the information that is in tabulator table

we can use the option -f to get any column in the table and we defind with -d$'\t' that the delimiter is a tabulator

We can use other functions to organize the information

using **'sort'**

sort -k8n TablaInfoRiboswitches | cut -f2 -f10 -d$'\t' > RegRegIDsecuence



