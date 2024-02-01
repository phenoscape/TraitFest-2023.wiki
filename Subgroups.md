Title and document your subgroup here.

## _Subgroup 1: Images to traits_
* Goal: Draft a paper outlining tools and pipelines available for annotating characters from images (presence/absence; shape; color; size)
* Members: Jennifer C. Girón, Bahadir Altintas, Xiaojun Wang, Israel Borokini, Arthur Porto (part), István Mikó (part), Meghan Balk (part), Wasila Dahdul (part)

Here is a link to our [resources document](https://docs.google.com/document/d/1DKytOEDs-GacE7L7MPeSbVB3p6cE6cUE6SrL0hnA94Y/edit) with a list of tools and references dealing with images in biodiversity research. Feel free to add to it.

## _Subgroup 2_
* Behavioral subgroup
  * Goal: Build a pipeline using existing tools to quantify behavior in Arachnids and Lepidoptera. 
  * Members: Lin Yan, Christopher Lawrence
  * Pipeline outline can be found [here](https://docs.google.com/document/d/15c-jxvq7sYhpI6H5aNipPUtl9ebRT-HQgMOl-AgdAO4/edit?usp=sharing). The code will be posted as the project progress. 

* Image subgroup
  * Goal: establish working pipeline for automating landmarks on 2D images to obtain tooth measurements that can be found [here](https://github.com/calcharp/TraitFest_ml-morph/pull/1/commits/e4123f638ba7855d8abd70198015f66290c2bc82). We are also developing and 
    implementing a pipeline to evaluate the utility of point vs line based landmarks. 
  * Members: Caleb Charpentier, Basanta Khakurel, Brenen Wynd
  * Product: https://github.com/calcharp/TraitFest_ml-morph
      DISCLAIMER: images are not publicly available as they are the primary data for a seperate, 
      currently unpublished study. 


## _Subgroup 3_
* Goal: To create a pipeline to generate networks representing trait dependencies from a character matrix + ontology annotations. 
* Members: Joe Keating; Diego S. Porto; Elie Alhajjar; Hilmar Lapp (part)

We created a pipeline---PhenoNet---to study the evolution of complexity in fishes. Basically we modeled each taxon as a graph containing all anatomical entities and their dependencies and then employed graph-based metrics to describe organismal complexity and reconstruct it along the tree. The pipeline is available through an R script in the TraitFest repo.
Link: https://github.com/phenoscape/TraitFest-2023/blob/main/PhenoNet.R


## _Subgroup 4 and 5 Trait Repository_
* Goal: Create a repository for various kinds of traits and make it work. 
* Members: Sergei Tarasov, Anahi Espindola, Isadora Fluck, István Mikó, Meghan Balk, Giulio Montanaro, Jim Balhoff, Paula Mabee, Jennifer C. Girón (part), Katja Seltmann, Michele Rossini

** Range and climatic traits subgroup
 * Members: Anahi Espindola, Isadora Fluck

We created the repository [PhenoRepo](https://github.com/phenoscape/pheno-repo), a repository of semantic traits for any phenotypes, including morphological, ecological, and environmental data. Users can upload owl files to the GitHub repository, indexed in the repo. This is an instance-based repository. We created the repository and tested it with data from diverse sources.

Wrote a workflow and infrastructure to apply reasoning to the data. Included setting up a Docker image, can upload owl and export a queriable triple store database.

We also used [PhenoScript](https://github.com/sergeitarasov/PhenoScript) to create owl files from Darwin Core Archives from occurrence data. Environmental data and measurement data were converted into PhenoScript format, which then was converted to owl and uploaded to the PhenoRepo. These were also converted to human readable markdown syntax that may be included into the Darwin Core Archives or publication.

See our [presentation](https://docs.google.com/presentation/d/1ATCcP4LyD8mXbyg00RN5d9U6CcCTAFX3J0hfbVILPk8/edit?usp=sharing)



## _Subgroup 7 Bryozoan Resurrection_
* Goal: Create a workflow to extract images and captions from PDFs of bryozoan morphology into a usable format and explore using a text annotation tool (ChatGPT) to mine captions for anatomical terms 
* Members: Arthur Porto, Meghan Balk, Wasila Dahdul, Diego Sasso Porto, Jim Balhoff
* Products: 
  - [Bryozoan Attribute Ontology](https://github.com/megbalk/bryo)
    - results:
      - added 11 new terms
    - next steps:
      - add anatomical terms
      - add trait terms derived from LitBryo output
      - merge with OBA and UBERON
      - submit to OBO
    - potential snafus:
      - unable to merge with OBA or UBERON
      - constrained by UBERON, may need a separate application ontology
      - possibly too few terms to be meaningful for character matrices and inferences?
  - [LitBryo](https://github.com/megbalk/lit-bryo)
    - results:
      - extracted images from 441 pdfs
      - used already trained ML to sort out the images
      - did a surprisingly good job of recognizing non-SEM images that are bryozoans and separating out SEM images that are not bryozoans
      - output of 2874 images; 881 are useful
    - next steps:
      - parse json files of captions to extract information
      - create dataset of bryozoan traits
      - input trait dataset into the KB and FuTRES
      - create [pipeline](https://docs.google.com/drawings/d/16MkhhhulWRJw64zVsxPRdJDmQc55MSqk76cOY2WaRlU/edit) from images & text to trait matrix to datastore
      - write up Bryozoans as a case study for the above pipeline
    - potential snafus:
      - reproducibility with images; perhaps use a csv of pdfs from which the images came from
      - older images may be difficult


## _Subgroup 8: ubeRsim_
* Goal: Create an R package that can efficiently calculate a range of semantic similarity metrics without requiring ontologies and data to be part of the Phenoscape KB.
* Members: Hilmar Lapp
* Product(s): [phenoscape/ubeRsim](https://github.com/phenoscape/ubeRsim)

Most of the description is in [this project idea](https://github.com/phenoscape/TraitFest-2023/issues/20). 