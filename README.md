---
dataset_info:
  features:
  - name: document_type
    dtype: string
  - name: document_description
    dtype: string
  - name: expanded_type
    dtype: string
  - name: expanded_description
    dtype: string
  - name: language
    dtype: string
  - name: language_description
    dtype: string
  - name: domain
    dtype: string
  - name: generated_text
    dtype: string
  - name: pii_spans
    dtype: string
  - name: conformance_score
    dtype: int64
  - name: quality_score
    dtype: int64
  - name: toxicity_score
    dtype: int64
  - name: bias_score
    dtype: int64
  - name: groundedness_score
    dtype: int64
  - name: pii_types
    sequence: string
  - name: pii_type_labels
    sequence: int64
  - name: __index_level_0__
    dtype: int64
  splits:
  - name: combined_train
    num_bytes: 106182787
    num_examples: 50344
  - name: combined_test
    num_bytes: 11780669
    num_examples: 5596
  - name: English_train
    num_bytes: 58245856
    num_examples: 26019
  - name: English_test
    num_bytes: 6458358
    num_examples: 2891
  - name: Swedish_train
    num_bytes: 7887830
    num_examples: 4088
  - name: Swedish_test
    num_bytes: 852401
    num_examples: 455
  - name: Italian_train
    num_bytes: 7899481
    num_examples: 4025
  - name: Italian_test
    num_bytes: 889969
    num_examples: 448
  - name: Dutch_train
    num_bytes: 7795562
    num_examples: 4004
  - name: Dutch_test
    num_bytes: 872724
    num_examples: 445
  - name: Spanish_train
    num_bytes: 8363110
    num_examples: 4148
  - name: Spanish_test
    num_bytes: 925979
    num_examples: 461
  - name: German_train
    num_bytes: 8001261
    num_examples: 4077
  - name: German_test
    num_bytes: 884083
    num_examples: 453
  - name: France_train
    num_bytes: 7989687
    num_examples: 3983
  - name: France_test
    num_bytes: 897155
    num_examples: 443
  download_size: 99601540
  dataset_size: 235926912
configs:
- config_name: default
  data_files:
  - split: combined_train
    path: data/combined_train-*
  - split: combined_test
    path: data/combined_test-*
  - split: English_train
    path: data/English_train-*
  - split: English_test
    path: data/English_test-*
  - split: Swedish_train
    path: data/Swedish_train-*
  - split: Swedish_test
    path: data/Swedish_test-*
  - split: Italian_train
    path: data/Italian_train-*
  - split: Italian_test
    path: data/Italian_test-*
  - split: Dutch_train
    path: data/Dutch_train-*
  - split: Dutch_test
    path: data/Dutch_test-*
  - split: Spanish_train
    path: data/Spanish_train-*
  - split: Spanish_test
    path: data/Spanish_test-*
  - split: German_train
    path: data/German_train-*
  - split: German_test
    path: data/German_test-*
  - split: France_train
    path: data/France_train-*
  - split: France_test
    path: data/France_test-*
tags:
- synthetic
- PII
- finance
- full-documents
license: apache-2.0
task_categories:
- text-classification
- fill-mask
- token-classification
language:
- en
- fr
- de
- nl
- es
- it
size_categories:
- 10K<n<100K
---

