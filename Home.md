Welcome to the Gen711Final wiki!

This process outlines the adventure of making a gene ⁣tree for CNTNAP2 and FOXP2

Workbook: 

Files downloaded using Curl -LO
*original files downloaded were not pep.all files and did not have genes labeled*

Unzipped using gzip -d

Unwrapped using awk '{if(NR==1) {print $0} else {if($0 ~ /^>/) {print "\n"$0} else {printf $0}}}' Gorilla_gorilla.gorGor4.pep.all.fa.gz > gorilla_unwrap.fa

searched for CNTNAP2 gene in each unwrapped fasta using: grep "CNTNAP2" -A 1 gorilla_unwrap.fa 

once confirmed that gorilla unwrap contained CNTNAP2 a new file was created with just that gene using: > grep "CNTNAP2" -A 1 gorilla_unwrap.fa 

*At this point multiple files were discovered not to have the genes of interest, despite the fact that it is well known that they have these genes.  Other names for the genes were searched but nothing was found so that led to organisms being left of the final phylogenetic tree*

Headers were changed for the files using: awk '/^>/{print ">chimp_" ++i; next}{print}' chimp_unwrap_gene.fa > header_chimp.fa

*changing headers was necessary for the formatting of the trees and ease of use

The files were then all combined into one using: cat header_chimp.fa header_gibbon.fa header_gorilla.fa header_guineapig.fa header_human.fa header_monkey.fa header_mouse.fa header_orangutan.fa header_parrot.fa header_tarsier.fa > CNTNAP2_all.fa

Mafft was then used with automatic settings for multiple sequence alignment: mafft --auto CNTNAP2_all.fa > CNTNAP2_mafft.fa

IQTREE then used the Mafft output to make 1000 iterations of trees to find a maximum likelihood tree:

iqtree -s CNTNAP2_mafft.fa -m LG -bb 1000 -pre speech

The cat of the speech.contree file created was then used in Figtree to create the gene tree.

This process was repeated for FOXP2