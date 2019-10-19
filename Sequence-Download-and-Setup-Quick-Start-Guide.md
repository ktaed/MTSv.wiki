# Activate the environment that was setup in [Installation](https://github.com/FofanovLab/MTSv/wiki/Installation)
```
conda activate [ENV_NAME]
```
or
```
source activate [ENV_NAME]
```

# Quick Start
The oneclick option will run the download, sequence decompression/parsing, sequence partitioning, and fm-index building using default options. If the '--path' is not specified a folder with current date will be created in the working directory. The '--thread' option can be used to specify the total number of cores available for use by MTSv. 
```
mtsv_setup oneclick
```

# Processing Steps
MTSv makes use of NCBI GenBank and RefSeQ FASTA format sequences for it's alignment-based classification algorithm. 
This portion of the pipeline is split into two modules database and custom_db .The first module, database, automates the 
download, decompression and parsing of GenBank flat files from NCBIs FTP website. The second module, custom_db, 
partitions sequence data based on the NCBI Taxonomy and split into a set of files that an FM-index can be built from.
 
The downloading step of the process can be circumvented if the user wants to create a database of self downloaded 
flat files, this requires the user to create a file list of GenBank flat files (can be unzipped) and acquire a mirror of the NCBI Taxonomy
from the FTP site.

1. database 
   * download NCBI GenBank FlatFiles (GenBank, RefSeq)
   * FASTA datastore creation
2. custom_db
   * Partition FASTA by TaxID
   * Chunk FASTA into 2GB (default) files
   * Build FM-Indices
* Oneclick performs the above steps with default settings. User definable options explained below.

The default files downloaded are the latest [GenBank Release](https://www.ncbi.nlm.nih.gov/genbank/release/) and genome 
assemblies from GenBank/RefSeq given the assembly_level of Complete Genome, Chromosome and Scaffold. Future development 
will allow for selective download of these databases. The files needed to build the NCBI Taxonomy are also downloaded.
# Commands
## database 
The database command performs the download and building of a FASTA datastore. The available optional commands are:
   * --path &nbsp;&nbsp;&nbsp;&nbsp; specify the location of directory to be built [default: Creates a folder of current date in working directory]
   * --includedb &nbsp;&nbsp;&nbsp;&nbsp; list of sequence sources to download [default contains "genbank", "Complete Genome", "Chromosome", "Scaffold"]
       - The respective FASTA datastores will be roughly 250GB, 90GB, 500GB, 2TB
   * --download_only &nbsp;&nbsp;&nbsp;&nbsp; Only performs the downloading on required files
   * --build_only &nbsp;&nbsp;&nbsp;&nbsp; Requires a path created using download_only. Build FASTA datastores
   * --thread &nbsp;&nbsp;&nbsp;&nbsp; Specify available cores
   * --ff_list &nbsp;&nbsp;&nbsp;&nbsp; Used with build_only to create a local database from a filelist of GenBank Flat files
   * --taxonomy_path &nbsp;&nbsp;&nbsp;&nbsp; Used with build_only and should be a local mirror of ftp://ftp.ncbi.nih.gov/pub/taxonomy/ directory

#### Examples
The following command would download the flat files from genbank and Chromosome into a directory in the working directory called today using 8 connections
```
mtsv_setup database --path today --thread 8 --download_only --includedb "Complete Genome" genbank
```
The following command will build a FASTA datastore from a file list of GenBank flat files. The filename of the ff_list will be used to identify the datastore and can used with customdb argument in custom_db. The arguments build_only,path, taxonomy_path and ff_list are required to create the database fom a file list.
```
mtsv_setup database --path today --thread 4 --build_only --taxonomy_path pub/taxonomy/ --ff_list files.txt
```
The following command would build a FASTA datastore using the Complete Genome download in the previous command using 4 cores. 
```
mtsv_setup database --path today --thread 4 --build_only --includedb "Complete Genome"
```
The following command would build a FASTA datastore using the database built for the files.txt in the previous command using 4 cores. 
```
mtsv_setup database --path today --thread 4 --build_only --includedb files
```

## custom_db 
The custom_db command partitions sequence . The available optional commands are:
   * --path &nbsp;&nbsp;&nbsp;&nbsp; specify the location of directory to be built by database command
   * --customdb &nbsp;&nbsp;&nbsp;&nbsp; list of sources to create fm-indices [default "genbank"]
   * --rollup_rank &nbsp;&nbsp;&nbsp;&nbsp; Taxonomic rank to associate a sequences to. Options are "species", "genus", and "family". [default "species"]
   * --chunk_size &nbsp;&nbsp;&nbsp;&nbsp; Specify the GB size of FASTA files fm-indices are built from the indices will be 15 to 20 times this size. [default 2]
   * --overwrite &nbsp;&nbsp;&nbsp;&nbsp; Force rebuild of partitions
   * --thread &nbsp;&nbsp;&nbsp;&nbsp; Specify available cores
   * --partitions &nbsp;&nbsp;&nbsp;&nbsp; list if TaxIDs to include minus TaxIDs to exclude in a desired fm-index see below for formatting and default explanation

### Partitions
By default this module will split genbank sequence data into 12 TaxID partitions.
   * "2,2157" &nbsp;&nbsp;&nbsp;&nbsp; All Bacteria (Bacteria and Archaea)
   * "10239,12884" &nbsp;&nbsp;&nbsp;&nbsp;  All Viruses (Viruses and Viroids)
   * "28384" &nbsp;&nbsp;&nbsp;&nbsp; Other Sequences (Other and synthetic sequences)
   * "2759-33090,4751,7742" &nbsp;&nbsp;&nbsp;&nbsp; Eukaryotes minus plants, fungi, vertebrates
   * "33090" &nbsp;&nbsp;&nbsp;&nbsp; Plants
   * "4751" &nbsp;&nbsp;&nbsp;&nbsp; Fungi
   * "7742-9443,9397,9913,9615" &nbsp;&nbsp;&nbsp;&nbsp; Vertebrates minus primates, Chiroptera, Bos taurus, Canis lupus  
   * "9443-9606" &nbsp;&nbsp;&nbsp;&nbsp; Primates minus Homo sapiens 
   * "9397" &nbsp;&nbsp;&nbsp;&nbsp; Chiroptera (Bats)
   * "9913" &nbsp;&nbsp;&nbsp;&nbsp; Bos taurus (Cow)
   * "9615" &nbsp;&nbsp;&nbsp;&nbsp; Canis lupus familiaris (Dog) 
   * "9606" &nbsp;&nbsp;&nbsp;&nbsp; Homo sapiens 

The formatting convention used can be thought of as a list of set operations between comma separated TaxIDs to include and exclude. For example, a Partition of Bacilli(91061) without B. anthracis(1392) or B. cereus(1396) could be specified with the string "91061-1396,1392". The "-" denotes the difference set operation and can be left out if no exclusion is desired.

#### Examples
The following command would build 3 fm-indices using B. cereus, B. anthracis and a combination of them. Using the complete genome assemblies with 2 cores 
```
mtsv_setup custom_db --path today --thread 2 --partition 1396 1392 1396,1392 --customdb "Complete Genome"
```
The following command would build 1 fm-indices using B. cereus and B. anthracis with a custom database built from a file list of flat files.
```
mtsv_setup custom_db --path today --thread 2 --partition 1396,1392 --customdb files
```
