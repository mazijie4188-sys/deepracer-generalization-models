# DeepRacer Generalization Models

Pretrained general and track-specific policies for frozen-policy evaluation in AWS DeepRacer simulation.

This repository provides model weights and loading metadata associated with **Track-Primitive Recombination and Performance-Gated Curriculum Learning for Zero-Shot Generalization and Track-Specific Transfer in Autonomous Racing**.

## Available Models

The model package contains one general policy and seven track-specific specialist policies.

| Model directory | Policy |
| --- | --- |
| `general_policy` | General policy for evaluation on unseen complete track layouts |
| `specialist_2018` | Specialist policy for re:Invent 2018 |
| `specialist_2019` | Specialist policy for Smile Speedway |
| `specialist_2020` | Specialist policy for American Hills Speedway |
| `specialist_2021` | Specialist policy for European Seaside Circuit |
| `specialist_2022` | Specialist policy for RL Speedway |
| `specialist_2023` | Specialist policy for Fumiaki Loop |
| `specialist_2024` | Specialist policy for Vivalas Speedway |

## Download

The model files are included directly in this repository. On the anonymous repository page, use the **ZIP** download button. On GitHub, select **Code > Download ZIP**.

After extracting the archive, open the top-level folder containing **README.txt**, **general_policy**, and **specialist_2018** through **specialist_2024**. Follow **README.txt** for model-loading and frozen-policy evaluation instructions.

The same model files and instructions are also provided with the manuscript as **Supplementary_Models.zip**.

## Package Structure

```text
Model package root/
├── README.txt
├── general_policy/
│   └── model/
├── specialist_2018/
│   └── model/
├── specialist_2019/
│   └── model/
├── specialist_2020/
│   └── model/
├── specialist_2021/
│   └── model/
├── specialist_2022/
│   └── model/
├── specialist_2023/
│   └── model/
└── specialist_2024/
    └── model/
```

Each model directory includes the checkpoint files, checkpoint-selection information, and model metadata required for loading the policy.

## Evaluation

The models are intended for evaluation using a locally deployed **deepracer-for-cloud** environment with **MinIO** object storage.

After downloading and extracting the package, follow **README.txt** inside the archive to upload a model to MinIO, configure the evaluation, and run the policy with frozen parameters.
