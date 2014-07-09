Illumina sequencing centers other than the BMC give you three sequence files: a forward fastq, a reverse fastq, and an index fastq. The Smile Train is currently set up to leave Two-File Station, which means that you'll need to put the index reads into the headers of the forward and reverse reads.

There is a utility script that will do this. To convert `for.fastq`, `rev.fastq`, and `ind.fastq` into new fastqs `new_for.fastq` and `new_rev.fastq`, issue

`/path/to/SmileTrain/util/convert_3file_to_2file.py for.fastq rev.fastq ind.fastq new_for.fastq new_rev.fastq`

This can be a little slow, so be sure to _not_ run it on the head node.