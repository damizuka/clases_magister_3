# clases_magister_3
##Commands used
printf 'sample_id\tvariant_class\tchromosome\tposition\treference\talternative\tprotein_change\n' > results/coding_mutations.tsv

bcftools query -i 'INFO/CLASS!="Silent"' -f '%INFO/TUMOR_SAMPLE\t%INFO/GENE\t%INFO/CLASS\t%CHROM\t%POS\t%REF\T%ALT\t%INFO/PROTEIN_CHANGE\n' ../clases_magister/dataset/somatic_snvs.vcf >> results/coding_mutations.tsv
