# Detection of LLM-generated text in scienific publications

This is a research project to study the generalisability of encoder-based detection methods for LLM-generated text in scientific publications across academic domains. The image below provides an overview of the research design.

![Experiment overview](files/experiment_setup_vertical.png).

The repo consists of a series of notebooks to perform tasks from raw data retrieval to encoder finetuning and inference. The notebooks on general data collection and processing are in a single directory, numbered by the logical order. Between steps 5 and 6, synthetic data have been generated with calls to LLM APIs, which are stored in a separate directory: There are three different generation tasks depending on the context provided to the LLM (title only; title and abstract; title, abstract, and first sentence(s)), and six different LLMs have been used -- each combination is run in its own notebook. The final notebook for encoder finetuning and inference is placed in a separate directory, as it is designed to run on Kaggle.

The data directory is not online. Instead, the dataset collection for the completion task (i.e. tile, abstract, and first sentence(s) as generation context) is made public [on kaggle](https://www.kaggle.com/datasets/rusenyasar/detection-completion/data).

The manuscript discussing some background and an analysis of inference results is included [under the files directory](files/detection_llm_science_paper.pdf).
