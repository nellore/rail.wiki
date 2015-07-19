Hyperlink contents

For v0.1.8c and up.

## How to use this document effectively

If you're just getting started with Rail-RNA, review the Tutorial section below.

The Output section describes the various outputs of Rail-RNA, as well as how to suppress some of them; the Reference section describes command line parameters across all of Rail's modes and job flows.

[Find](https://www.ipfw.edu/offices/celt/celt-library/using-your-browsers-find-feature.html) is your friend. In most web browsers, this feature is accessible with `Command+F` on your Mac and `CTRL+F` on your Linux box. Search for a keyword or a command-line parameter, and you'll be guided to matches sooner than your eyes could find them.

## What is Rail-RNA?

Rail-RNA is a spliced alignment program: it performs intron-aware alignment of RNA sequencing (RNA-seq) data to a genome assembly. You may have heard it's designed to run in the cloud with [Amazon Web Services]'(http://aws.amazon.com/) [Elastic MapReduce](http://aws.amazon.com/elasticmapreduce/), and you may wonder why it exists since there are already many other spliced alignment programs, so we start with an

## Advertisement

* Rail-RNA doesn't just work in the cloud; it also works on computer clusters using batch schedulers like PBS or SGE via [IPython Parallel](http://ipython.org/ipython-doc/dev/parallel/) and on single computers. If ever you see Rail described as cloud-based software, don't think, "Then it's not for me because I'm never going to use a cloud computing service":

  1. Rail-RNA is for almost everyone working with RNA-seq data. We observe great performance on Illumina HiSeq/MiSeq data, aligning <= 300-bp reads to human-size genomes. Our case is laid out in [this paper](http://biorxiv.org/content/early/2015/05/07/019067).

  2. Never say never. We've tried to make deploying Rail on Amazon Web Services easy enough to convince you to give the cloud a chance for analyzing a large RNA-seq dataset, and we're actively working on improving user experience. Think [freedom through the cloud](http://cloudman.irb.hr/) rather than [freedom from the cloud](https://liorpachter.wordpress.com/2015/05/10/near-optimal-rna-seq-quantification-with-kallisto/): while the latter attitude has its merits, with the former, you won't need to compete for compute with other users of your institutional cluster, and the extent of your analyses won't be constrained by hard upper bounds on disk space and number of processing cores.

  3. Do you use [a streaming music service](https://en.wikipedia.org/wiki/Beats_Music), [Netflix](http://www.amazon.com/Prime-Instant-Video/b?node=2676882011), [webmail](https://en.wikipedia.org/wiki/Webmail#Early_implementations), or [Dropbox](https://dl.dropboxusercontent.com/u/27532820/app.html)? Then you can thank cloud computing for reducing processing and storage burden on your local devices. Why wouldn't you try it out for your bioinformatics too? You already use the [UCSC Genome Browser](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2834533/).

* Rail-RNA isn't just another aligner. While many spliced alignment programs output only SAM or BAM and perhaps a couple more text files summarizing intronic content for a single sample, Rail-RNA has several more outputs:

  1. [bigWig](http://genome.ucsc.edu/goldenpath/help/bigWig.html) files encoding coverage of the genome by reads in `coverage_bigwigs/`. For each sample analyzed, there's one bigWig storing genome coverage by primary alignments and another storing genome coverage by uniquely aligning reads. There are also bigWigs with mean and median genome coverages across samples. To normalize each sample's contribution to these measures of center, the number of reads covering a given base of the genome is multiplied by some library size parameter (by default 40 million) and divided by the number of mapped reads in the sample. A bigWig file is an order of magnitude smaller than a BAM file---about 100 MB for 50 million reads. It can be used as input to several downstream analysis packages, including [`derfinder`](http://bioconductor.org/packages/release/bioc/html/derfinder.html), [`edgeR-robust`](http://bioconductor.org/packages/release/bioc/html/edgeR.html), and [`DESeq2`](http://bioconductor.org/packages/release/bioc/html/DESeq.html). (See Leo Collado-Torres's explanation of how [here](http://lcolladotor.github.io/protocols/bigwig_DEanalysis/).) In fact, Rail's bigWig output is designed to work especially well with `derfinder`, which identifies differentially expressed regions of the genome among groups of samples. The Rail+derfinder pipeline is fully agnostic to gene annotation. Studying expression this way increases potential for discovery: in [our Rail+`derfinder` reanalysis](http://biorxiv.org/content/early/2015/05/07/019067) of the [GEUVADIS dataset](http://www.geuvadis.org) comprised of 667 paired-end lymphoblastoid cell line samples, 7.3% of expressed regions we uncovered occurred outside annotated genes.

  2. feature matrices stored as gzipped TSV files (`cross_sample_outputs/introns.tsv.gz`, `cross_sample_outputs/insertions.tsv.gz`, and `cross_sample_outputs/deletions.tsv.gz`. The `(i, j)`th element of a given matrix is the number of reads in sample `j` in which evidence of feature `i` was found, where a feature is an intron, insertion, or deletion. A given feature matrix is straightforward to load in `R` with [`read.table`](https://stat.ethz.ch/R-manual/R-devel/library/utils/html/read.table.html).

  3. a read count matrix `cross_sample_outputs/read_counts.tsv`. The `(i, j)`th element of this matrix contains the number of primary alignments of reads in sample `i` to chromosome `j` and the number of those alignments that are unique separated by a comma. Here, "unique" means that only one alignment of a given read was found to have the highest alignment score. The read count matrix is useful for normalization and required by `derfinder`. A supplementary normalization matrix `cross_sample_outputs/normalization.tsv` also provides [upper-quartile normalization](http://www.biomedcentral.com/1471-2105/11/94) factors for the bigWig coverage vectors by sample.

  4) A [BED](http://genome.ucsc.edu/FAQ/FAQformat.html#format1) file per sample per feature (introns, insertions, and deletions). These mirror [TopHat 2](https://ccb.jhu.edu/software/tophat/index.shtml)'s output in case you're used to them. Quotes below are from the [TopHat 2 manual](https://ccb.jhu.edu/software/tophat/manual.shtml): 

    * `introns_and_indels/junctions.<sample name>.bed`: "Each junction consists of two connected BED blocks, where each block is as long as the maximal overhang of any read spanning the junction. The score is the number of alignments spanning the junction."

    * `introns_and_indels/deletions.<sample name>.bed`: "chromLeft refers to the first genomic base of the deletion."

    * `introns_and_indels/insertions.<sample name>.bed`: "chromLeft refers to the last genomic base before the insertion."

  You can suppress any output type depending on your analysis goals, substantially reducing output size across many samples as well as the time Rail-RNA takes to run from end to end; see `--deliverables` under Reference below. Indeed, since many RNA-seq analysis goals (e.g., differential expression) are achievable with just coverage information, it may not be necessary for you to write and release a set of unwieldy BAM files.

* Rail-RNA is designed to scale well with respect to computer cluster size and input data volume. It uses the [MapReduce](http://static.googleusercontent.com/media/research.google.com/en//archive/mapreduce-osdi04.pdf) programming model to achieve this: it divides the alignment problem up into a sequence of alternating parallelizable aggregation and computation steps, where each is performed by a different Python script operating on a different input stream. (We use [PyPy](http://pypy.org/) to improve performance.) For a single sample on single machine, it's about as fast as TopHat 2 on 8 processing cores, but it's about twice as fast as TopHat 2 on 32 cores. Rail-RNA also

  1. eliminates redundant alignment work giving its throughput (measured in, for example, number of samples analyzed per hour) better-than-linear scaling with respect to the number of samples analyzed; and

  2. borrows strength across samples in the following ways.

    * Rail-RNA filters out out likely false positive introns that appear in only a few samples and are covered by few reads across samples. (By default, introns that appear in <= 5% of samples and are covered by fewer than 5 reads in any one sample are filtered out.)

    * Reads in all samples are automatically realigned to transcript fragments ("isofrags") that overlap exon-exon junctions initially found in a subset of samples. This means it's likelier that exon-exon junctions covered by a small number of reads in any given sample will be discovered.
If you want fast and furious with few processing cores, try [HISAT](https://ccb.jhu.edu/software/hisat/index.shtml), [STAR](https://github.com/alexdobin/STAR), or [Subjunc](http://subread.sourceforge.net/). If you want to perform an integrative analysis on over 20 similar RNA-seq samples---say, from the same tissue type---give Rail a shot. We're here to help if you have questions:

## Getting help

* [Read the manual](https://en.wikipedia.org/wiki/RTFM), but you're doing that right now.

* There's a [Gitter chat room](https://gitter.im/nellore/rail) where we offer live support nontrivially often. You'll need an account with GitHub to get in. Don't be scared to talk! You're encouraged to use this resource.

* You can always email [Abhi Nellore](mailto:anellore@gmail.com) with support questions. Put `[Rail-RNA support]` somewhere in the subject line, and include the version of Rail-RNA you used in your support request. To find this, enter `rail-rna --version`.

* Use the logs and error messages to figure out what went wrong yourself. Rail's source has verbose variable names, and it should be documented well enough. Since it's just some Python, you don't have to worry about compilation, either. Add try-except blocks and rerun part of your pipeline to find lines of input a script may be stumbling on. We may ask you to do things like this in the Gitter to troubleshoot, if you're willing.

## Installation

Make sure you have a recent (>= 2009) Mac OS or Linux box with at least 8 GB of RAM, and download the latest version of Rail-RNA [here](https://github.com/nellore/rail/raw/master/releases/install_rail-rna-0.1.8b). If for some reason you need an older version V, you can visit https://github.com/nellore/rail/tree/master/releases, click on the file `install-rail-rna-V`, and click the `Raw` button to download it.

The file you download will be in the format `install-rail-rna-V`, where V is the version you downloaded. In a Unix shell (which you open by running the `Terminal` app), navigate to the directory in which you downloaded the installer. This typically means entering `cd ~/Downloads`. Now enter `chmod +x install-rail-rna-V` to make the installer executable. Installation options may now be viewed by entering `./install-rail-rna-V`. They include

* `-i/--install-dir <dir>`: This is the directory in which Rail-RNA should be installed. The default is "/usr/local/raildotbio" if you install for all users, and "~/raildotbio" if you install for just the current user.

* `-n/--no-dependencies`: This installs Rail-RNA without any of its dependencies. Rail-RNA wraps [Bowtie 1](http://bowtie-bio.sourceforge.net/), [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2/), [SAMTools](https://samtools.github.io/), [bedGraphToBigWig](http://hgdownload.cse.ucsc.edu/admin/exe/), the [AWS CLI](http://aws.amazon.com/cli/) (in `elastic` mode, to use Rail-RNA on Amazon Elastic MapReduce), and [IPython Parallel](http://ipython.org/ipython-doc/dev/parallel/) (in `parallel` mode, for using Rail-RNA on more than one machine in various distributed computing environments). You can avoid installing them, and Rail-RNA will then look for the appropriate dependencies, but this is not recommended.

* `-p/--prep-dependencies`: This installs Rail-RNA with only dependencies required for its preprocess job flow. The option isn't that useful: Rail-RNA invokes it in a bootstrap script in `elastic` mode for job flows that preprocess input data. This avoids its having to install unnecessary dependencies on cloud computing clusters. The option is overrided by `--no-dependencies`.

* `-y/--yes`: Ordinarily, the user is asked several questions during installation. Invoking this option answers "yes" to all such questions, which means Rail-RNA is installed for all users, the default installation directory `/usr/local/raildotbio` is overwritten if it already exists, which means you upgrade, and the AWS CLI and IPython Parallel are installed if you don't have them already.

* `-s/--symlink-dependencies` You may have already installed versions of Rail's dependencies besides the AWS CLI and IPython Parallel, like SAMTools. By default, Rail-RNA does not change your system's default executables for these dependencies, and you can go on using this software the way you always did. However, if you are installing on a new system for all users and would like to expose Rail-RNA's dependencies, invoke this option to place symlinks to dependencies in /usr/local/bin.

* `--curl <exe>`: The installer downloads with [cURL](http://curl.haxx.se/docs/manpage.html), which tends to come with Linux distributions and Mac OS. It's rarely necessary to specify the path to cURL directly, but that's what this option is for.

You can install Rail-RNA for all users or just for the current user. If you have root access and would like to install for all users, enter
```
sudo ./install-rail-rna-V
```
, enter your password, and proceed. To install for just you, enter
```
./install-rail-rna-V
```
Follow the prompts. Rail-RNA has several dependencies: [Bowtie 1](http://bowtie-bio.sourceforge.net/), [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2/), [SAMTools](https://samtools.github.io/), and [bedGraphToBigWig](http://hgdownload.cse.ucsc.edu/admin/exe/) are the critical ones, and they are installed especially for Rail in `~/raildotbio` (single-user install) or `/usr/local/raildotbio` (all-user install) by default. (`-d` may be used to specify a different destination directory, as described above). You may have some of the critical dependencies already, but the installer will copy specific versions to the destination directory anyway to ensure reproducibility of results across installations of a given version of Rail-RNA. Don't worry: nothing happens to your original configuration, and the default versions of the dependencies you already have remain default---that is, unless you invoke the `-s` parameter described above. Optional dependencies are the [AWS CLI](http://aws.amazon.com/cli/), which you'll need to Rail-RNA on Amazon Elastic MapReduce, and [IPython Parallel](http://ipython.org/ipython-doc/dev/parallel/), which you'll need to run Rail-RNA over a conventional computer cluster. The installer will check to see if the optional dependencies are already present. If they're not, it will ask you if you want to install them.

The output of a full installation for all users looks like this.
```
dhcp-pool-133:Downloads testuser$ sudo ./install_rail-rna-0.1.8b 
∀ Rail-RNA v0.1.8b Installer
Rail-RNA can be installed for all users or just the current user.
    * Install for all users? [y/n]: y
Installed Rail-RNA.
IPython is not installed but required for Rail-RNA to work in its
"parallel" mode.
    * Install IPython now? [y/n]: y
AWS CLI is not installed but required for Rail-RNA to work in its
"elastic" mode, on Amazon Elastic MapReduce.
    * Install AWS CLI now? [y/n]: y
Installation log may be found at
/usr/local/raildotbio/rail-rna_installer.log. Configure the
AWS CLI by running "aws configure". Afterwards, run
"aws emr create-default-roles" to use default IAM roles on Amazon
Elastic MapReduce. To learn more about IAM roles, visit
http://docs.aws.amazon.com/IAM/latest/UserGuide/roles-toplevel.html .
Start using Rail by entering "rail-rna".
```
If you plan to use Rail-RNA in its `elastic` mode, on Amazon Elastic MapReduce, you must additionally perform the steps in the following section.

### Setting up Rail-RNA for use with Amazon Elastic MapReduce

First off, you need an account with Amazon Web Services (AWS). Sign up [here](http://aws.amazon.com/). If you're new to AWS, we highly recommend following [this](https://github.com/griffithlab/rnaseq_tutorial/wiki/Intro-to-AWS-Cloud-Computing) tutorial by the [Griffith Lab](http://genome.wustl.edu/people/groups/detail/griffith-lab/) at [Wash U](http://wustl.edu/) to get a feel for its use. But if you just want to set up an account, you need only read sections 4-6 contained there.

If you've just installed the AWS CLI along with Rail-RNA, you must configure it. Obtain your AWS Access Key ID and Secret Access key by following the instructions [here](http://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSGettingStartedGuide/AWSCredentials.html). *Don't put them in a place where anyone else can find them, especially online, and doubly especially in a GitHub repo. Hackers will [steal your credentials](http://readwrite.com/2014/04/15/amazon-web-services-hack-bitcoin-miners-github) and mine cryptocurrency on your dollar.* Now enter
```
aws configure
```
at the shell prompt. You will be prompted to enter your Access Key ID, your Secret Access Key, and your default region. `us-east-1` is the standard region for US customers, and it spans data centers on the East and West Coasts. However, if you or your input data live elsewhere, you may want to default to one of the other regions listed [here](http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/using-regions-availability-zones.html). For example, we find that Rail is fastest at downloading and preprocessing data hosted by the [European Nucleotide Archive](http://www.ebi.ac.uk/ena) in the `eu-west-1` region, which is in Ireland.

You must also set up [IAM](http://docs.aws.amazon.com/IAM/latest/UserGuide/roles-toplevel.html) roles for use with Elastic MapReduce. A discussion of IAM roles for Elastic MapReduce is available [here](http://docs.aws.amazon.com/ElasticMapReduce/latest/DeveloperGuide/emr-iam-roles.html). IAM is the way AWS securely gives users and services permission to access resources. The default set of permissions tends to work fine; if they don't for you, then you probably know enough about IAM to set up roles for Elastic MapReduce yourself. The typical way to get setting up roles over with is by entering
```
aws emr create-default-roles
```
, but it's possible you're managing a lab whose members are IAM users attached to your AWS account, and you've already given them permissions. In this case, you will need to make sure your lab members have the `iam:GetInstanceProfile`, `iam:GetRole`, and `iam:PassRole` permissions. We also recommend you give them the `iam:ListRoles` permission; otherwise, they won't be able clone clusters on Elastic MapReduce. This is sometimes useful if their job flows fail because their bid prices on the [spot market](http://aws.amazon.com/ec2/purchasing-options/spot-instances/) were too low, and they want to restart job flows easily. With the appropriate permissions, lab members can install Rail-RNA and configure the AWS CLI as described above. This includes their running `aws emr create-default-roles`, which will retrieve the default roles you created for them. Learn more about working with IAM users [here](http://docs.aws.amazon.com/IAM/latest/UserGuide/Using_WorkingWithGroupsAndUsers.html). This step, and if you find yourself having trouble, ask for help in our [Gitter](https://gitter.im/nellore/rail).

### FYI

The installer is nothing but a ZIP archive. When it is executed by Python while it's still compressed, the installer is run. If you unpack the archive first and then execute the directory containing `__main__.py`, Rail-RNA is run, and it will complain if it can't find dependencies. If you're a Python developer who needs to write a custom installer because your software is difficult to package with something like `pip`, you might want to try this approach. A helpful starting point is [this page](https://blogs.gnome.org/jamesh/2012/05/21/python-zip-files/).

## Tutorial

**All examples in this section were generated by [Flux Simulator](http://sammeth.net/confluence/display/SIM/Home) with [this](https://github.com/nellore/rail/blob/master/ex/generate_examples.sh) script from the Rail repo.**

We made a serious attempt to design Rail-RNA for people who don't read manuals to discourage improper use of the software. In general, you can get started by entering
```
rail-rna
```
in the shell. You'll obtain the following output, perhaps with a different version number.
```
error: too few arguments
usage: rail-rna <job flow> <mode> <[args]>

  <job flow>       {prep, align, go}
                     prep: preprocess reads listed in a required manifest
                       file (specified with --manifest)
                     align: align preprocessed reads (specified with --input)
                     go: perform prep and align in succession
  <mode>           {local, parallel, elastic}
                     local: run Rail-RNA on this computer
                     parallel: run Rail-RNA on all active IPython engines
                     elastic: run Rail-RNA on Amazon Elastic MapReduce.
                       Requires that the user sign up for Amazon Web Services

∀ Rail-RNA v0.1.8b by Abhi Nellore (anellore@jhu.edu; nellore.github.io)

Rail-RNA is a scalable MapReduce pipeline that can analyze many RNA-seq
datasets at once. To view help for a given combination of <job flow> and
<mode>, specify both, then add -h/--help.
```
It's quite possible to figure out how a substantial fraction Rail-RNA works by trial and error. Follow the prompts and fix your errors, which Rail tries to explain in detail when they're encountered. Please let us know in the [Gitter](https://gitter.im/nellore/rail) if you're confused by any errors output. If you prefer to be guided through some examples, read on.

Rail-RNA has three modes---

1. `local`, which runs the software on a single machine on up to as many processing cores as available. By default, Rail-RNA runs on the number of processing cores it detects on a machine less one to avoid monopolizing a single machine's resources. To adjust the number of cores on which Rail is run, use the `-p/--num-processes` command-line parameter described under Reference.

2. `elastic`, which runs the software on an Amazon Elastic MapReduce computer cluster in the cloud. This costs money: you rent computing capacity (on [Elastic Compute Cloud](http://aws.amazon.com/ec2/), or EC2) and storage (on [Simple Storage Service](http://aws.amazon.com/s3/), or S3) from Amazon for the duration of your job flow and for as long as you keep your outputs in the cloud. Price information is [here](http://aws.amazon.com/elasticmapreduce/pricing/). For a medium-size job (up to ~100 RNA-seq samples with ~50 million reads each), we tend to use a cluster of 40 c3.2xlarge machines, which costs $21/hour on demand but perhaps less than half that number on the spot market in the US Standard zone (`us-east-1`). Learn more about the spot market and bidding on compute capacity [here](http://aws.amazon.com/ec2/purchasing-options/spot-instances/).

3. `parallel`, which runs on an IPython Parallel cluster whose profile is specified at the command line. You must set up the IPython Parallel cluster yourself.

---and three job flows---

1. `prep`, which if necessary downloads input FASTQ/FASTA files from a remote server and casts it in a form amenable for further analysis. This job flow must always be run before the `align` job flow.

2. `align`, which aligns preprocessed data and writes outputs described in the Deliverables section below. Use the `--deliverables` option described in the Reference section below to control which of Rail-RNA's terminal outputs should be written.

3. `go`, which runs the `prep` and `align` job flows in succession.

The reason for separating the `prep` and `align` job flows is that you may prefer to run these flows on different numbers of processing cores: if downloads are throttled by the remote server, and only a small number of threads can download input files concurrently, then you can limit the size of the computer cluster in `elastic` mode (with the `-c/--core-instance-count` parameter described in Reference) or the number of concurrently running threads in `local` mode (with the `-p/--num-processes` parameter described in Reference).

Align some RNA-seq samples with us in `local`, `parallel`, and `elastic` modes below. We assume your login name is `testuser`, and your home directory is `/home/testuser`.

### Aligning in `local` and `parallel` modes: Drosophila examples

Rail-RNA wraps both [Bowtie 1](http://bowtie-bio.sourceforge.net/) and [Bowtie 2](http://bowtie-bio.sourceforge.net/bowtie2), so you will need *both* Bowtie 1 and Bowtie 2 indexes of a genome assembly to perform alignment. It's easiest to download one of the [Illumina iGenomes](http://support.illumina.com/sequencing/sequencing_software/igenome.html), collections of reference sequences and indexes for popularly studied organisms. Here are explicit instructions:

Download the Drosophila melanogaster build dm3 iGenome, available [here](ftp://igenome:G3nom3s4u@ussd-ftp.illumina.com/Drosophila_melanogaster/UCSC/dm3/Drosophila_melanogaster_UCSC_dm3.tar.gz). This is a 783-MB file. We assume you downloaded the dm3 iGenome to the directory `/home/testuser/Downloads`. Unpack it by entering
```
cd /home/testuser/Downloads
tar xvzf Drosophila_melanogaster_UCSC_dm3.tar.gz
```
in the shell. This could take a while, but once it's done, the Bowtie 1 index basename should be `/home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/BowtieIndex/genome`, while the Bowtie 2 index basename should be `/home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/Bowtie2Index/genome`.

**Warning:** You may think you already have Bowtie 1 and 2 indexes for a given genome assembly---perhaps dm3---but the contigs in one may not be exactly the same as the contigs in the other. When working with any reference in Rail-RNA, it is important to ensure that the Bowtie 1 and 2 indexes are built from the same FASTA. Check the [Bowtie 1 documentation](http://bowtie-bio.sourceforge.net/manual.shtml) and [Bowtie 2 documentation](http://bowtie-bio.sourceforge.net/bowtie2/manual.shtml) for information on how to build Bowtie indexes from reference FASTAs.

Now open your browser, and navigate to the URL https://raw.githubusercontent.com/nellore/rail/master/ex/dm3_example.manifest . You'll see the following text.
```
http://verve.webfactional.com/dm3_example_1_left.fastq       0       http://verve.webfactional.com/dm3_example_1_right.fastq        0       dm3_example-1-1
http://verve.webfactional.com/dm3_example_2_left.fastq       0       http://verve.webfactional.com/dm3_example_2_right.fastq        0       dm3_example-2-1
```
This is a Rail-RNA manifest file, and it is required for all Rail-RNA runs. Its format mirrors the manifest file format of [Myrna](http://bowtie-bio.sourceforge.net/myrna/), a predecessor of Rail. Each line corresponds to a different RNA-seq sample. A line for a single-end sample looks like this---
```
<FASTQ/FASTA URL>(tab)<URL MD5 checksum or 0>(tab)<sample label>
```
---while a line for a paired-end sample looks like this---
```
<FASTQ/FASTA URL 1>(tab)<URL 1 MD5 checksum or 0>(tab)<FASTQ/FASTA URL 2>(tab)<URL 2 MD5 checksum or 0>(tab)<sample label>
```
. URLs can be on the local filesystem, on the web, or if the [AWS CLI](http://aws.amazon.com/cli/) is installed, on Amazon S3. If an input file is not on the local filesystem, it will be downloaded by Rail. Manifest files may be hosted remotely as well.

Our Drosophila example is composed of two paired-end biological replicates, and the raw data is hosted at `http://verve.webfactional.com` . Let's create a new `railtests` directory in `testuser`'s home directory for running all our examples. 
```
mkdir -p /home/testuser/railtests
cd /home/testuser/railtests
```
Preprocessing and aligning the test data in `local` mode takes a single command:
```
rail-rna go local -x /home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/BowtieIndex/genome /home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/Bowtie2Index/genome -m https://raw.githubusercontent.com/nellore/rail/master/ex/dm3_example.manifest
```
. The run should complete after a few minutes. You can browse the output by entering
```
cd /home/testuser/railtests/rail-rna_out
ls
```
You'll find four directories:
```
alignments		cross_sample_results
coverage_bigwigs	introns_and_indels
```
See the Outputs section below for information on how to interpret what's in these directories.

Commonly used options in `local` mode are
* `-p/--num-processes`, which controls the number of processes Rail-RNA runs simultaneously. By default, Rail uses as many processing cores as your computer has less one so it doesn't monopolize resources. You may want to run on all cylinders by setting this equal to the number of available processing cores.
* `-o/--output`, which changes the output directory. By default, this is `rail-rna_out` in the current directory.

See the Reference section for a comprehensive description of command-line parameters.

We could have run Rail-RNA in two steps: by preprocessing first and subsequently aligning. You can try this yourself by running the following commands in sequence.
```
cd /home/testuser/railtests
rail-rna prep local -m https://raw.githubusercontent.com/nellore/rail/master/ex/dm3_example.manifest -o dmel_prepped -p 1
rail-rna align local -i dmel_prepped -m https://raw.githubusercontent.com/nellore/rail/master/ex/dm3_example.manifest -x home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/BowtieIndex/genome /home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/Bowtie2Index/genome -f
```
The `rail-rna prep local` command above is executed on a single thread (with `-p 1`) to ensure that only one download is performed at a time, which would be useful if our downloads were throttled. In the `rail-rna align local` command, the parameter `-f/--force` tells Rail to overwrite any existing outputs. You should end up with exactly the same output you obtained when you ran the `rail-rna go local` command.

Now you'll run an example that will break Rail. Navigate to the URL https://raw.githubusercontent.com/nellore/rail/master/ex/bad.manifest . The manifest will look like this:
```
http://verve.webfactional.com/bad.fastq       0        bad-1-1
```
It's a single-end sample called "bad," presumably because it's not good. Visit http://verve.webfactional.com/bad.fastq next. The file will be downloaded, or it will be displayed in your browser. If it's downloaded, navigate to the appropriate folder at the shell prompt, and enter
```
cat bad.fastq
```
. Either way, you'll see
```
@badrecord
ATACAGATGACAGATGACAGGGTAGAGACAAATAGACAGATGACGATGGACAGATGACAGATAGAACAGATAGAGA
+
IIIIIIIIIIIIII
@goodrecord
ATGGCATCAGTCAAGTCAAGATTACTAGTAGCCATACAAGATACATCGTTTAACGATTGTGGCACATACGTCACCA
+
IIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIIII
```
There's one sequence labeled "badrecord" and another labeled "goodrecord". "badrecord" is bad because its read sequence isn't the same length as its quality sequence. Without being told otherwise, Rail-RNA chokes on bad records, but it's good to see how it chokes to learn how to diagnose problems. Run Rail-RNA on the bad manifest like so---
```
cd /home/testuser/railtests
rail-rna go local -x /home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/BowtieIndex/genome /home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/Bowtie2Index/genome -m https://raw.githubusercontent.com/nellore/rail/master/ex/bad.manifest -o ./bad
```
---and you'll ultimately obtain output like this:
```
∀ Rail-RNA v0.1.8c
Started job flow on Saturday, Jul 18, 2015 at 07:36:29 PM EDT.

~.oOo.>

00h:00m:00s |___| Step 1/24: Count lines in input files
00h:00m:01s |___|     Completed 1 task.
00h:00m:01s |___|     Deleted temporary files.
00h:00m:01s |___| Step 2/24: Assign reads to preprocessing tasks
00h:00m:01s |___|     Partitioned 1 input into tasks.
00h:00m:03s |___|     Completed 1 task.
00h:00m:03s |___|     Deleted temporary files.
00h:00m:03s |___| Step 3/24: Preprocess reads
*****Errors encountered*****
Streaming command "cat /var/folders/rs/zytvc1753p9_bth4lrhbm7c80000gn/T/tmpCxbBKB/0 | /usr/local/raildotbio/pypy-2.5.0-osx64/bin/pypy /usr/local/raildotbio/rail-rna/rna/steps/preprocess.py --nucs-per-file=100000000 --gzip-output --push=/home/testuser/railtests/rail-rna_logs/preprocess/push --gzip-level 3   --bin-qualities >/home/testuser/railtests/rail-rna_logs/preprocess/0 2>/home/testuser/railtests/rail-rna_logs/preprocess/dp.map.log/0.0.log" failed; exit level was 1.
Job flow failed on Saturday, Jul 18, 2015 at 07:36:34 PM EDT. Run time was 5.503 seconds.
To start this job flow from where it left off, run:
/usr/local/raildotbio/pypy-2.5.0-osx64/bin/pypy /usr/local/raildotbio/rail-rna/dooplicity/emr_simulator.py -j /home/testuser/railtests/rail-rna_logs/resume_flow_WDEZ24GVC0TM.json -b /usr/local/raildotbio/rail-rna/rna/driver/rail-rna.txt -l /home/testuser/railtests/rail-rna_logs/flow.2015-07-18T19:36:27.934937.log -f --max-attempts 1 --num-processes 3
Traceback (most recent call last):
  File "app_main.py", line 75, in run_toplevel
  File "/usr/local/raildotbio/rail-rna/dooplicity/emr_simulator.py", line 1963, in <module>
    args.scratch, args.common, args.sort, args.max_attempts)
  File "/usr/local/raildotbio/rail-rna/dooplicity/emr_simulator.py", line 1719, in run_simulation
    max_attempts=max_attempts
  File "/usr/local/raildotbio/rail-rna/dooplicity/emr_simulator.py", line 1290, in execute_balanced_job_with_retries
    raise RuntimeError
RuntimeError
```
Rail is telling us that something went wrong with a command during preprocessing. Note the following.

1. Rail gives you a command you can use to resume a job flow if it's failed for a fixable reason. One possible reason is that you ran out of space on disk during a job flow, and you need to delete some of your files. You can highlight and copy the command that resumes your job flow with `Command+C` on a Mac or `CTRL+C` in Linux. If somehow you lose the resume command, you'll also find it in the last written file whose extension is `.log` in the log directory `/home/testuser/railtests/rail-rna_logs`. Enter 

        ls -tr /home/testuser/railtests/rail-rna_logs/*.log | tail -n 1
to get its path.

2. There's a log file in the command that failed, right after the `2>`. This file will tell you why the job flow failed. Open it with `less`:

        less /home/testuser/dmel/rail-rna_logs/preprocess/dp.map.log/0.0.log
. (You should `less` whatever log file appears for you after the `2>`). At the bottom of the file is the exception that made the job flow fail:

        Created local destination directory "/var/folders/rs/zytvc1753p9_bth4lrhbm7c80000gn/T/tmpQJHduB".
        Retrieving URL "http://verve.webfactional.com/bad.fastq"...
        Range of quality values found from random sample of 10000 records is (73, 73).
        Guessed Phred64 encoding.
        Traceback (most recent call last):
          File "app_main.py", line 75, in run_toplevel
          File "/usr/local/raildotbio/rail-rna/rna/steps/preprocess.py", line 863, in <module>
            mover=mover)
          File "/usr/local/raildotbio/rail-rna/rna/steps/preprocess.py", line 557, in go
            ) % (line_numbers[i], sources[i])
        AssertionError: Length of read sequence does not match length of quality string at line 4 of file "/var/folders/rs/zytvc1753p9_bth4lrhbm7c80000gn/T/tmpQJHduB/bad.fastq".
. So Rail noticed `@badrecord` was a bad record and failed. You can have Rail ignore bad records during preprocessing using the `--ignore-bad-records` command-line parameter:

        rail-rna go local -x /home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/BowtieIndex/genome /home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/Bowtie2Index/genome -m https://raw.githubusercontent.com/nellore/rail/master/ex/bad.manifest -o ./bad -f --ignore-bad-records
. This job flow should succeed, and you'll end up with exactly one aligned read in the directory `/home/testuser/railtests/bad/alignments`. Ignoring bad records may be useful when you're analyzing hundreds of samples and, for example, one file is truncated, but you'd like to analyze all its available reads anyway. Sometimes, you can't anticipate the integrity of the data you're analyzing, but you don't want your job flow to fail because of a handful of bad records.

To test Rail-RNA in `parallel` mode, you should have IPython installed. If the Rail-RNA installer didn't prompt you to install it, you already have it. Detailed instructions on starting IPython clusters over many different cluster configurations may be found [here](http://ipython.org/ipython-doc/dev/parallel/parallel_process.html). The IPython documentation around this link teaches you how to create a profile for a cluster configuration and how to start a cluster. An IPython cluster is nothing but a collection of Python interpreters ("engines") running on processing cores distributed across some networked computers. Rail-RNA does not start an IPython cluster for you; rather, it detects a running IPython cluster and runs itself over that. You can choose the IPython profile Rail-RNA should use with the `--ipython-profile` command-line parameter. If left unspecified, this is taken to be the default profile.

For testing purposes, you can run an IPython cluster on just your machine by entering
```
ipcluster start -n <k>
```
, where `<k>` is the number of IPython engine processes you want to run. `<k>` is analogous to the `-p/--num-processes` parameter of Rail-RNA in local mode. Now rerun the first Drosophila example except in `parallel` mode by entering
```
rail-rna go parallel -x /home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/BowtieIndex/genome /home/testuser/Downloads/Drosophila_melanogaster/UCSC/dm3/Sequence/Bowtie2Index/genome -m https://raw.githubusercontent.com/nellore/rail/master/ex/dm3_example.manifest -f
```
What happens is pretty unimpressive: Rail runs like it does in local mode. But IPython Parallel lends Rail versatility: there are many different IPython cluster configurations you can set up on, say, your institutional computer cluster. But there is one caveat: in `parallel` mode, you *must* make sure the output directory (specified with `-o/--output`) and the log directory (specified with `--log`) are at paths accessible to **all** the nodes in your cluster running IPython engines. Rail-RNA aggregates intermediate data in the log directory between any two successive steps, and all nodes must be able to stream data from that directory to complete their assigned tasks. Moreover, outputs must go to the same place, and some paths on a cluster refer to different places on different nodes. For example, you probably shouldn't make a subdirectory of `/tmp` your output or log directory on a conventional computer cluster because `/tmp` tends to be a node-local temporary directory.

### Aligning in `elastic` mode: a human example

**Warning: running this example will cost money**, but probably no more than US$5.

You should have performed the steps under the section Setting up Rail-RNA for use with Amazon Elastic MapReduce above to complete this example.

Visit https://raw.githubusercontent.com/nellore/rail/master/ex/hg19_example.manifest in your browser. Listed are two single-end human samples with just 20,000 reads each. They were generated with expression profiles of two [GEUVADIS](http://www.geuvadis.org) lymphoblastoid cell line samples in a way we describe in our [paper](http://biorxiv.org/content/early/2015/05/07/019067), but because there are so few reads, you probably couldn't tell which GEUVADIS samples we used if you didn't have the sample labels in the manifest file.

Let's use Elastic MapReduce to both preprocess and align these data. Since you'll be storing the results on Amazon's [Simple Storage Service](http://aws.amazon.com/s3/) (S3), you should first read up on [working with buckets](http://docs.aws.amazon.com/AmazonS3/latest/dev/UsingBucket.html). The short story is that on S3, a bucket is something like a directory in a filesystem, except

1. Unless you specify otherwise, only your account can access it.
2. Bucket names are globally unique: if someone else has taken a bucket name in any Amazon region, you can't have it.
3. Underscores in bucket names are a bad idea when you use Elastic MapReduce. They cause weird problems. Don't ask why; just go with it.
4. A bucket is located in a specific Amazon region---that is, a bucket has a physical location in an Amazon data center, and that's where your files go.

You can create a bucket at the command line using the AWS CLI. Enter
```
aws s3 mb s3://this-is-the-bucket-name-you-make-up --region <a valid region>
```
. A list of valid regions is available [here](http://docs.aws.amazon.com/general/latest/gr/rande.html). Since you specified your default region when configuring the AWS CLI, if you leave the `--region` part out above, the bucket will be created in your default region---typically `us-east-1`.

But you don't *have* to create a bucket yourself before using Rail; if it doesn't already exist, Rail will automatically create the bucket you specify in your output directory path for you. We went through this exercise so you understand that the root of your output directory on S3 will always be a bucket in some region. Note that you can use Amazon's [web interface](https://console.aws.amazon.com/s3/home) to manipulate buckets, too.

If you've set up the AWS CLI properly, you can preprocess and align the example human dataset in the cloud with one command:
```
rail-rna go elastic -m https://raw.githubusercontent.com/nellore/rail/master/ex/hg19_example.manifest -a hg19 -o s3://this-is-the-bucket-name-you-make-up/human_example --core-instance-type c3.2xlarge --master-instance-type c3.2xlarge -c 1
```
. This command reserves two [`c3.2xlarge` EC2 instances](http://aws.amazon.com/ec2/instance-types/) to execute a Rail-RNA job flow that dumps its output to `s3://this-is-the-bucket-name-you-make-up/human_example`. =There's always one master instance, whose type is specified with the `--master-instance-type` command-line parameter above; and the `-c` parameter specifies the number of core instances, whose type is specified with `--core-instance-type`. The master instance manages the Hadoop cluster that will run your job, scheduling and coordinating tasks that are executed on slave nodes---which for Rail-RNA are generally core instances. We recommend using at least 40 `c3.2xlarge` core instances for every hundred RNA-seq samples with 50 million reads each. You might also consider using `c3.8xlarge` instances, each of which has four times the resources of a `c3.2xlarge` instance; so in this case, the recommended ratio is at least 10 `c3.8xlarge` instances for every hundred RNA-seq samples with 50 million reads each. For our small example, we use only one core instance. The `-a hg19` parameter specifies that the input data should be aligned to hg19.

**Warning**: Your job flow will execute in the default region you chose when you set up the AWS CLI unless you tack a `--region <desired region>` onto the command above. If your output bucket is in a region different from your Elastic MapReduce cluster, transferring data between the cluster and S3 will take longer and slow down your job. 

Executing the `rail-rna go elastic ...` command above gives the following output.
```
testcomputer:~ testuser$ rail-rna go elastic -m https://raw.githubusercontent.com/nellore/rail/master/ex/hg19_example.manifest -a hg19 -o s3://this-is-the-bucket-name-you-make-up/human_example --core-instance-type c3.2xlarge --master-instance-type c3.2xlarge -c 1
Loading...
Checked all files listed in manifest file.
Copied Rail-RNA and bootstraps to S3.

∀ Rail-RNA v0.1.8c
Started job flow submission script on Saturday, Jul 18, 2015 at 08:50:34 PM EDT.

~.oOo.>

00h:00m:00s |___| Read job flow from input JSON.
00h:00m:10s |___| Verified that output directories on S3 are writable.
00h:00m:23s |___| Set up output directories on S3.
00h:00m:25s |___| Submitted job flow.
*****Job flow ID is j-2NSJ3SJPGKC58 .*****
*****Submission can be monitored at https://console.aws.amazon.com/elasticmapreduce/?region=eu-west-1#cluster-details:j-2NSJ3SJPGKC58 .*****
00h:00m:25s |___| Opening URL in default browser, if possible.

<.oOo.~

Finished job flow submission script on Saturday, Jul 18, 2015 at 08:51:00 PM EDT. Run time was 25.789 seconds.
```
If all goes well, your browser will open the Elastic MapReduce interface for monitoring your job flow. If that doesn't happen, the URL for viewing your job flow is included in Rail-RNA's output, and you can copy and paste it into your browser's address bar.

Explore. Click on things. You'll first see something like

![EMR Interface](https://raw.githubusercontent.com/nellore/rail/master/assets/emrinterface.png "EMR Interface")

. If you click on Steps, you'll see

![EMR Steps](https://raw.githubusercontent.com/nellore/rail/master/assets/emrsteps.png "EMR Steps")

. These are the steps Rail-RNA will march through to align the human example. If you click on Bootstrap Actions, you'll see

![EMR Bootstrap Actions](https://raw.githubusercontent.com/nellore/rail/master/assets/emrsteps.png "EMR Bootstrap Actions")

. When an Elastic MapReduce cluster starts up, its nodes are not equipped with the software Rail needs to run a job flow. Bootstrap actions are executed before the job flow begins to install this required software. Once the job flow is finished, all the software and any temporary files that have accumulated on the cluster are wiped. This is a virtue of using cloud computing to do your bioinformatics: you start with *exactly* the same machines and software configuration, making your results highly reproducible.

It's possible you'll want to click on Terminate soon after starting the job flow to avoid incurring any charges---and that's fine, but you may also want to delete Rail-RNA's detritus on S3 using the [console](https://console.aws.amazon.com/s3/home). This includes the directories `s3://this-is-the-bucket-name-you-make-up/human_example.dependencies` and `s3://this-is-the-bucket-name-you-make-up/human_example.logs`. When Rail-RNA launches a job on Elastic MapReduce, it copies itself to S3 so the version of Rail you use in the cloud is precisely the version you use on your computer. This copy is stored in the directory that ends with `dependencies`. The directory that ends with `logs` is used by Elastic MapReduce to record stats on your job flow. This is what you view in the Elastic MapReduce web interface. Another directory---`s3://this-is-the-bucket-name-you-make-up/human_example.intermediate`---will appear on S3 if you run the job flow from end to end. This directory stores intermediate data from one step that's streamed into some other step of the Rail-RNA pipeline. It shouldn't be touched until a job flow is complete, but afterwards, feel free to axe it. Both the `intermediate` and `dependencies` directories are purged automatically after four days to avoid your incurring extra S3 charges without your noticing. You can toggle how many days these directories remain on S3 with the `--intermediate-lifetime` command-line parameter.

Here's a shot of the job flow in progress.

![EMR Steps in Progress](https://raw.githubusercontent.com/nellore/rail/master/assets/emrstepsinprogress.png "EMR Steps in Progress")

If you decided to continue the job flow, and your steps don't look something like this, something's gone wrong. Can't figure out what? Complain in the [Gitter](https://gitter.im/nellore/rail).

When the job flow is complete---

![EMR Steps Complete](https://raw.githubusercontent.com/nellore/rail/master/assets/emrstepsinprogress.png "EMR Steps Complete")

---you can browse the outputs in the [console](https://console.aws.amazon.com/s3/home). You'll find them at `s3://this-is-the-bucket-name-you-make-up/human_example`. The AWS CLI can also be used to list the contents of a directory like so:
```
testcomputer:~ testuser$ aws s3 ls s3://this-is-the-bucket-name-you-make-up/human_example/
                           PRE alignments/
                           PRE coverage_bigwigs/
                           PRE cross_sample_results/
                           PRE introns_and_indels/
```
You can download all the results to your computer like so:
```
mkdir /home/testuser/human_example
cd /home/testuser/human_example
aws s3 cp s3://this-is-the-bucket-name-you-make-up/human_example/ ./ --recursive
```
. **Warning: transfers from S3 to non-EC2 computers [cost money](http://aws.amazon.com/s3/pricing/).**

To divide the human example up into preprocess and align job flows, try the following commands.
```
rail-rna prep elastic -m https://raw.githubusercontent.com/nellore/rail/master/ex/hg19_example.manifest -o s3://this-is-the-bucket-name-you-make-up/human_example --core-instance-type c3.2xlarge --master-instance-type c3.2xlarge -c 1
rail-rna align elastic -m https://raw.githubusercontent.com/nellore/rail/master/ex/hg19_example.manifest -a hg19 -o s3://this-is-the-bucket-name-you-make-up/human_example --core-instance-type c3.2xlarge --master-instance-type c3.2xlarge -c 1
```

You should now know enough figure out how to use Rail-RNA to align your RNA-seq data! Refer to the Outputs and Reference sections below for further details on, respectively, changing output formats and command-line parameters.

## Outputs
There are several classes of outputs. You can toggle which outputs are written with the `-d/--deliverables` command-line parameter for `go` and `align` job flows. By default `--deliverables` is set to `tsv idx bam bw bed`, which is all the outputs described below. You might decide that you don't need the alignment BAMs, however. In that case, you could use `--deliverables tsv idx bw bed`. This will make Rail-RNA take less time to run and will also save you space---especially useful on S3, where storage is rented.

* `tsv`: These are gzip-compressed cross-sample outputs. They appear in the `cross_sample_results` subdirectory of the output directory.
  * `counts.tsv.gz`: A labeled matrix whose (i, j)th element takes the form "x<sub>ij</sub>,y<sub>ij</sub>", where x<sub>ij</sub> is the number of primary alignments in sample i to group j, and y<sub>ij</sub> is the number of uniquely aligning reads in group j. Here, a group is a chromosome, the set of unmapped reads U, the set of mapped reads M, or the set of all reads A; and "uniquely aligning read" means that there is exactly one alignment of the read with the highest alignment score. For group U, x<sub>ij</sub> = y<sub>ij</sub>. For group M, x<sub>ij</sub> is the sum of all the x<sub>ij</sub>s in the chromosome columns. For group A, x<sub>ij</sub> is the total number of reads, while y<sub>ij</sub> is the sum of the y<sub>ij</sub>s in groups U and M.
  * `junctions.tsv.gz`: a labeled matrix whose (i, j)th element is the number of reads in sample j covering intron i. Introns are in the first column. Each one takes the form `<chromosome>;<strand (+/-)>;<1-based start position (inclusive)>;<1-based end position (exclusive)>`. Sample names are in the first row.
  * `[insertion|deletion]s.tsv.gz`: a labeled matrix whose (i, j)th element is the number of reads in sample j covering [insertion|deletion] i. [Insertion|deletion]s are in the first column. An insertion takes the form `<chromosome>;<inserted base sequence>;<1-based position of the last base before the insertion>;<1-based position of the last base before the insertion>`. A deletion takes the form `<chromosome>;<deleted base sequence>;<1-based position of the first deleted base>;<1-based position of the first base after the deletion>`.
  * `normalization.tsv.gz`: each row takes the form `<sample name>`(tab)<`--normalize-percentile` normalization factor for coverage vector composed of primary alignments>(tab)<`--normalize-percentile` normalization factor for coverage vector composed of unique alignments>. The default percentile is `0.75`, corresponding to [upper-quartile normalization](http://www.biomedcentral.com/1471-2105/11/94).
* `idx`: This refers to the file `isofrags.tar.gz` that appears in the `cross_sample_results` subdirectory of the output directory. In general, it should be left gzipped; it can be used to align a new sample to the transcript fragments obtained from an old Rail-RNA run. Say you've aligned 500 samples from the same tissue type with Rail, and you think the list of introns you found is pretty comprehensive. Now say you just obtained another 10 samples from the same tissue type, and you want to align them. You can skip looking for novel junctions in those 10 samples by passing Rail-RNA's `go` or `align` job flow the path to this file as an argument of the `--isofrag-idx` command-line parameter.
* `bw`: These are coverage bigWigs, and they appear in the `coverage_bigwigs` subdirectory of the output directory. There are two for each sample. One is called `<sample name>.bw`, and it encodes coverage of the genome by primary alignments. The other is called `<sample name>.unique.bw`, and it encodes coverage of the genome by uniquely aligning reads, where a uniquely aligning read has exactly one alignment with the highest alignment score. There are also coverage bigwigs for each chromosome. `[mean|median].<chr>.bw` encodes the [mean|median] coverage at each base on chromosome `<chr>` by primary alignments, and `[mean|median].<chr>.bw` encodes the [mean|median] coverage at each base on chromosome `<chr>` by uniquely aligning reads. Leo Collado-Torres describes how to use bigWigs as input to downstream analysis tools like [`derfinder`](http://bioconductor.org/packages/release/bioc/html/derfinder.html), [`edgeR-robust`](http://bioconductor.org/packages/release/bioc/html/edgeR.html), and [`DESeq2`](http://bioconductor.org/packages/release/bioc/html/DESeq.html) [here](http://lcolladotor.github.io/protocols/bigwig_DEanalysis/). Note that a bigWig is typically an order of magnitude smaller than a BAM.
* `bam`: These are alignment BAMs and their corresponding indexes (BAIs) that appear in the `alignments` subdirectory of the output directory. By default, there's one BAM per sample per chromosome taking the form `alignments.<sample name>.<chr>.bam`. You can use the `--do-not-output-bam-by-chr` command-line parameter for `go` and `align` job flows to output one BAM per sample. In that case, the filename takes the form `alignments.<sample name>.bam`. Note that outputting BAMs by chromosome is in general faster because it increases parallelism.
* `bed`: These are BED files that mirror TopHat 2's output BEDs. They appear in the `introns_and_indels` subdirectory of the output directory. For each sample `<sample name>`, there are three BEDs: `junctions.<sample name>.bed`, `insertions.<sample name>.bed`, and `deletions.<sample name>.bed`. Quotes in the following statements are from the [TopHat 2 manual](https://ccb.jhu.edu/software/tophat/manual.shtml). Recall that BED always uses 0-based coordinates.
  * `junctions.<sample name>.bed`: "Each junction consists of two connected BED blocks, where each block is as long as the maximal overhang of any read spanning the junction. The score is the number of alignments spanning the junction."
  * `deletions.<sample name>.bed`: "chromLeft refers to the first genomic base of the deletion."
  * `insertions.<sample name>.bed`: "chromLeft refers to the last genomic base before the insertion."

## Reference

### Algorithm options (common to all modes)
  -k <int>                         report up to <int> alignments per read;
                                   takes precedence over any -k value
                                   specified in --bowtie2-args (def: no k)
  --bowtie2-args <str>             arguments to pass to Bowtie 2, which is
                                   always run in "--local" mode (def: Bowtie 2
                                   defaults)
  --isofrag-idx/-fx <file>         tar.gz containing transcript fragment
                                   (isofrag) index from previous Rail-RNA run
                                   to use in lieu of searching for introns
                                   (def: none; search for introns)
  --partition-length <int>         smallest unit of genome addressable by
                                   single task when computing coverage (def:
                                   5000)
  --max-readlet-size <int>         max size of read segment to align when
                                   searching for introns (def: 25)
  --readlet-config-size <int>      max number of exonic bases spanned by a
                                   path enumerated in intron DAG (def: 35)
  --min-readlet-size <int>         min size of read segment to align when
                                   searching for introns (def: 15)
  --readlet-interval <int>         distance between start positions of
                                   successive overlapping read segments to
                                   align when searching for introns (def: 4)
  --max-intron-size <int>          filter out introns spanning more than <int>
                                   bases (def: 500000)
  --min-intron-size <int>          filter out introns spanning fewer than
                                   <int> bases (def: 10)
  --min-exon-size <int>            try to be sensitive to exons that span at
                                   least <int> bases (def: 9)
  --do-not-drop-polyA-tails        do not ignore any readlet that is a string
                                   of only A nucleotides
  --search-filter <choice/int>     filter out reads searched for introns that
                                   fall below threshold <int> for initially
                                   detected anchor length; or select <choice>
                                   from {"strict", "mild", "none"} (def: none)
  --intron-criteria <dec,int>      if parameter is "f,c", filter out introns
                                   that are not either present in at least a
                                   fraction f of samples or detected in at
                                   least c reads of one sample (def: 0.05,5)
  --normalize-percentile <dec>     percentile to use when computing
                                   normalization factors for sample coverages
                                   (def: 0.75)
  --tie-margin <int>               allowed score difference per 100 bases
                                   among ties in max score. For example, 150
                                   and 144 are tied alignment scores for a
                                   100-bp read when --tie-margin is 6 (def: 0)
  --library-size <int>             Library size (in millions of reads) to
                                   which every sample's coverage is normalized
                                   when computing average coverage (def: 40)
### Output options (common to all modes)
  -o/--output <dir>                output directory; must be local or on S3
                                   (def: ./rail-rna_out)
  -d/--deliverables <choice,...>   comma- or space-separated list of desired
                                   outputs. Choose from among {"idx", "tsv",
                                   "bed", "sam" | "bam", "bw", "itn"}. (def:
                                   idx,tsv,bed,bam,bw)
  --drop-deletions                 drop deletions from coverage vectors
                                   encoded in bigWigs
  --do-not-output-bam-by-chr       place all of a sample's alignments in one
                                   file rather than dividing them up by
                                   chromosome
  --do-not-output-ave-bw-by-chr    place all of a sample's average coverage
                                   values in one file rather than dividing
                                   them up by chromosome
  --indel-criteria <dec,int>       if parameter is "f,c", suppress indels from
                                   cross-sample TSVs that are not either
                                   present in at least a fraction f of samples
                                   or detected in at least c reads of one
                                   sample (def: 0.05,5)
  --bam-basename <str>             basename for BAM output (def: alignments)
  --bed-basename <str>             basename for BED output (def: *empty*)
  --tsv-basename <str>             basename for TSV output (def: *empty*)
  --idx-basename <str>             basename for transcript fragment index
                                   output (def: isofrags)