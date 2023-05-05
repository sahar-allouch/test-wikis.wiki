# HBN Dataset

Use `download-HBN.py` to download the HBN dataset from the AWS S3 bucket. Phenotypic data are downloaded. EEG Readme. EEG channel location file. Merging phenotypic data. keep only the phenotypic information of the subjects that have EEG data.


Use `convert-to-BIDS-HBN.py` to convert the dataset to BIDS structure.


### Python version: 3.10.10


## Python packages to download
RUN THE FOLLOWING COMMANDS IN THE CMD


### MNE-PYTHON
conda install --channel=conda-forge --name=base mamba\
mamba create --override-channels --channel=conda-forge --name=mne mne

(usually mne python recommend to create an env specific for mne when downloading it)

conda activate mne\
conda install --channel conda-forge --no-deps mne-bids

### BOTO3
conda install boto3

### PYBV (required for conversion into BrainVision format in write_raw_bids) 
conda install -c\
conda-forge pybv


### BOTOCORE
conda install botocore


# MIPDB
Same as HBN (download from amazon S3 bucket)\
Same python packages are required
