# HBN Dataset

Use `download-HBN.py` to download the HBN dataset from the AWS S3 bucket. Phenotypic data are downloaded. EEG Readme. EEg channel location file. Merging phenotypic data. Only keep the phenotypic information of the subjects that have EEG data.

Dependencies
conda install boto3
conda install botocore


Use `convert-to-BIDS-HBN.py` to convert the dataset to BIDS structure.

