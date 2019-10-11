1. Create a new and empty directory on your workstation, and change into that directory. From inside of the empty directory clone the repository to your workstation:

`git clone https://github.com/KarchinLab/mhcnuggets`

2. Create file called `Dockerfile`, and contents of the file should be:
```
FROM python:3

RUN pip install numpy scipy scikit-learn pandas tensorflow keras

COPY mhcnuggets mhcnuggets

WORKDIR mhcnuggets

RUN python3 setup.py sdist bdist_wheel

RUN pip install dist/mhcnuggets-2.3.2.tar.gz

WORKDIR /mhcnuggets/mhcnuggets

CMD tail -f /dev/null
```
3. Run the following command from within the same directory as the `Dockerfile` to build the docker image:

`sudo docker build -t mhcnuggets_pipeline .`

4. Create a file called `docker-compose.yml`, with the following contents:
```
version: '3'
services: 
  mhcnuggets:
    image: mhcnuggets_pipeline
    container_name: mhcnuggets_pipeline
    
```

5. While still in the same directory that `docker-compose.yml` resides in, run the following command to start the docker container:

`sudo docker-compose up -d`

6. Copy the test_peptides.peps file into the same directory that your docker-compose.yml file is in. The test_peptides.peps file can be found here:
https://github.com/KarchinLab/mhcnuggets/blob/master/mhcnuggets/data/test/test_peptides.peps

7. Now you can run commands to execute the predict module within the docker container. Here is an example:

############ Predict Example 1 ############
```
sudo docker cp ./test_peptides.peps mhcnuggets_pipeline:/tmp/test_peptides.peps \
&& sudo docker exec -it mhcnuggets_pipeline \
python /usr/local/lib/python3.7/site-packages/mhcnuggets/src/predict.py \
-c 'I' -p '/tmp/test_peptides.peps' -a 'HLA-A02:01'
```
########################################

Let's go over each part of the command.

Part 1:
`sudo docker cp test_peptides.peps mhcnuggets_pipeline:/tmp/test_peptides.peps`

Part 1 Explanation: This copies your test_peptides.peps file from your local working directory to the docker container at the path /tmp/test_peptides.peps

Part 2:
`&& sudo docker exec -it mhcnuggets_pipeline`

Part 2 Explanation: This executes a command (Part 3) inside the docker container and outputs it to the terminal.

Part 3:
`python /usr/local/lib/python3.7/site-packages/mhcnuggets/src/predict.py -c 'I' -p '/tmp/test_peptides.peps' -a 'HLA-A02:01'`

Part 3 Explanation:
This is the command that Part 2 is executing inside the docker container. It is executing python, and running the predict.py module. There are arguments being passed as well. Full list of arguments for predict.py are:
```
[-h] [-m MODEL] -c CLASS [-s MODEL_WEIGHTS_PATH]
[-k PICKLE_PATH] -p PEPTIDES -a ALLELE [-e MASS_SPEC]
[-o OUTPUT] [-l IC50_THRESHOLD] [-x MAX_IC50]
[-q EMBED_PEPTIDES] [-B BINARY_PREDICTIONS] [-M BA_MODELS]
```
Here are additional examples with different arguments:

############ Predict Example 2 ############
```
sudo docker cp test_peptides.peps mhcnuggets_pipeline:/tmp/test_peptides.peps \
&& sudo docker exec -it mhcnuggets_pipeline \
python /usr/local/lib/python3.7/site-packages/mhcnuggets/src/predict.py \
-c 'I' -p '/tmp/test_peptides.peps' -a 'HLA-A02:01' -M true
```
############ Predict Example 3 ############
```
sudo docker cp test_peptides.peps mhcnuggets_pipeline:/tmp/test_peptides.peps \
&& sudo docker exec -it mhcnuggets_pipeline \
python /usr/local/lib/python3.7/site-packages/mhcnuggets/src/predict.py \
-c 'II' -p '/tmp/test_peptides.peps' -a 'HLA-DRB101:01'
```
############ Predict Example 4 ############
```
sudo docker cp test_peptides.peps mhcnuggets_pipeline:/tmp/test_peptides.peps \
&& sudo docker exec -it mhcnuggets_pipeline \
python /usr/local/lib/python3.7/site-packages/mhcnuggets/src/predict.py \
-c 'I' -p '/tmp/test_peptides.peps' -a 'HLA-A02:60'
```
############ Predict Example 5 - Using own model ############
```
sudo docker cp test_peptides.peps mhcnuggets_pipeline:/tmp/test_peptides.peps \
&& sudo docker cp './HLA-A01:01_test_model.h5' mhcnuggets_pipeline:'/tmp/HLA-A01:01_test_model.h5' \
&& sudo docker exec -it mhcnuggets_pipeline \
python /usr/local/lib/python3.7/site-packages/mhcnuggets/src/predict.py \
-c 'I' -p '/tmp/test_peptides.peps' -a 'HLA-A02:60' -s '/tmp/HLA-A01:01_test_model.h5'
```
#######################################################