# Rick-LLM: Fine-Tuning Llama 3.1 8B for Rick Sanchez’s Speech Patterns
## Overview
Rick-LLM is a fine-tuned version of the Llama 3.1 8B large language model, adapted to mimic the unique speech patterns and style of Rick Sanchez from Rick and Morty. Using a custom dataset of transcripts sourced from ShareGPT and Rick and Morty episodes, this project applies LoRA (Low-Rank Adaptation) to efficiently fine-tune the model for character-specific conversational AI.

## Features
- Character-specific language generation replicating Rick Sanchez’s distinct tone and mannerisms.
- Efficient fine-tuning using LoRA to reduce computational resource requirements.
- Optimized training on Lambda Labs GPUs with mixed precision for faster performance.
- Local deployment via Ollama for interactive, low-latency conversations.

## Tech Stack
- Model: Llama 3.1 8B
- Fine-tuning: LoRA, PyTorch
- Hardware: Lambda Labs GPUs
- Deployment: Ollama
- Programming Language: Python
- NLP Tools: Hugging Face Transformers, Tokenizers

## Getting Started
### Prerequisites
- Python 3.8+
- Access to Lambda Labs GPU or equivalent
- Ollama installed for local deployment
- Git

## Installation
1. Clone the repository:
```
git clone https://github.com/yourusername/rick-llm.git  
cd rick-llm
```
2. Install dependencies:
```
pip install -r requirements.txt
```
3. Dataset Preparation
Prepare the dataset of Rick and Morty transcripts by running the data preprocessing script
```
python preprocess_data.py --input data/raw_transcripts.json --output data/processed_dataset.json  
```
4. Fine-Tuning
Run the fine-tuning script with LoRA enabled:
```
python fine_tune.py --config configs/lora_config.yaml  
```
5. Deployment
Deploy the fine-tuned model locally using Ollama:
```
ollama run rick-llm:latest  
```
6. Usage: Interact with the model through the Ollama interface or via API endpoints provided in the repo.

7. Evaluation: Evaluation metrics and sample outputs are provided in the evaluation folder, showcasing the model’s ability to mimic Rick Sanchez’s speech patterns.


