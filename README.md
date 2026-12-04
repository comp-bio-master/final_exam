# Computational Biology Final Exam (Extra Credit)

This extra-credit final exam is for undergraduates only. Each person must work independently. You may use any and all resources at your disposal, including the book, the lectures, the internet, and generative AI. You may not collaborate with other individuals on the exam.

You are responsible for the accuracy of your answers and the functionality of the code you submit. 

Begin by cloning your GitHub repo to your computer. Clone the repo into a location whose **entire directory path contains no spaces**. I recommend cloning into your home directory (`~`), particularly if you are using Ubuntu on Windows (WSL). Some BLAST commands have trouble with spaces in database paths, even when the paths are quoted.

Navigate to the repo in your `bash` terminal and complete your work in this repo. Do not modify the original data files. When you have finished, commit your changes and push them to GitHub.

## DNA Barcoding

For the final exam, you will perform DNA barcoding on samples collected during the [2019 Texas BioBlitz](https://naturalhistory.si.edu/research/invertebrate-zoology/news-and-highlights/marinegeo-bioblitz-2019).

This will involve installing the command line BLAST software package, constructing a local reference database, running BLAST searches from the `bash` command line, and making graphs of the output using `R`. You will also assess the quality of the data and the evidence for species identification.

Rather than submitting your searches to the shared BLAST servers at NCBI, we will search a small reference database containing sequences downloaded from GenBank. Once you have cloned the repo and installed BLAST, you will not need an internet connection to run the BLAST searches.

---

### Installing BLAST

BLAST (Basic Local Alignment Search Tool) is used to compare a query sequence to other sequences, such as those available in GenBank, and assess the similarity of the sequences.

We will install BLAST+ using `conda`, just as we installed packages in Conda environments during the Python portion of the course. This allows us to install the software and its dependencies without modifying the system-wide installation of software on your computer.

Useful resources:

* [BLAST Command Line Applications User Manual](https://www.ncbi.nlm.nih.gov/books/NBK279690/)
* [BLAST on Bioconda](https://anaconda.org/bioconda/blast)

Open your `bash` terminal (Ubuntu if you are using WSL). Create a new Conda environment containing BLAST+:

```bash
conda create -n final_exam \
    -c conda-forge \
    -c bioconda \
    --strict-channel-priority \
    blast=2.17.0

conda activate final_exam
```

These commands are applicable to Intel/AMD Linux computers (including WSL) and both Intel and Apple Silicon Macs. If you are running Linux or WSL on an ARM processor and BLAST 2.17.0 is unavailable for your platform, use `blast=2.16.0` in the `conda create` command instead.

Confirm that you are using the BLAST installation in your active Conda environment, check the version, and view the manual:

```bash
which blastn
blastn -version
which makeblastdb
which blastdbcmd
blastn -help
```

The paths returned by `which` should point to the `bin` directory inside your active `final_exam` environment. You can check the location of that environment with `echo "$CONDA_PREFIX"`.

If you already have another version of BLAST installed, it may occur earlier in your `PATH` than the Conda installation. To fix that temporarily in your current terminal, run:

```bash
export PATH="$CONDA_PREFIX/bin:$PATH"
hash -r
which blastn
blastn -version
```

Check again that you are using the intended version.

If `blastn` is not found, confirm that you have successfully created and activated the `final_exam` Conda environment. You can use `conda env list` to see your environments and `conda list blast` to check whether BLAST is installed in the active environment.

You will need to activate the environment again if you open a new terminal to run BLAST. The reference FASTA file for this exercise is already included in your repo; you do not need to download any additional sequence data.

---

### Constructing a Local BLAST Database

The original BLAST search of the BioBlitz sequences against the nucleotide database at NCBI generated the results in `results_blast.out`. I extracted the unique accession numbers of the sequences that matched the BioBlitz sequences and downloaded the corresponding reference sequences from GenBank. I excluded two records containing entire nuclear chromosomes, leaving 2,039 reference sequences, including COI sequences and mitochondrial genomes.

The following files are in the `reference_db` directory of your repo:

| File | Description |
| --- | --- |
| `accessions.txt` | The 2,041 unique accessions from the original BLAST results. |
| `accessions_filtered.txt` | The 2,039 accessions retained for the local reference database. |
| `bioblitz_reference.fasta` | The downloaded nucleotide sequences in FASTA format (approximately 3.2 MiB). |

The reference database contains 3,051,975 nucleotides in total. This database is a relatively small subset of GenBank, enriched for sequences that matched the BioBlitz samples. It is not a comprehensive or independently sampled reference database of fish barcodes.

From the root of your repo, confirm that the reference FASTA file is present and count the number of sequences it contains:

```bash
pwd
ls reference_db
grep -c '^>' reference_db/bioblitz_reference.fasta
```

You should obtain a count of 2039.

BLAST uses indexed databases rather than searching a FASTA file directly when we use the `-db` option. The `makeblastdb` command is included in BLAST+ and creates the files that make up a BLAST database.

Construct the nucleotide database using the reference FASTA file:

```bash
makeblastdb \
    -in reference_db/bioblitz_reference.fasta \
    -dbtype nucl \
    -parse_seqids \
    -title "Texas Bioblitz Reference Database" \
    -out reference_db/bioblitz
```

* `-in` specifies the input FASTA file containing the reference sequences.
* `-dbtype nucl` indicates that we are creating a nucleotide database rather than a protein database.
* `-parse_seqids` parses and indexes the sequence identifiers, enabling retrieval of individual records by accession and retaining the reference identifiers for our searches.
* `-title` gives the database a descriptive name.
* `-out` specifies the prefix of the files that will make up the database, not the name of a single file.

Use `ls` to see the new database files and `blastdbcmd` to view information about the database:

```bash
ls reference_db/bioblitz.*
blastdbcmd -db reference_db/bioblitz -info
```

Your database should contain 2,039 sequences and 3,051,975 total bases. The longest sequence is 17,974 bases. The indexed database is approximately 1.3 MiB. Constructing it should be very fast; on my computer it took less than one second.

> [!IMPORTANT]
> If BLAST reports that it cannot find the database and the error includes only part of your directory path, check whether you cloned the repo into a directory whose path contains spaces. Move or clone the repo into a location with no spaces in its path (e.g., your Linux home directory), then rebuild the database there. Use the relative database prefix `reference_db/bioblitz` for all the searches below. Do not include one of the database file extensions (such as `.nin` or `.nsq`) in the `-db` argument.

The generated database files are excluded from version control by the `.gitignore` file already in your repo. You do not need to commit the indexed files; anyone with BLAST installed can recreate them from the supplied FASTA file.

---

### Running a BLAST Search from Command Line

Let us run a couple of BLAST searches. We will use the nucleotide sequence search tool called `blastn`.

The following sequence was collected from a fish during the [2019 Texas BioBlitz](https://naturalhistory.si.edu/research/invertebrate-zoology/news-and-highlights/marinegeo-bioblitz-2019). The goal of this effort was to document the diversity of marine life in the Coastal Bend of Texas and create taxonomic-expert-verified DNA barcodes to improve public databases.

With your `final_exam` Conda environment active and your terminal in the root of the repo, run:

```bash
blastn \
    -db reference_db/bioblitz \
    -query 2019-USATXS-0202_Chasmoides-logimaxilla_Fish_F1_2019-11-19_C02.1.fasta \
    -out results_pairwise.out
```

* `-db` specifies the prefix of the local reference database to search.
* `-query` specifies the FASTA file containing the query sequence.
* `-out` specifies the file to which the results will be written.

Notice that we are **not** using `-remote`. All of the sequence comparisons are being performed on your computer. Because the reference database is relatively small, the search should normally finish in seconds.

You can add `time` before `blastn` if you want to find out how long a search takes on your computer.

---

One benefit of running BLAST locally is that you no longer have to wait for a search to move through the queue at NCBI. That should help with [finals stress](https://www.reddit.com/r/college/comments/gcru75/finals_stress/?rdt=54841).

![](https://www.crisistextline.org/wp-content/uploads/2019/04/Finals-Baby-MEME.png)

---

Once the command has completed, use `less -S` to view the results:

```bash
less -S results_pairwise.out
```

Press `q` to exit `less`. The default output is a human-readable pairwise alignment report that includes the BLAST version, database name, query identifier and sequence length, a summary of the matching reference sequences with their scores and E-values, and individual sequence alignments.

The historical BLAST results were generated against a much larger database at NCBI. Your local results may differ in the order and identity of the hits, and E-values may be smaller because the database is smaller. Use the results from your own local searches when answering the questions.

The summary of matches in the default BLAST report does not contain all of the information that we want in a format that is easy to manipulate with `bash` or read into `R`. The full pairwise report contains additional alignment information, but it would take considerably more work to extract that information into a tidy data structure. So we need to update the settings used in the BLAST search.

I looked at the manual for BLAST (`blastn -help`), the results from the [NCBI BLAST website](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PROGRAM=blastn&PAGE_TYPE=BlastSearch&LINK_LOC=blasthome), and the [BLAST command line options](https://www.ncbi.nlm.nih.gov/books/NBK279684/) to determine which settings I wanted to use to create a tab-delimited file containing the information of interest.

```bash
blastn \
    -db reference_db/bioblitz \
    -query 2019-USATXS-0202_Chasmoides-logimaxilla_Fish_F1_2019-11-19_C02.1.fasta \
    -outfmt "7 qseqid stitle saccver qcovs pident evalue qseq" \
    -max_target_seqs 50 \
    -out results.out
```

Use `less -S results.out` to examine the results. Unlike the pairwise report, the tab-delimited output is well suited to manipulation using the `bash` commands we learned earlier in the course.

The `-outfmt` option specifies the format of the output. Format 7 is a tab-delimited format with comment lines beginning with `#`. The comment line labeled `Fields` contains the names of the columns in the output:

| Column | BLAST option | Description |
| --- | --- | --- |
| query id | `qseqid` | Identifier of the query sequence in the FASTA file. |
| subject title | `stitle` | Title of the database record matching the query sequence. |
| subject acc.ver | `saccver` | Accession number and version of the matching database record. |
| % query coverage per subject | `qcovs` | Percentage of the query sequence covered by its alignments to the subject sequence. |
| % identity | `pident` | Percentage of alignment positions that are identical between the query and subject. |
| evalue | `evalue` | Expected number of chance matches with an alignment score at least as good as the observed score, given the size of the search space. Smaller values indicate stronger statistical evidence for sequence similarity. |
| query seq | `qseq` | Aligned portion of the query sequence (including gaps, where applicable), not the subject sequence from the database. |

The `-max_target_seqs` option limits the number of subject sequences retained for each query. It does not necessarily limit the number of rows in the output because a query can have multiple alignments to a subject sequence.

For the purposes of this exercise, we will use 97% sequence identity as a heuristic threshold for identifying potential species-level matches. This is not a universal threshold for species identification. Query coverage, alignment length, taxonomic resolution, variation within and among species, and the quality of the reference database are also important. A high percentage identity alone does not establish the identity of a species.

---

#### _Q1-4 in Microsoft Form which can be found [here](https://forms.office.com/Pages/ResponsePage.aspx?id=8frLNKZngUepylFOslULZlFZdbyVx8RLiPt1GobhHnlUMzRBMFEzUFdLSkQwQTZWRlFNVUFUS09RTS4u)_

---

Now let us search on multiple sequences.

If you have not done so already (Q4), concatenate the two FASTA files below into a new file called `two_seqs.fasta` using `bash` commands. Save the commands you use to generate this file in a bash script named 'blast_twoseqs.bash` so that the entire two-sequence analysis can be reproduced.

* `2019-USATXS-0703_Gobiidae-sp_Fish_R1_2019-11-12_H06.1.fasta`
* `2019-USATXS-0202_Chasmoides-logimaxilla_Fish_F1_2019-11-19_C02.1.fasta`

Then revise the previous `blastn` command to query `two_seqs.fasta`, change the maximum number of target sequences returned per query to 20, and save the BLAST results into a file called `results_twoseqs.out`. Keep the same local database and tab-delimited output format used to create `results.out`.

Save your commands to construct the local database, concatenate the FASTA files, and query `two_seqs.fasta` into a bash script named `blast_twoseqs.bash` in your repo. Include a shebang and comments describing what the script does. Because the database is generated locally and is not tracked by Git, including the `makeblastdb` command in your script makes the analysis reproducible from a fresh clone of the repo. Your script should run from the root of the repo while the `final_exam` Conda environment is active, without modifying the original FASTA files. Ensure that a failure to construct the database or generate the combined FASTA does not silently lead to a search using stale files.

Run your script and inspect the output:

```bash
bash blast_twoseqs.bash
less -S results_twoseqs.out
```


---

#### _Q5-6 in Microsoft Form_

> [!NOTE]
> Complete Q6 after you have run the two-sequence search and inspected `results_twoseqs.out`. Check that both queries are represented in the output.

You can check whether the jobs you sent to the background are running with the `jobs` command.

```bash
jobs
```

Example output:

```text
[1]+  Running                 bash blast_twoseqs.bash ...
```

In this example, the script is still running. You can use `fg` to return a running background job to the foreground. For our small database, the job will probably already have finished, in which case `jobs` may return no output. Always check the output files to confirm that the analysis completed as intended.

---

If you need a break from the exam, you can take a minute to employ some [Mindfulness and breathing techniques for exam stress](https://www.bcu.ac.uk/exams-and-revision/wellbeing/mindfulness-and-breathing-techniques).

![](https://cphfcrflaa.cloudimg.io/_bcuimages/mindfulness-and-breathing-techniques-for-exam-revision.jpg)

---

<details><summary>Optional: Searching the online nucleotide database at NCBI</summary>

The local database is sufficient for the entire exam. If you are interested in searching the much larger nucleotide database at NCBI, BLAST+ can also submit a search remotely by specifying an NCBI database name and using the `-remote` option. For example:

```bash
blastn \
    -db core_nt \
    -query 2019-USATXS-0202_Chasmoides-logimaxilla_Fish_F1_2019-11-19_C02.1.fasta \
    -outfmt "7 qseqid stitle saccver qcovs pident evalue qseq" \
    -max_target_seqs 50 \
    -out results_remote.out \
    -remote
```

The `core_nt` database is a much larger collection of nucleotide sequences than our local reference database. The results may include sequences not present in our local database. Remote searches can take considerably longer because they use shared computing resources at NCBI. Do not repeatedly submit a slow search. You can cancel a foreground search by typing `Ctrl-C` and continue with your local analysis.

This remote search is optional, is not required to answer any of the questions, and should not replace your local search results.

</details>

---

### Using R to Visualize Output from BLAST

When we originally analyzed the BioBlitz sequences, I concatenated many of the sequences into a single FASTA file and ran BLAST against the nucleotide database (`nt`) at NCBI. The archived results of that remote search can be found in `results_blast.out`. These historical results are also the source of the reference accession numbers we used to construct our local database.

For the R portion of the exam, you will analyze the historical results provided in this repo, rather than regenerate them from your two local searches.

I used `bash` tools such as `grep`, `cut`, and `paste` to process the BLAST output into a table called `tophit.tsv`. I further manipulated `tophit.tsv` to add columns, which resulted in the final file `tophit4.tsv`, which can be read into R.

These are real biological data, and they are not perfect. Some sample identifiers occur more than once, and some taxonomic names are misspelled or are only identified to the genus level. A row in the table represents a retained BLAST result, not necessarily a unique biological specimen. Keep the original data unchanged and perform any additional data wrangling in your code.

The columns in `tophit4.tsv` are:

| Column | Description |
| --- | --- |
| `Sample` | BioBlitz sample identifier associated with the query sequence. |
| `TaxExpSpId` | Taxonomic identification recorded for the sample based on the expert's identification. The recorded name may contain spelling errors or incomplete identifications. |
| `GenBankSpId` | Taxonomic name derived from the selected BLAST hit in GenBank. |
| `GenBankDescription` | Description of the matching database record. |
| `TaxId` | NCBI taxonomy identifier associated with the matching database record. It is not necessarily a species-level identifier. |
| `Accession` | Accession number and version of the matching database record. |
| `PctQueryCoverage` | Percentage of the query sequence covered by alignments to the subject sequence. |
| `PctIdentity` | Percentage of identical positions in the reported alignment. |
| `Escore` | BLAST expectation value (E-value). Very small values may be reported as zero. |
| `QuerySeq` | Aligned portion of the query sequence. |
| `SpIdMatch` | Indicates whether `TaxExpSpId` and `GenBankSpId` match exactly as recorded. An exact string comparison does not account for misspellings or taxonomic synonyms. |
| `MatchQuality` | Categorical assessment of `PctIdentity`. For this exercise, values greater than or equal to 97% are classified as `SpeciesHit`. Other categories indicate progressively lower levels of sequence identity. |
| `CoverageQuality` | Categorical assessment of `PctQueryCoverage`. Low coverage can indicate a short alignment, low-quality sequence data, or a problem with the strategy used to select the top hit. |
| `Err_MatchQual` | Combined assessment of the match and coverage categories, with additional categories flagging possible discrepancies in taxonomic identification or labeling and hits identified only as `sp.`. These are preliminary classifications for investigation, not definitive diagnoses of errors. |

> [!IMPORTANT]
> The historical categories in the table are useful for exploring the data but should not be interpreted as definitive biological conclusions. A `SpeciesHit` is not proof of species identity, `NotInGenBank` is not proof that a species is absent from GenBank, and `Mislabeled` is not proof that a sample was mislabeled. Retain these original categories for recreating the figures below.

Your task is to make an R script called `tophit4.R` to visualize the data in `tophit4.tsv`.

You will need to:

* (Ubuntu on Windows only) If you are having trouble locating your repo with Windows RStudio, open [Windows File Explorer](https://www.microsoft.com/en-us/windows/tips/file-explorer) and type `\\wsl$\` into the address bar at the top. Select your Ubuntu distribution and navigate to your repo. For example, if you cloned it into your Linux home directory, the path might look like `\\wsl$\Ubuntu-24.04\home\YourUserName\final_exam`.
* Create `tophit4.R` in the root of your repo. Use the course's R script formatting conventions, including a shebang, descriptive sections, and a section at the beginning of the script to load packages.
* Set the working directory to the location of `tophit4.tsv`. If you are using RStudio, you may use `setwd(dirname(rstudioapi::getActiveDocumentContext()$path))` after saving and opening your script in RStudio. If you are running your script from the command line, navigate to the root of the repo first and use relative file paths. Do not include an absolute path specific to your computer. If you use the `rstudioapi` approach, guard it so it does not run outside RStudio (for example, use `if (interactive() && rstudioapi::isAvailable())`).
* Use the `tidyverse` function `read_tsv()` to read in `tophit4.tsv`.
* Use `ggplot()` to recreate the following figures in the files `Rplot.png`, `Rplot2.png`, and `Rplot3.png`. Use the data in `tophit4.tsv`, not the images themselves, to generate the figures. Match the plotted variables, categories, and overall presentation of each figure as closely as possible.
* Save each of your three figures to a separate PNG file from your R script (e.g., using `ggsave()`). Use descriptive filenames that do not overwrite the three supplied reference images.

![](Rplot.png)

![](Rplot2.png)

![](Rplot3.png)

---

#### _Q7-10 in Microsoft Form_

---

### Data Validation and Interpretation

In addition to completing the Microsoft Form, create a short file called `exam_notes.md` in your repo. Use computer commands, rather than manually counting records or editing the data in a spreadsheet, to investigate the following questions. Include the commands you used and the relevant output where applicable, along with a concise explanation in your own words.

1. **Data validation:** How many rows and unique sample identifiers are in `tophit4.tsv` (excluding the header)? Are there repeated sample identifiers? What are the implications of repeated identifiers when interpreting the figures as counts of biological specimens?
2. **Taxonomic identification:** Find an example of a discrepancy between the expert identification and the GenBank identification in `tophit4.tsv`. Does the discrepancy necessarily indicate that the expert made a mistake? Consider the spelling and taxonomic resolution of the names, as well as the strength of the BLAST match.
3. **Interpretation of BLAST results:** Why might a BLAST hit with 100% identity be a poor basis for species identification? Why might your local BLAST results differ from the archived results generated using the nucleotide database at NCBI? Consider the composition and size of the two databases.
4. **Verification of code:** How did you verify that your bash script and your R script function as intended? Describe at least one check for each script and report what you found. If you used AI to generate or modify your code, explain how you evaluated its suggestions.

In `exam_notes.md`, also record your BLAST version, the name, number of sequences, and total bases of your local database as reported by `blastdbcmd -info`, and any technical problems you encountered. Briefly explain why searching this local database improves reproducibility but does not establish that the best match in this database is the best possible match in GenBank.

---

## Submission

Complete the [Microsoft Form](https://forms.office.com/Pages/ResponsePage.aspx?id=8frLNKZngUepylFOslULZlFZdbyVx8RLiPt1GobhHnlUMzRBMFEzUFdLSkQwQTZWRlFNVUFUS09RTS4u) and submit your computational work by committing and pushing your changes to your GitHub repo.

Before you submit, use this checklist:

- [ ] Complete all Microsoft Forms questions.
- [ ] Save `two_seqs.fasta`.
- [ ] Save `blast_twoseqs.bash`, including the commands to construct the local database, generate `two_seqs.fasta`, and perform the local BLAST search.
- [ ] Save the results of all three local BLAST searches (`results_pairwise.out`, `results.out`, and `results_twoseqs.out`).
- [ ] Save `tophit4.R` and the three figures it generates, without overwriting the supplied reference images.
- [ ] Save `exam_notes.md` with your responses to the data validation and interpretation questions, software/database information, and any technical issues.
- [ ] Confirm that your code can run without modification from the root of the repo. With the appropriate Conda environment active, the bash script should run using `bash blast_twoseqs.bash`. The R script should run with the required R packages installed, either from RStudio or using `Rscript tophit4.R` from the repo root.
- [ ] Commit and push your completed work to GitHub. Confirm on the GitHub website that all required files have been uploaded.

Do not overwrite any of the original data files or reference figures. Do not commit the Conda environment itself, the generated BLAST database index files, or unrelated files. The reference FASTA and accession lists are already tracked in your repo. A remote BLAST search is not a submission requirement.
