Viral and eukaryotic communities of urban ecosystems across US metropolitan areas


Serghei, Nathan, Igor, Eleazar, David


Microorganisms are ubiquitous in almost every ecosystem on earth, including soil, ocean water, and the human body, and play a number of vital roles in each of these environments (Handelsman 04, Wooley 10). Identifying the microbes present in a sample is critical to understanding what functions are carried out by these organisms and characterizing how disturbances in microbial communities lead to various maladies. Traditionally, microorganisms have been studied via culture-based techniques, in which the microbial organisms were isolated and studied individually in laboratory settings. Such techniques are incapable of capturing the complex relations between hundreds to thousands of different microbial communities in their natural habitats (Handelsman 04, Wooley 10). High-throughput sequencing has revolutionized microbiome research, enabling the study of thousands of microbial genomes directly from their host environments, forming the field of metagenomics. This approach bypasses the traditional culture-dependent bias and allows the study of the composition of microbial communities in their natural habitats across different human tissues and environmental settings (Handelsman 04, Wooley 10). Metagenomic profiling has been proven useful for studying various microbes, including eukaryotic and viral pathogens, that were previously impossible to study in an unbiased way with target 16S ribosomal RNA gene sequencing (Venter 04, Hugenholtz 08, Rosario 11). 

Several existing methods for metagenomic profiling have proposed using ‘marker genes’ to identify the species present in a sample. This method has been shown to be efficient and accurate at estimating the presence and relative abundances of bacteria and archaea in a sample (Liu 11, Segata 12, Troung 15). However, approaches based on marker genes have some limitations with identifying viral and eukaryotic genomes. One approach is to use genes that are considered ‘universal’ (Liu 11), but this is problematic for viruses, which are comprised mostly of novel sequences and do not share any single common gene (Willner 13, Wooley 10, Edwards 05). Another approach utilizes genes that uniquely identify a given clade (Segata 12, Troung 15), but these can only use the relatively small number of reads that map to these specific regions of the genome (Wood 14), leading to poor sensitivity (Sczyrba 17). This is particularly problematic for eukaryotic genomes, which are usually long and comprised mostly of noncoding regions, leading to poor read utilization (Gilbert 11, Hugenholtz 08, Cowan 05). Recent approaches based on k-mers have overcome these issues and improved run time dramatically (Wood 14), but have encountered issues with memory usage and sensitivity (Corvelo 17, Sczyrba 17).

To study viral and eukaryotic communities across urban ecosystems, we have used miCoP, we have used a newly developed computational method able to profile all the microorganisms in a sample, including bacteria, archaea, viruses, fungi, and plasmids, and other single- and multi-cell eukaryotes.  In contrast to another method, able to use only a small fraction of reads by mapping those on the marker genes. Our method attempts to use all the reads by mapping them onto the most complete compendium of reference genomes. To do this, we combine reference databases for all of these organisms and map the shotgun sequence reads to these databases. This method uses more reads and identifies more organisms than existing methods. In the past, the limitation for mapping metagenomic sequences has been speed, but recent ultrafast alignment methods and improvements in computing hardware have made this method computationally feasible. We use the protein alignment tool Diamond, which is 20,000 times faster than BLASTX with similar sensitivity. Since Diamond aligns genomic reads to a protein sequence database, we perform six-frame translation on our genomic databases. After alignment is performed with Diamond, we use a quality filtering method to eliminate low-quality matches. Finally, we estimate the relative abundance of each species in the sample. Results on the simulated datasets show that our method outperforms current state-of-the-art methods by identifying more species in a sample, identifying low-abundance species, and utilizing more reads overall. 

We have used the metagenomics data provided in the MetaSUB Inter-City Challenge (CAMDA 2017. The dataset was composed of metagenomics samples collected from subway stations across US metropolitan arreas: New York (n= 1572), Boston (n=141), and Sacramento (n=18). 
We have randomly selected 65 samples from New York subway stations. In total 224 samples were available for the analysis of microbiome composition and diversity across US metropolitan areas.  Prior to the analysis, we have filtered reads originated from human endogenous retroviruses and reads originated from phiX174 enterobacteria phage. PhiX174  is routinely used as a part of the sequencing protocol. 

We first study virome composition within and across subway stations.  Using miCoP we were able to detect 129 viruses. We apply stringent criteria, where we detect the presence of the viral organism if its genome is covered at least with 1000 reads. Among the viruses, we detect skin-associated viruses, including Molluscum contagiosum virus.  Among other viruses, we detect numerous phages, Bacillus prophage, Erwinia phage, Shigella phage, and others. In general, we observe urban virome (consortium composed of vast arrays of viruses) to be station- and area-specific.This effect can be partially attributed to a smaller fraction of reads originated from virome compared to the total number of reads from metagenomic samples.  In particular, in the sample from the Boston subway system with low coverage median of 48,000 reads per samples, compared to million of reads being available for both New York and Sacratemno metagenomics samples. 





[David, Can you please prepare the figure]
Figure 1. Composition of urban virome across US metropolitan areas. Examples of the most covered viral organism are presented. (a) Skin-associated virus present in one station of Boston subway system 
(2) New York (3) Sacramento


Applying similar criteria and filtering fungus organism with less than 100 reads support, we detected 
2788 distinct fungus species, present in at least one subway station. Some of those species were previously reported to be part of the urban ecosystem in the Boston metropolitan area (Hsu, Tiffany, et al. 2016). For, example a fungus widely present within the metropolitan area ecosystem, and across the continent, was Malassezia supported on average with 2 million reads across 92 subway stations (2% relative abundance).  

The most widely-spread fungus present in every of 224 samples, was Pythium aphanidermatum, a soil borne plant pathogen from the taxonomic class,  known as water molds (Oomycetes). Pythium aphanidermatum was supported by 13459 reads on average per sample. Another common fungus from Aspergillus genus, its black colonies are commonly reported from indoor environments (Samson, Robert A., et al. 2002). We observe a widespread of plant and soil fungi across the subway station. Some of those were present at the surfaces of many subway stations. For example, Albugo laibachii, a plant fungus present in 179 subway stations across 3 metropolitan areas. Otehr were city- and station- specific. For example, a Coccidioides immitis, known to resides in the soil the southwestern regions of the United States. We observe 60% of detected fungi to be present on more than 15 samples, with many of those spread across 3 metropolitan areas. 


[David do you have time to prepare the heapmap]
Figure 2. The composition of fungi communities across US metropolitan areas. 


In conclusion, we have used miCoP to obtain the composition of urban virome and eukaryome across multiple subways stations across US metropolitan areas.  We observe viruses are station-specific, suggesting that composition of virome is shared by location and human populations which are distinct across station. On another hand, eukaryome was composed of species several of those widely spread across vast majority of the station. Given the widespread of those species (e.g. Aspergillus and Pythium aphanidermatum), they can be claimed as typical North American urban eukaryome. Detection of a large number of eukaryotic species typical for soil and plans , suggest a link between an urabn and agricultural microbiome.  









