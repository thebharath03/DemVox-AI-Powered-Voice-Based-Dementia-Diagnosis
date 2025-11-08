# DemVox-AI-Powered-Voice-Based-Dementia-Diagnosis
AI-powered voice analysis using LLMs for early, non-invasive Dementia diagnosis and classification. The project compares BERT variants and fine-tuning methods (LoRA) for subject-level classification and integrates results into a chatbot.

Dem Vox: AI-Powered Dementia Diagnosis 🧠
This project, titled "Dem Vox: AI-Powered Dementia Diagnosis" , focuses on developing an AI-powered system for the early, non-invasive diagnosis and severity classification of neuro-degenerative diseases like Dementia. Neuro-degenerative diseases present growing public health concerns due to aging populations. Speech analysis using Large Language Models (LLMs) has emerged as a promising, cost-effective, and scalable tool for detecting cognitive decline.



💡 Problem Statement
Current diagnostic practices (MRI, PET scans, clinical interviews) are often expensive, invasive, and inaccessible for mass screening. There is a critical need for an automated, voice-based method for severity classification. Early, non-invasive diagnosis is vital for initiating treatments that can slow cognitive decline.




🎯 Objectives
To classify Dementia and Healthy people using voice-based data.

To use LLMs for both feature extraction and classification.

To explore and understand different fine-tuning methods, one for each LLM used.

🛠 Methodology
The project followed a structured approach:


Dataset Collection & Preprocessing: This involved extracting only what the participant said and removing time stamps.


Choosing Approach: This step required selecting between sentence-wise and subject-wise processing.


Model Selection: Various BERT-based uncased, PubMedBERT, BioClinicalBERT, and DeBERTa models were considered.


Fine-tuning the LLMs: Techniques utilized included LoRA, full fine-tuning, and data augmentation.


Model Integration with Chatbot: The final model is integrated where the user speaks into a webpage and gets the result, with a chatbot optional for conversation.

🤖 Model Variants and Fine-tuning Methods
The project experimented with several LLM variants and fine-tuning techniques:


DeBERTa-v3-base was used with full fine-tuning (end-to-end parameter update). An augmented version of this model, using synonym replacement, was also tested with standard fine-tuning.


BioClinicalBERT, trained on biomedical clinical notes (MIMIC-III dataset) , was fine-tuned using LORA (Low-Rank Adaptation).


PubMedBERT, which has a domain-specific vocabulary from the PubMed corpus , was fine-tuned using layer-wise learning rates.


Standard BERT-base-uncased, a general-purpose model , was fine-tuned using the standard Huggingface Trainer.

🏆 Results: Subject-Level Model Performance
The best overall performance in subject-level classification was achieved by the DeBERTa-v3-Base model with simple fine-tuning (no augmentation). This configuration resulted in an Accuracy of 0.8108 and an AUC-ROC of 0.8957. The BERT-base-uncased model achieved an Accuracy of 0.8072 , while the BioClinicalBERT (LORA Fine-tuning) achieved an Accuracy of 0.7971.
