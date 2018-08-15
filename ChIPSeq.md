Welcome to the ChIPSeq wiki!
# motif_location_on_sequence 
This function helps you to locate motifs on the reference fasta sequences provided by the user. 
As a prerequisite user have to provide the list of motifs and reference fasta sequence. User have to mention if he wants to display percentile location i.e. in case of ChIPSeq peaks when the binding site have variable lengths displaying percent position makes more sense. Or you can just plot the start of the motif on the sequence.
This function takes into account the reverse complement of the motif while finding the motif so no need to worry about the motifs on complementary strands.
***

Run the function as:


## motif_location_on_sequence(fastaSequence, mymotifs,"outfile",x = "start")
## Output
1. outfile_GenesWithMotifs.txt
2. Location of motif
![Location of motif](https://www.dropbox.com/s/flq8wg5llg35x19/motif_location_on_sequence.png?dl=0)