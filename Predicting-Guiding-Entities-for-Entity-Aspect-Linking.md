Shubham Chatterjee and Laura Dietz. 2022. [Predicting Guiding Entities for Entity Aspect Linking](https://www.cs.unh.edu/~sc1242/publications/pdf/cikm2022.pdf). In _Proceedings of the 31st ACM International Conference on Information and Knowledge Management (CIKM '22)._

This is an online appendix for the paper. This page contains:
- Instructions on how to execute the code. 
- Links to datasets used and additional resources developed for this paper.

Shield: [![CC BY-SA 4.0][cc-by-sa-shield]][cc-by-sa]

All data associated with this work is licensed and released under a
[Creative Commons Attribution-ShareAlike 4.0 International License][cc-by-sa]. The TREC Complex Answer Retrieval and entity aspect linking datasets have their individual licenses. For details, check the respective web pages.

[![CC BY-SA 4.0][cc-by-sa-image]][cc-by-sa]

[cc-by-sa]: http://creativecommons.org/licenses/by-sa/4.0/
[cc-by-sa-image]: https://licensebuttons.net/l/by-sa/4.0/88x31.png
[cc-by-sa-shield]: https://img.shields.io/badge/License-CC%20BY--SA%204.0-lightgrey.svg

## 1. Downloads
### 1.1. Publicly available datasets

| Resource | Comments |
|:--------|:-------------|
| [TREC Complex Answer Retrieval (CAR) dataset](http://trec-car.cs.unh.edu/datareleases/) | We use the `paragraphCorpus`. |
| [Entity aspect linking dataset](https://www.cs.unh.edu/~dietz/eal-dataset-2020/) | We use the following subsets from this dataset: `train-small`, `test`, `nanni-test`, `validation`. |

### 1.2. Resources released with this work

| Resource | Comments |
|:--------|:-------------|
| [Entity ranking dataset](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/Edl0jroPjVVMkv_tqFWHFuwBdCOpmBv0c372zhxx9-f2Gw?e=8bcos2) | Entity ranking dataset derived from the entity aspect linking dataset above.|
| [Trained models](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/EUUYy3R44EZFk2ldwljWsJYBqVuIPm0ll6Z6uK40KdAkOg?e=MRFT05) | Trained models (entity ranking + entity aspect linking baselines).|
| [Runs](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/EUiYz7j_c3BKseBtKiFqi58Btu9_9rI3OKm7hww4Hy58aA?e=6mIfHH) | Both entity ranking runs and aspect ranking runs provided. Runs in standard TREC format.|
| [Learning-To-Rank](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/EXcspVvT5NRFq3YSZU4o83IBLGwuy8TyEYxkiDKyPJTl6g?e=Cprzba) | Both runs as well as trained models are provided.|
| [Entity embeddings](https://universitysystemnh-my.sharepoint.com/:u:/g/personal/sc1242_usnh_edu/EUBoNIM0dBlLr3bKQ5PthZ4BKkiNKbKHgxkpU572SGuYJQ?e=zdYwjn) | Mapping from CAR EntityIds to Wikipedia2Vec/E-BERT embeddings.|

## 2. Running the code

Below, we provide instructions on how to use the code provided in this repository. In general, you can use the `--help` option with evey python script to look at the complete set of arguments to be provided to the script. The help utility also provides a short description of what each argument means. 

### 2.1. Preliminaries

- To run the code, we recommend **creating a virtual environment**. This can be achieved, for example, using `venv` as follows: 
```
python3 -m venv $environment_name
```
where `$environment_name` is the name of the environment. For example, if you want to name your environment as "env" then execute the command: `python3 -m venv env`. 

- Once the virtual environment is created, **activate the environment using**: 
```
source $environment_name/bin/activate
```

- Next, **install the required packages** using the `requirements.txt` provided as follows: 
```
python -m pip install -r requirements.txt
```

### 2.2. Create training data for the entity ranking model

You can use the python script called [`make_train_data.py`](https://github.com/shubham526/CIKM-2022-EAL/blob/main/make_train_data.py) to create training data for the entity ranking model. This script can create training data for either a pairwise or a pointwise ranking model. The data is saved in JSON-L format (each line in the file is a JSON-encoded string) in the directory provided with the `--save` option. The name of the file corresponds to the type of data. For example, pairwise training data would be saved as `train.pairwise.jsonl`.

### 2.3. Create test/dev data for the entity ranking model

Analogously, you can also create test/dev data for the entity ranking model using the script [`make_dev_or_test_data.py`](https://github.com/shubham526/CIKM-2022-EAL/blob/main/make_dev_or_test_data.py). As above, this script saves the data in JSON-L format. Note that the `--save` option here expects the *full path to the output file* and not just the output directory. For example, if you want to save the test data as `test.jsonl` in the directory `/foo/save/`, then you need to provide `/foo/save/test.jsonl` to the `--save` option. 

### 2.4. Create a TSV file of "queries"

In this work, we treat the context provided with the entity aspect linking dataset as a "query". 

To create a TSV file of `$QueryId\t$QueryText` mappings, use the script [`make_queries_file.py`](https://github.com/shubham526/CIKM-2022-EAL/blob/main/make_queries_file.py). 

### 2.5. Create a ground truth file for the entity ranking model

In this work, we derive a "ground truth" of entities from the entity aspect linking dataset to train our entity ranking model (for details, see paper). 

To create this entity ground truth, use the script [`make_qrel_file.py`](https://github.com/shubham526/CIKM-2022-EAL/blob/main/make_qrel_file.py). The ground truth is saved in standard TREC format which is compatible with [`trec_eval`](https://github.com/usnistgov/trec_eval). 

### 2.6. Train BERT for entity ranking using data created above

To train BERT for entity ranking, the code is available [here](https://github.com/shubham526/SIGIR2022-BERT-ER/tree/main/python/bert_ranking).

## 3. Mapping from CAR EntityIds to Wikipedia2Vec/E-BERT embeddings

The entity ranking method `Relatedness` described under RQ3 in Section 5 of the paper ranks entities using the cosine similarity of entity embeddings. The entityIds in the entity aspect linking dataset from Ramsdell et al. are in the format of entityIds from TREC Complex Answer Retrieval (i.e., of the form `enwiki:`). For ease of reproducibility and use, we map the CAR entityIds (found in paragraphs from the `paragraphCorpus` of the TREC CAR dataset) to the Wikipedia2Vec and E-BERT embeddings. We provide this mapping in JSON format for download above. Alternatively, you may also create these files yourself (see instructions below). 

### 3.1. Creating JSON file of mappings from CAR EntityIds to Wikipedia2Vec/E-BERT embeddings

We provide two scripts for this purpose: 
- [`car_make_ebert_embedding_file.py`](https://github.com/shubham526/CIKM-2022-EAL/blob/main/car_make_ebert_embedding_file.py)
- [`car_make_wiki2vec_embedding_file.py`](https://github.com/shubham526/CIKM-2022-EAL/blob/main/car_make_wiki2vec_embedding_file.py)

For usage instructions, run the scripts with `--help`. 

**Wikipedia2Vec embedding data.** We use the Wiki2Vec embeddings with graph component provided by [`Gerritse et al., 2020`](https://github.com/informagi/GEEER).

**E-BERT embedding data.** We use the pre-trained E-BERT embedding models provided by the authors [here](https://github.com/NPoe/ebert).

**Note.** We could not map several TREC CAR entityIds to Wikipedia2Vec/E-BERT embeddings. The code above produces a file called `unknown_car_entities.txt` that lists all such entities. We could not map approximately 30% of CAR entities to E-BERT embeddings and 5% of CAR entities to Wikipedia2Vec embeddings. 


## 4. Train the baseline entity aspect linking models and the entity ranking models

For ease of reproducibility, we use the easy-to-use library called **OpenMatch** [[Code](https://github.com/thunlp/OpenMatch)] [[Paper](https://dl.acm.org/doi/abs/10.1145/3404835.3462789)] to train the neural baselines for entity aspect linking (BERT, KNRM, Conv-KNRM in Table 1), as well as the entity ranking models `BERT-PRFPsg` and `BERT-LeadText`. The train/test/dev data can be downloaded above. Alternatively, you may create the data yourself using the code provided in this repository by following the instructions above. 

**Details of training.**  We use the **`bert-base-uncased`** version of BERT. We use the **`pairwise margin ranking loss`** to fine-tune our model using the **`Adam optimizer`**, **`learning rate = 2e-5`**, and **`batch size = 8`**. 

The trained models are available for download through the links above. 

## 5. Learning-To-Rank 

For ease of reproducibility, we use the easy-to-use library called **RankLips**. RankLips takes several "run" files (in TREC format) as features and trains a list-wise Learning-To-Rank model (Coordinate Ascent) optimized for Mean Average Precision. For details, [read the documentation](https://www.cs.unh.edu/~dietz/rank-lips/).

**Details of RankLips.** We use RankLips with the following configuration: 
- `mini-batch-size = 6000`
- `convergence-threshold = 0.001` 
- `restarts = 10`
- `threads = 20`
- `folds = 5` (We train with 5-fold cross-validation by setting the `--train-cv` flag).

The trained models and run files are available for download through the links above. 

## Acknowledgement
This material is based upon work supported by the Dissertation Year Fellowship awarded to Shubham Chatterjee by the University of New Hampshire, Durham, USA. Any opinions, findings, and conclusions or recommendations expressed in this material are those of the author(s) and do not necessarily reflect the views of the University of New Hampshire.

## Cite 
```
@inproceedings{chatterjee2022predicting,
  author = {Chatterjee, Shubham and Dietz, Laura},
  title = {Predicting Guiding Entities for Entity Aspect Linking},
  year = {2022},
  publisher = {Association for Computing Machinery},
  address = {New York, NY, USA},
  url = {https://doi.org/10.1145/3511808.3557671},
  doi = {10.1145/3511808.3557671},
  booktitle = {Proceedings of the 31st ACM International Conference on Information and Knowledge Management},
  numpages = {5},
  location = {Atlanta, Georgia, USA},
  series = {CIKM '22}
}
```

## Contact
If you have any questions, please contact Shubham Chatterjee at <shubham.chatterjee@unh.edu> or <shubham.chatterjee94@gmail.com>.  








