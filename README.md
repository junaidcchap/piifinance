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
  - name: combined_train
    num_bytes: 106182787
    num_examples: 50344
  - name: combined_test
    num_bytes: 11780669
    num_examples: 5596
  download_size: 99601540
  dataset_size: 235926912
configs:
- config_name: default
  data_files:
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
  - split: combined_train
    path: data/combined_train-*
  - split: combined_test
    path: data/combined_test-*
---
