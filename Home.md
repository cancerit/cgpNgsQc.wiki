## cgpNgsQc

Collection of code for checking NSG sequencing results.

### Modules

* #### CompareGenotypes.pm

* #### VerifyBamId.pm

* [ValidateSampleMetaAndBamHeader.pm](https://github.com/cancerit/cgpNgsQc/wiki/ValidateSampleMetaAndBamHeader.pm)

### Executables
* #### compareBamGenotypes.pl

    Compare a set of BAM files from the same donor.

        Required parameters:
        -outdir       -o    Directory for output.
        -tumour_bams  -tb   Tumour BAM file(s) to process.
        -normal_bam   -nb   Normal BAM file to process.
        
        Optional parameters:
        -json         -j  Output summary as JSON string '-' for STDOUT.
        
        Other:
        -help         -h  Brief help message.
        -man          -m  Full documentation.
        -version      -v  Shows version.

* #### verifyBamHomChk.pl

    Runs verify BAM

        Required parameters:
        -outdir   -o  Directory for output
        -bam      -b  BAM file to process

        Optional parameters:
        -snps     -s  VCF file of SNP locations as described here:
                      http://genome.sph.umich.edu/wiki/VerifyBamID
                      ([b]gzip compressed works too)
                      defaults to included GRCh37 SNP6 loci.
        -downsamp -d  Subsample the SNPs at rate of 1 in X [1]
        -ascat    -a  Exclude LOH regions based on ASCAT segments file []
        -json     -j  Output summary as JSON string '-' for STDOUT.

        Other:
        -help     -h  Brief help message.
        -man      -m  Full documentation.
        -version  -v  Shows version.

* #### validate_sample_meta.pl

    Validate sample meta data and corresponding bam files, upon successful validation, UUIDs will be assigned and md5sum of bam files will be produced. 

    If the bam header satisfies pan-prostate bam header requirements (SQ lines and CL lines are checked for this) as well, it'll be labeled as 'pp-remapped', 'raw' if it does not.  

        Required parameters:
          -in          -i    Input file. First column must be DONOR_ID.
          -out         -o    Output file (It'll be in the format as specified with '-format'.
                             Extension name will be added when missing).
          -format      -f    Input file format (xlsx, xls or tsv. Optional, default to tsv).
          -check-all   -a    Optional, check all reads in a bam instead of the first million reads.
                             Use when some of RG IDs were not found in the first million reads.

        Other:
          -help        -h    Brief help message.
          -man         -m    Full documentation.
          -version     -v    Shows version.

        OPTIONS

          -input       Input file name. The input can be in tsv, xlsx or xls format.
                       First line will be taken as header (column names) 
                       if it starts with '#' or 'Donor_ID', otherwise it'll be considered as no header.
          -out         Output file name. 
                       It'll be in the format as specified with '-format'.
                       Appropriate extension name will be added if it's missing.
                       On a successful validation, if input format is 'xls' or 'xlsx', 
                       an tsv file will be generated as well.
          -format      Input file format [tsv|xlsx|xls]. Default to 'tsv'.
          -check-all   Check all reads in a bam to validate read groups.
                       Optional, use when reads of a read group are NOT in the first million reads.
          -help        Prints the help for this script
          -man         Prints the man page for this script

  
    **A successful validation requires following fields in the input file:**

    * Donor ID
    * Tissue ID
    * Sample ID (should be unique as well)
    * is_normal (Y/N, Yes/No, indicate if a sample is normal sample or not a normal sample, ie: a tumour sample)
    * relative_file_path (an existing bam file, with at least a million reads and satisfying **requirements** below)

    **Bam requirements:**

    * The bam should have Read Group (RG) line(s), and each has ID tag, library (LB) tag, platform (PL) tag and sample (SM) tag
    * ID tag value must be unique, and there must be reads in the bam been signed with the ID. The script will check the first million reads to validate this, but you can use "-check-all" option if you suspect that reads of some IDs only appears after 1 million reads
    * PL tag value must be one of the allowed values defined in SAM format (https://samtools.github.io/hts-specs/SAMv1.pdf)
    * SM tag value must be the corresponded Sample ID
    * All reads in the bam should have RG ID assigned, and the assigned ID must be declared in one of the RG lines in header
