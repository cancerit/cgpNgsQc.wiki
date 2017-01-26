# module ValidateSampleMetaAndBamHeader.pm

     Hidden options:
       mod                0 - test mode, method 'validate_samples()' will return array
                          references instead of printing to files
       count_base_number  default to 1,000,000, indicate that the code will check bam
                          reads million by million to validate read groups. Can use a
                          much smaller number for test. **Note:** this is also the
                          threshold of minimum number of reads required in a bam file.
       genome_build       default to 'GRCh37d5', can change to other genome build, but
                          the file bam_headers/$genome_build.header must exist in the
                          share folder. The file is essentially just the header section
                          (SQ lines, to be precise) of a bam, whose reference is the 
                          desired genome_build.