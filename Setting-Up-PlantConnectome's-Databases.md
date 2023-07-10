# How to Set Up PlantConnectome's Databases

This page outlines the files and the steps required to set up a working instance of PlantConnectome.  Do make the necessary adjustments to the files inside the `data_generation` folder as instructed on this page!

## Files Inside `data_generation`

All Python script files inside `data_generation` are solely for use in generating the databases that PlantConnectome uses to find perform search queries (which are all present in the `dbs` directory of the application).  None of the files inside `data_generation` are called by `app.py` (i.e., the application's entry point) nor any other helper files in the application.

Each file inside `data_generation` serve a unique purpose - each of which are crucial for setting the said databases:

1.  `GPT_surfer_by_journal.py`
    This file utilizes Entrez - the [NCBI's primary search and text retrieval function](https://support.nlm.nih.gov/knowledgebase/article/KA-03537/en-us) - to find research paper abstracts to be analyzed at a later point using GPT.  Once the abstract in question has been retrieved, OpenAI's Python API is then used to extract functional information from the abstract using the `prompt` variable; the Da-Vinci model was used to perform the aforementioned.

    A pickled file `abstracts` is generated in the end that will subsequently be used to generate `allDic2` in the `dbs` folder.