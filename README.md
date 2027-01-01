# Genome explorer

A small Windows app that shows a DNA sequence in one window. You can zoom from a whole chromosome down to single letters. For human chromosome 21 you can also search known mutations from ClinVar, the US National Institutes of Health's public database of mutations and health conditions.

It is written in [Blood](https://github.com/anomalyco/blood) 0.0.28 and has been tested on Windows 11.

![A mutation in the SOD1 gene, chosen from the search results](screenshot.png)

## Warning

This app is for learning only. Do not use it for diagnosis or medical decisions. The mutation ratings come from the laboratories and researchers who submit them to ClinVar, and NIH does not independently verify them. If you have a question about your health, see a healthcare professional.

## Download

Get the zip from this repository's [Releases page](../../releases), unpack it and keep the files together. Double-click `genome.exe` to open the bacterium *E. coli*, or `Chromosome 21.cmd` to open human chromosome 21 with the mutation search.

It needs 64-bit Windows and a processor with AVX2, which most PCs made since about 2015 have. If Windows says `VCRUNTIME140.dll` is missing, install the x64 version of Microsoft's [Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

The app is not signed, so Windows may warn that the publisher is unknown. To open it anyway, choose "More info" and then "Run anyway".

## Get the data

The download above already includes the data. In the source code the `data` folder is missing. To fill it, run these in Git Bash from this folder. The ClinVar download is about 200 MB and is not kept.

```bash
mkdir -p data
curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NC_000913.3&rettype=fasta&retmode=text" > data/NC_000913.3.fasta
curl https://hgdownload.soe.ucsc.edu/goldenPath/hg38/chromosomes/chr21.fa.gz | gzip -d > data/chr21.fa
curl https://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh38/clinvar.vcf.gz | gzip -d | awk -F'\t' '/^##(fileDate|source|reference)/ || /^#CHROM/ || $1=="21"' > data/clinvar-chr21.vcf
```

ClinVar updates this file regularly, so a new download can hold more mutations than the one described here. The app shows the date of the file it opened.

The app looks for mutations in `clinvar-NAME.vcf` next to `NAME.fa`. If the letters in the two files don't match, it stops with a message.

## Build it

With Blood 0.0.28 installed:

```powershell
blood test
blood build -o out\genome.exe
```

One of the tests reads the *E. coli* file, so get the data first.

## Open it

After building it, run these from this folder. The first opens the bacterium *E. coli* and the second opens human chromosome 21 with the mutation search.

```powershell
.\out\genome.exe
.\out\genome.exe data\chr21.fa
```

You can open any other FASTA file that holds a single sequence by giving its path.

## Use it

Scroll to zoom and drag to move. Home shows the whole sequence again. Esc clears the search, or closes the app when there is nothing to clear.

Zoomed in, each letter has its own colour: A is green, C is light blue, G is yellow and T is orange. Zoomed out, blue means few G and C letters and orange means many. Dark grey marks letters nobody has read yet.

The search box takes a gene (`APP`), a condition (`Alzheimer`), an rs number (`rs121912431`), a ClinVar ID or a position. Click a result to go to its exact place and see ClinVar's rating, how well it was reviewed and the conditions linked to it.

The row under the DNA shows where the mutations are. Taller bars mean more mutations, and the legend explains the colours. During a search, mutations that don't match turn grey.

Mutations of 10,000 letters or more, and those without an exact position, are not in the ClinVar file this app uses.

## Data and credits

Mutations: ClinVar (NCBI, NIH), file of 28 December 2026, chromosome 21 only, 52,016 records. Landrum MJ et al. ClinVar: improving access to variant interpretations and supporting evidence. Nucleic Acids Research 2018;46(D1):D1062-D1067. [PMID 29165669](https://pubmed.ncbi.nlm.nih.gov/29165669/). ClinVar asks anyone who passes its data on to credit it ([terms](https://www.ncbi.nlm.nih.gov/clinvar/docs/maintenance_use/)).

Human chromosome 21: genome version GRCh38 (hg38), downloaded from the [UCSC Genome Browser](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/chromosomes/), which makes these files freely available for public use.

*E. coli* K-12 MG1655: NCBI sequence [NC_000913.3](https://www.ncbi.nlm.nih.gov/nuccore/NC_000913.3). NCBI places no restrictions on the use or distribution of its sequence data ([policy](https://www.ncbi.nlm.nih.gov/home/about/policies/)).

## Licence

The code is under the [MIT licence](LICENSE). `genome.exe` also contains parts of Blood and the work it builds on, listed in [THIRD-PARTY.txt](THIRD-PARTY.txt). These licences do not cover the data, which comes from the sources above.
