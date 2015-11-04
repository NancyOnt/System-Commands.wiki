To give format from a line file to a FASTA file, we can use the commands **'sed'** and **'tr'**

If we have a file with line format like this:

tpr-Tpau_3748    gaccgtgcga

We can use the comand **'sed'** with the option -E to add or change a element in a chain

>sed -E 's/^(.*)/>\1/'

this means that in the start of the chain you add a '>'

`>`tpr-Tpau_3748 gaccgtgcga

Then we can change the tabulator for a enter with **'tr'**

>tr "\t" "\n"

`>`tpr-Tpau_3748

gaccgtgcga 