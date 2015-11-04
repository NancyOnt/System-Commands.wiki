###Get information from text file with tabs or delimiters (use 'tr' and 'cut')

Using this two commands 'tr' and 'cut' we can give an easy instruction to get part of the information from a file with this format in every line:

ilo-IL0765|ilo|Idiomarina loihiensis L2TR|242

NancyOnt$ cat RiboswitchesSinTerminador | tr "\|" "\t" | cut -f1 -d$'\t'

ilo-IL0765

**'tr'** is use to make a transformation of the delimiter "|" to  a tab "\t"

**'cut'** is use to get the information that is in tabulator table, we can use the option -f to get any column in the table and we defind with -d$'\t' that the delimiter is a tabulator




