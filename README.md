# Genome Explorer

Genome Explorer is a Windows application for viewing a DNA sequence at any scale, from a whole chromosome down to single letters. For human chromosome 21, it also searches known mutations from ClinVar, the US National Institutes of Health's public database of mutations and health conditions.

It is written in [Blood](https://github.com/anomalyco/blood) 0.0.28 and has been tested on Windows 11.

![A mutation in the SOD1 gene, chosen from the search results](screenshot.png)

## Disclaimer

This application is intended for learning only and must not be used for diagnosis or medical decisions. The mutation ratings come from the laboratories and researchers who submit them to ClinVar, and NIH does not independently verify them. Questions about your health should be directed to a healthcare professional.

## Download

The zip file is available on the [Releases page](../../releases). After unpacking it, keep the files together. `genome.exe` opens the bacterium *E. coli*, and `Chromosome 21.cmd` opens human chromosome 21 with the mutation search.

The application requires 64-bit Windows and a processor with AVX2, which most PCs made since about 2015 have. If Windows reports that `VCRUNTIME140.dll` is missing, install the x64 version of Microsoft's [Visual C++ Redistributable](https://learn.microsoft.com/en-us/cpp/windows/latest-supported-vc-redist).

The application is not signed, so Windows may display a warning about an unknown publisher. To continue, choose "More info" and then "Run anyway".

## Preparing the data

The download already includes the data, but the source code does not. The following commands create the `data` folder. Run them in Git Bash from the project folder. The ClinVar download is about 200 MB and is not kept.

```bash
mkdir -p data
curl "https://eutils.ncbi.nlm.nih.gov/entrez/eutils/efetch.fcgi?db=nuccore&id=NC_000913.3&rettype=fasta&retmode=text" > data/NC_000913.3.fasta
curl https://hgdownload.soe.ucsc.edu/goldenPath/hg38/chromosomes/chr21.fa.gz | gzip -d > data/chr21.fa
curl https://ftp.ncbi.nlm.nih.gov/pub/clinvar/vcf_GRCh38/clinvar.vcf.gz | gzip -d | awk -F'\t' '/^##(fileDate|source|reference)/ || /^#CHROM/ || $1=="21"' > data/clinvar-chr21.vcf
```

ClinVar updates this file regularly, so a newer download may contain more mutations than the version described here. The application displays the date of the file it opened.

Mutations are read from `clinvar-NAME.vcf` in the same folder as `NAME.fa`. If the letters in the two files do not match, the application stops with a message.

## Building from source

Building requires Blood 0.0.28. One of the tests reads the *E. coli* file, so prepare the data first.

```powershell
blood test
blood build -o out\genome.exe
```

## Running the application

Run these commands from the project folder after building. The first opens *E. coli*, and the second opens human chromosome 21 with the mutation search.

```powershell
.\out\genome.exe
.\out\genome.exe data\chr21.fa
```

Any other FASTA file that holds a single sequence can be opened by giving its path.

## Usage

Scroll to zoom and drag to move. Home returns to the whole sequence. Esc clears the search, or closes the application when there is nothing to clear.

At close zoom, each letter has its own colour: A is green, C is light blue, G is yellow and T is orange. At wider zoom, blue indicates few G and C letters and orange indicates many. Dark grey marks letters that have not been read yet.

The search box accepts a gene (`APP`), a condition (`Alzheimer`), an rs number (`rs121912431`), a ClinVar ID or a position. Selecting a result moves the view to its exact position and shows ClinVar's rating, its review status and the conditions linked to it.

The row below the DNA shows where the mutations are. Taller bars represent more mutations, and the legend explains the colours. During a search, mutations that do not match turn grey.

Mutations of 10,000 letters or more, and those without an exact position, are not in the ClinVar file used here.

## Data and credits

Mutations: ClinVar (NCBI, NIH), file of 28 December 2026, chromosome 21 only, 52,016 records. Landrum MJ et al. ClinVar: improving access to variant interpretations and supporting evidence. Nucleic Acids Research 2018;46(D1):D1062-D1067. [PMID 29165669](https://pubmed.ncbi.nlm.nih.gov/29165669/). ClinVar asks anyone who passes its data on to credit it ([terms](https://www.ncbi.nlm.nih.gov/clinvar/docs/maintenance_use/)).

Human chromosome 21: genome version GRCh38 (hg38), downloaded from the [UCSC Genome Browser](https://hgdownload.soe.ucsc.edu/goldenPath/hg38/chromosomes/), which makes these files freely available for public use.

*E. coli* K-12 MG1655: NCBI sequence [NC_000913.3](https://www.ncbi.nlm.nih.gov/nuccore/NC_000913.3). NCBI places no restrictions on the use or distribution of its sequence data ([policy](https://www.ncbi.nlm.nih.gov/home/about/policies/)).

## Licence

The code is under the [MIT licence](LICENSE). `genome.exe` also contains parts of Blood and the work it builds on, listed in [THIRD-PARTY.txt](THIRD-PARTY.txt). These licences do not cover the data, which comes from the sources above.
