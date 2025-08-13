# geospatial_Gemma3-4B

**geospatial_Gemma3-4B** is a specialized version of the Gemma3 4B language model, fine-tuned for science, geospatial analysis, and astrophysics data tasks and questions. This repository contains code and resources for working with the model, which is available on Hugging Face for easy integration.

## Model Overview

- **Base Model:** Gemma3 4B
- **Purpose:** Enhanced for geospatial, scientific, and astrophysics queries
- **Parameter Size:** 4.3 Billion
- **Architecture:** Follows Gemma3 design with improved logical reasoning, longer context support (up to 128K tokens), and efficient attention mechanisms including Grouped-Query Attention (GQA) [[1](https://huggingface.co/docs/transformers/main/en/model_doc/gemma3)][2](https://entron.github.io/posts/Try-Gemma3-using-Hugging-Face-Part-1/))

## Features

- **Science and Geospatial Focus:** Tailored for scientific data interpretation, spatial questions, and astrophysics problems.
- **Instruction-Tuned:** Capable of understanding complex instructions related to scientific workflows.
- **Multimodal Potential:** Built on a Gemma3 architecture which supports text and code, enabling logic, symbolic reasoning, and code generation [[1](https://huggingface.co/docs/transformers/main/en/model_doc/gemma3)].

## Getting Started

You can use the model directly via Hugging Face:

```python
from transformers import AutoModelForCausalLM, AutoTokenizer

model_name = "Asaadzx/geospatial_Gemma3-4B"
tokenizer = AutoTokenizer.from_pretrained(model_name)
model = AutoModelForCausalLM.from_pretrained(model_name)

prompt = "Explain the relationship between star formation and galactic latitude."
inputs = tokenizer(prompt, return_tensors="pt")
outputs = model.generate(**inputs)
print(tokenizer.decode(outputs[0]))
```

## Applications

- Astrophysics data science
- Geospatial analysis (GIS, satellite imagery, spatial statistics)
- Scientific research automation
- Code generation for scientific workflows

## Model Details

- **Context Length:** Up to 128K tokens
- **Architecture:** 34 transformer blocks, GQA attention, sliding window self-attention layers
- **Training Data:** Focused on scientific, mathematical, and geospatial corpora [[1](https://huggingface.co/docs/transformers/main/en/model_doc/gemma3)][2](https://entron.github.io/posts/Try-Gemma3-using-Hugging-Face-Part-1/)]

## References

1. [Hugging Face Model Card: geospatial_Gemma3-4B](https://huggingface.co/Asaadzx/geospatial_Gemma3-4B)
2. [Gemma3 Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/gemma3)
3. [Gemma3 Technical Blog](https://entron.github.io/posts/Try-Gemma3-using-Hugging-Face-Part-1/)
4. [Google Gemma3-4B IT Base Model](https://huggingface.co/google/gemma-3-4b-it)

---

*For more information and usage examples, see the [Hugging Face model page](https://huggingface.co/Asaadzx/geospatial_Gemma3-4B).*
