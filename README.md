# IBM RAG and Agentic AI Professional Certificate - Course Materials

This GitHub repository contains the lab exercises, experiments, and assignments for the [IBM RAG and Agentic AI Professional Certificate](https://www.coursera.org/professional-certificates/ibm-rag-and-agentic-ai) course.

### Setting up your development environment

Set up a Python virtual environment

```  bash
pip3 install virtualenv
virtualenv my_env # create a virtual environment my_env
source my_env/bin/activate # activate my_env
```

Install the libraries

``` bash
# installing required libraries in my_env
pip install transformers==4.35.2 \
torch==2.1.1 \
gradio==5.9.0 \
langchain==0.3.12 \
langchain-community==0.3.12 \
langchain_ibm==0.3.5 \
ibm-watsonx-ai==1.1.16 \
pydantic==2.10.3
```

Install `ffmpeg`

``` bash
sudo apt update
sudo apt install ffmpeg -y
```

Download sample audio file

``` bash
python3 download_sample_audio.py
```

Run simple Speech2Text

``` bash
python3 simple_speech2text.py
```

Run Speech2Text app

``` bash
python3 speech2text_app.py
```

Run Simple LLM

``` bash
python3 simple_llm.py
```

Run Speech Analyzer

``` bash
python speech_analyzer.py
```
