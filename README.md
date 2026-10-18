# abstract
Recent advances in Large Language Models (LLMs)
have introduced new opportunities for protein function prediction
by integrating semantic reasoning beyond conventional sequence
based inference. However, current approaches remain largely
classification based and overlook structural and semantic protein
information. To address this, we propose GEMAProt, a text enhanced LLM framework that performs instruction based semantic
augmentation to align multimodal protein representations. These
aligned embeddings are fused through a lightweight projection
mechanism and conditioned into a protein adapted LLaMA
decoder using instruction driven soft token prompts, allowing the
generation of descriptive protein functions. As a result, GEMAProt
captures relationships between multimodal protein features and
functional semantics, improving its overall protein function
generation capability. In the SwissProt benchmark with natural
language protein oriented instruction templates, GEMAProt
improves the ROUGE-L score by 14.7. These findings validate the
effectiveness of text enhanced multimodal representation fusion
and underscore the potential of GEMAProt for detailed and
biologically coherent protein function generation.
	
![Model](model3.png)
# Data Processing
You should download the origin ProteinMPNN, xTrimoPGLM and llama-molinst-protein-7b model before process data.
```python
python preprocess_data.py
```
# Model Training
```python
python train.py
```
# Evaluate
```python
python eval.py
```
