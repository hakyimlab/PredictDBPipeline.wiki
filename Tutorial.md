# Tutorial

To illustrate how to use the PredictDB pipeline, we have curated some
example input files derived from the GEUVADIS consortium. By the end of
this tutorial, you will have downloaded a 285MB tar.gz file, decompress
it (decompresses to about 4GB), and create two of your own prediction
databases, which can then be used with PrediXcan and MetaXcan.

First, clone the repository into a location where you can submit PBS
jobs to a computing cluster:

```
git clone https://github.com/hakyimlab/PredictDBPipeline
```

Then, `cd` into the `joblogs/example/` subdirectory and run the script
`download_data.sh`:

```
cd PredictDBPipeline/joblogs/example/
./download_data.sh
```

This will download all necessary data to train the models, create the
intended directory structure for the pipeline, and move all files to
the correct locations. The files downloaded are:

- `GD462.GeneQuantRPKM.50FN.samplename.resk10.txt.gz`: contains
normalized expression quantification data in Lymphoblastoid Cell Lines
from the GEUVADIS consortium. Data from this file is extracted and
placed in the directory `data/input/expression_phenotypes/` under the
name `geuvadis.expr.txt`.
- `gencode.v12.annotation.gtf.gz`: a gene annotation file from gencode
v12 which was used in the quantifying gene expression. Data from this
file is extracted and placed in the directory
`data/input/annotations/gene_annotation/` under the name
`gencode.v12.genes.gtf` 
- `geuvadis.snps.txt.gz`: Genotype data of the samples. Only snps
from HapMap are included. (See repo for how this was generated). This
file is unzipped and placed in the directory `data/input/genotypes/`
- `geuvadis.annot.txt.gz`: A SNP annotation for the snps in genotype
file. (See repo for how this was generated). This file is unzipped and
placed in the directory `data/input/annotations/snp_annotation/`.

All of the parameters for building the models are specified in
`joblogs/example/model_parameters.py`, so there's very little work for
you to do.  Before proceeding though, you may have to change
file permissions of all scripts to make them executable (chmod +x 
joblogs/example/* script/*).

From the `example/` directory run:

```
python preprocess_example.py
```

**NB**: Please note that this python script, as well as all other python
scripts in this pipeline use python 2.7.9. You will also likely have to
load an R module (version 3.1.0) if you do not have that in your
environment by default.

`preprocess_example.py` will take care of all tasks related to splitting
up the training data and preparing it for the machine learning step of
the pipeline.  It will take a few minutes to complete all tasks.

Next, run:

```
python train_models.py
```

This will submit 22 jobs to the high performance computing cluster,
where each job is training models for all genes on a single chromosome.
This step will take several hours to complete, as even though many of
the models are being trained in parallel, the worker responsible for
chromosome 1, for example, has 2479 genes to examine.  For each gene,
we're attempting to train a 10-fold cross-validated ElasticNet model,
and we'll save the results in two tables.  One table, called the results
table, will contain summary statistics on each model, like the number of
snps used in the model and the cross-validated $R^2$. The other table
is called the weights table, and, as you would expect, contains the
weights for each SNP in the model.  In addition to these tables, each
worker node will also produce a log file containing info like the number
of genes included in the expression data and the seed used for random
splitting of the data, and we also calculate the covariance of the
training genotype data, subsetted to the snps used in each model.

When all of the jobs are finished, you can cd into the `scripts/`
directory and run the command

```
python check_job_logs.py example/
```

This will check the stdout files of each job (which have been set to be
located within the `joblogs/example/` directory) and do a simple check
to verify the jobs have terminated properly. It is also recommended that
you inspect the stderr files for any strange behavior which might have
occurred.

If everything looks ok, you can then cd into the `joblogs/example/`
directory and run:

```
python post_process.py
```

This will take each of the files produced by the different worker nodes
and concatenate them together, so you have one results file, one weights
file, etc. Then it will take each of these files and create a sqlite
database containing each of the different tables. One exception to this
is the covariance file, which will exist as its own gzipped text file.
Immediately after creating the first database, this script calls upon
another to produce another database with slightly altered schema and
doesn't contain any linear models which didn't reach significance at
FDR < .05 and has protein-coding genes only.  This filtered db is the
file to use with PrediXcan and MetaXcans/

The sqlite databases and the covariance file will exist in the
directories `data/output/dbs/` and `data/output/allCovariances/` 
respectively.

#### Specifying your own parameters

Now that you've seen some basic functionality of how this pipeline
works, you can start to play with the parameters.

First, create a new subdirectory within `joblogs/` with a name of your
choosing. This will serve as the 'home base' for a different model
run, where you will specify different parameters like input file names
or the Elastic Net alpha value.

Copy the files `model_parameters.py`, `post_process.py`,
`train_models.py`, `train_model_by_chr.pbs`, and `create_model.R` from
the example directory into the new directory:

```
$ cp example/model_parameters.py example2/
$ cp example/post_process.py example2/
$ cp example/train_models.py example2/
$ cp example/train_model_by_chr.pbs example2/
$ cp example/create_model.R example2/
```

Go ahead and edit the file `model_parameters.py` and change the variable
`ALPHA` to '1.0' and `WINDOW` to '1e5'. This will change the alpha
parameter in the Elastic Net models and the size of the window in
searching for cisEqtls.

We've already preprocessed the input files, so you can go right to
running the command `python train_models.py`, and follow all remaining
steps as above.

#### Giving your own inputs

If you would like to use your own inputs for this pipeline, get them in
the correct format, and place them in the proper directory.  Make a new
subdirectory in `joblogs/` and copy over all scripts as above into it.
You will also have to copy over the `preprocess_example.py` script.  If
you are using some of the same input files from previous runs (maybe the
annotation files), you can edit this script to remove the chunks related
to preprocessing the applicable files.

To adjust for your own inputs, edit the file `model_parameters.py`.
Here's a description of the variables to edit:

    - STUDY_NAMES: A list of strings that will be identifiers for each
    prediction model you are producing. In the example, we were only
    using geuvadis data, but for GTEx, each entry would be something
    like 'GTEx_Whole_Blood'.
    - GENE_ANNOTATION_FN: The name of the gene annotation file. It's
    assumed that this is a gtf file and it is located correctly.
    - SNP_ANNOTATION_FN: The name of the SNP annotation file. It's
    assumed that this is formatted correctly and in the correct
    location.
    - GENOTYPE_FNS: A list of strings giving the names of the genotype
    files. They should be in the same order as the STUDY_NAMES.
    - EXPRESSION_FNS: A list of strings giving the names of the
    expression files. They should be in the same order and STUDY_NAMES.
    - SNPSET: A string giving the name of the snpset you used
    - ALPHA: A string represention of a float between 0.0 and 1.0.
    - RSID_LABEL: A string giving the rsid version of the snps used.
    Should be the name of the 6th column in the snp annotaiton file.
    - WINDOW: A string representation of a float/integer specifying the
    search size for snps outside a gene which may influence gene
    expression.

#### Summary

This tutorial has shown how to use the PredictDB pipeline to generate
your own prediction models. You can then use these models to predict
gene expression if you have a person's genotype using PrediXcan, or you
can use the results of a GWAS to infer PrediXcan's results using our
method MetaXcan.