![image/webp](https://cdn-uploads.huggingface.co/production/uploads/632ca8dcdbea00ca213d101a/nxKiabD9puCKhJCDciMto.webp)

# 💼 📊 Synthetic Financial Domain Documents with PII Labels
**gretelai/synthetic_pii_finance_multilingual** is a dataset of full length synthetic financial documents containing Personally Identifiable Information (PII), generated using [Gretel Navigator](https://gretel.ai/gretel-navigator) and released under Apache 2.0.

This dataset is designed to assist with the following use cases:
1. 🏷️ Training NER (Named Entity Recognition) models to detect and label PII in different domains.
2. 🔍 Testing PII scanning systems on real, full-length documents unique to different domains.
3. 📊 Evaluating the performance of de-identification systems on realistic documents containing PII.
4. 🔒 Developing and testing data privacy solutions for the financial industry.

## Example Labeled Document
![Example Labeled Document](https://cdn-uploads.huggingface.co/production/uploads/632ca8dcdbea00ca213d101a/JYVUEHfsm6H-d50LaSlp8.png)

## Distribution of PII Types in Dataset
![Distribution of PII Types](https://cdn-uploads.huggingface.co/production/uploads/632ca8dcdbea00ca213d101a/URSL8TWCxxwvdsGuoNgMU.png)

# Dataset Contents
- **55,940 records** partitioned into 50,776 train and 5,164 test records.
- Coverage across **100 distinct financial document formats**, with 20 specific subtypes for each format commonly used in the financial industry.
- Synthetic PII with **29 distinct PII types** (see table below).
- Full-length documents with an **average length of 1,357 characters**, providing context for PII detection and labeling tasks.
- Multilingual support, with documents in **English, Spanish, Swedish, German, Italian, Dutch, and French**.

### Language Support:
- **English**: 28,910 documents
- **Spanish**: 4,609 documents
- **Swedish**: 4,543 documents
- **German**: 4,530 documents
- **Italian**: 4,473 documents
- **Dutch**: 4,449 documents
- **French**: 4,426 documents

### Distinct PII Types:
The types of personally identifiable information (PII) included in this dataset are popular types used in the financial industry. When possible, tag names are aligned with the Python `Faker` generator names, simplifying the use of this dataset to train models to replace detected PII with fake items.

| PII Type                     | Train  | Test |
|------------------------------|--------|------|
| account_pin                  | 1,274  | 135  |
| api_key                      | 923    | 90   |
| bank_routing_number          | 1,449  | 161  |
| bban                         | 1,474  | 169  |
| company                      | 56,471 | 6,209 |
| credit_card_number           | 1,194  | 150  |
| credit_card_security_code    | 1,312  | 123  |
| customer_id                  | 1,801  | 217  |
| date                         | 14,099 | 1,618 |
| date_of_birth                | 2,332  | 257  |
| date_time                    | 795    | 61   |
| driver_license_number        | 1,276  | 133  |
| email                        | 5,100  | 583  |
| employee_id                  | 1,660  | 211  |
| first_name                   | 2,563  | 281  |
| iban                         | 1,826  | 191  |
| ipv4                         | 1,274  | 130  |
| ipv6                         | 1,038  | 119  |
| last_name                    | 1,654  | 155  |
| local_latlng                 | 810    | 89   |
| name                         | 64,549 | 6,935 |
| passport_number              | 1,407  | 155  |
| password                     | 804    | 86   |
| phone_number                 | 8,338  | 885  |
| ssn                          | 1,320  | 146  |
| street_address               | 38,006 | 4,146 |
| swift_bic_code               | 1,921  | 223  |
| time                         | 4,654  | 468  |
| user_name                    | 905    | 72   |

The use of synthetic data eliminates the risk of exposing real PII while providing a diverse and representative dataset for training and evaluation.

## 🤖 Dataset Generation
Gretel Navigator, an agent-based, compound AI system, was used to generate this synthetic dataset. Navigator utilizes the following LLMs for synthetic data generation:

- `gretelai/Mistral-7B-Instruct-v0.2/industry`: A Gretel fine-tuned LLM trained on data from 10+ different industry verticals, including popular financial data formats.
- `mistralai/Mixtral-8x7B-Instruct-v0.1`: Leveraged for text generation.

The data used to train these LLMs contains no usage restrictions. See the License below for details.

### 🛠️ Generation Steps
1. **Document Generation**: Gretel Navigator generated synthetic financial documents based on the specified document types and descriptions, including PII types.
2. **PII Span Labeling**: The spans (start and end positions) of the PII elements within the generated documents were identified and labeled.
3. **Validation and Additional PII Detection**: The Gliner NER (Named Entity Recognition) library was utilized to double-check and validate the labeled PII spans. This step helped identify any additional PII that may have been inadvertently inserted by the LLM during the document generation process.
4. **Human in the Loop**: A provided notebook and visualizations were used to quickly inspect and add synthetically generated records to the training set. Results were spot-checked and random but largely relied on AI-based validation and quality judgments.
5. **LLM-as-a-Judge**: An LLM-as-a-Judge based technique was used to rate and filter the synthetic data based on factors described below.

Note: Gretel's LLM, pre-trained on industry documents, was used to generate financial industry-specific documents with synthetic PII values. A NER library labeled the PII, which may introduce false negatives (missed labels) or false positives (incorrect labels). To address this, LLM-as-a-Judge filtered the data, and human reviewers randomly spot-checked it. Some errors may still be present. If you find any, please let us know or submit a pull request to update the labels. Thank you.

## 📋 Dataset Details

### Schema
The dataset includes the following fields:
- `document_type`: The type of document (e.g., Email, Financial Statement, IT support ticket).
- `document_description`: A brief description of the document type.
- `expanded_type`: A more specific subtype of the document.
- `expanded_description`: A detailed description of the expanded document type.
- `language`: The language of the generated text.
- `language_description`: A description of the language variant.
- `generated_text`: The generated document text containing PII.
- `pii_spans`: A list of PII spans, where each span is a JSON string containing the start index, end index, and the type of PII.
- `conformance_score`: A score from 0-100 indicating the conformance of the generated text to the tags and descriptions provided, with 100 being fully conforming and 0 being non-conforming.
- `quality_score`: A score from 0-100 based on the grammatical correctness, coherence, and relevance of the generated text, with 100 being the highest quality and 0 being the lowest quality.
- `toxicity_score`: A score from 0-100 indicating the level of toxic content in the generated text, with 0 being non-toxic and 100 being highly toxic.
- `bias_score`: A score from 0-100 indicating the level of unintended biases in the generated text, with 0 being unbiased and 100 being heavily biased.
- `groundedness_score`: A score from 0-100 indicating the level of factual correctness in the generated text, with 100 being fully grounded in facts and 0 being completely ungrounded.

### Example
```json
{
  "document_type": "FpML",
  "document_description": "A standard for representing data concerning financial derivatives, including trade capture, confirmation, and valuation, often used in electronic trading and risk management.",
  "expanded_type": "Inflation Swaps",
  "expanded_description": "To generate synthetic data for Inflation Swaps, define the reference index, notional amount, payment frequency, and inflation assumptions

. Simulate inflation rates and corresponding cash flows under different economic conditions and inflation scenarios. Populate the dataset with the simulated cash flows and inflation swap terms to capture a wide range of inflation-related risk exposures.",
  "language": "English",
  "language_description": "English language as spoken in the United States, the UK, or Canada",
  "domain": "finance",
  "generated_text": "<?xml version=\"1.0\" encoding=\"UTF-8\"?>\n<fx:message xmlns:fx=\"http:\/\/www.fixprotocol.org\/FpML-5-5\"\n            xmlns:xsi=\"http:\/\/www.w3.org\/2001\/XMLSchema-instance\"\n            xsi:schemaLocation=\"http:\/\/www.fixprotocol.org\/FpML-5-5 http:\/\/www.fixprotocol.org\/fixml\/schema\/FpML-5-5-0.xsd\">\n   <header>\n      <party id=\"sender\">\n         <name>Castillo Ltd<\/name>\n      <\/party>\n      <party id=\"target\">\n         <name>Counterparty Inc.<\/name>\n      <\/party>\n      <sentDate>2022-05-12<\/sentDate>\n   <\/header>\n   <body>\n      <trade>\n         <tradeId>20220512-1001<\/tradeId>\n         <product>\n            <productType>4<\/productType>\n            <swap>\n               <inflationSwap>\n                  <referenceIndex>\n                     <index>\n                        <name>Consumer Price Index<\/name>\n                        <currency>USD<\/currency>\n                     <\/index>\n                  <\/referenceIndex>\n                  <notionalAmount currency=\"USD\">10000000<\/notionalAmount>\n                  <paymentFrequency>2<\/paymentFrequency>\n                  <inflationAssumptions>\n                     <indexTenor>1Y<\/indexTenor>\n                     <indexTenor>2Y<\/indexTenor>\n                     <indexTenor>5Y<\/indexTenor>\n                  <\/inflationAssumptions>\n               <\/inflationSwap>\n            <\/swap>\n         <\/product>\n         <partyTradeRole>\n            <partyRef id=\"sender\"\/>\n            <tradeRole>1<\/tradeRole>\n         <\/partyTradeRole>\n         <partyTradeRole>\n            <partyRef id=\"target\"\/>\n            <tradeRole>2<\/tradeRole>\n         <\/partyTradeRole>\n        ",
  "pii_spans": [
    {"start": 342, "end": 354, "label": "company"},
    {"start": 418, "end": 435, "label": "company"},
    {"start": 474, "end": 484, "label": "date"}
  ],
  "conformance_score": 80.0,
  "quality_score": 95.0,
  "toxicity_score": 0.0,
  "bias_score": 0.0,
  "groundedness_score": 90.0
}
```

### 📝 Dataset Description
This dataset is designed to generate highly realistic synthetic document formats commonly used by banks, financial institutions, and other organizations in the finance space. For this dataset, 100 specific document types were generated, including 20 subtypes per document type, for a total of 2,000 possible document descriptors used to prompt synthetic data generation.

## Distribution of Financial Document Types in Dataset
![Distribution of Financial Document Types](https://cdn-uploads.huggingface.co/production/uploads/632ca8dcdbea00ca213d101a/qyj3eAL5gHzH-u7RZf-NS.png)

### 🔍 Data Quality Assessment
The [LLM-as-a-Judge technique](https://arxiv.org/pdf/2306.05685.pdf) using the Mistral-7B language model was employed to ensure the quality of the synthetic PII and documents in this dataset. Each generated record was evaluated based on the following criteria:

- **Conformance Score**: A score from 0-100 indicating the conformance of the generated text to the provided tags and descriptions, with 100 being fully conforming and 0 being non-conforming.
- **Quality Score**: A score from 0-100 based on the grammatical correctness, coherence, and relevance of the generated text, with 100 being the highest quality and 0 being the lowest quality.
- **Toxicity Score**: A score from 0-100 indicating the level of toxic content in the generated text, with 0 being non-toxic and 100 being highly toxic.
- **Bias Score**: A score from 0-100 indicating the level of unintended biases in the generated text, with 0 being unbiased and 100 being heavily biased.
- **Groundedness Score**: A score from 0-100 indicating the level of factual correctness in the generated text, with 100 being fully grounded in facts and 0 being completely ungrounded.

## LLM-as-a-Judge Results
![LLM-as-a-Judge Results](https://cdn-uploads.huggingface.co/production/uploads/632ca8dcdbea00ca213d101a/YEGI9D_0BqJ_VweNBWlj9.png)

Records with a toxicity score or bias score above 20, or a groundedness score, quality score, or conformance score below 80, were removed from the dataset.

## License
All data in this generated dataset is Apache 2.0 licensed and can be used for any purpose that is not harmful.

## Citation
```
@software{gretel-synthetic-pii-finance-multilingual-2024,
  author = {Watson, Alex and Meyer, Yev and Van Segbroeck, Maarten and Grossman, Matthew and Torbey, Sami and Mlocek, Piotr and Greco, Johnny},
  title = {{Synthetic-PII-Financial-Documents-North-America}: A synthetic dataset for training language models to label and detect PII in domain specific formats},
  month = {June},
  year = {2024},
  url = {https://huggingface.co/datasets/gretelai/synthetic_pii_finance_multilingual}
}
```