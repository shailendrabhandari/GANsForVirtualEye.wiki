# Welcome to the **GANsForVirtualEye** Wiki

## Overview

[[GANsForVirtualEye](https://github.com/shailendrabhandari/GANsForVirtualEye)](https://github.com/shailendrabhandari/GANsForVirtualEye) is a Python package that implements Generative Adversarial Networks (GANs) for time series data generation. It offers flexible architecture options, allowing you to choose between Convolutional Neural Networks (CNN) and Long Short-Term Memory networks (LSTM) for both the generator and discriminator models.

[![Documentation Status](https://readthedocs.org/projects/gansforvirtualeye/badge/?version=latest)](https://gansforvirtualeye.readthedocs.io/en/latest/)
[![License: MIT](https://img.shields.io/badge/License-MIT-brightgreen)](https://github.com/shailendrabhandari/GANsForVirtualEye/blob/main/LICENSE)

---

## Table of Contents

- [[Introduction](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#introduction)](#introduction)
- [[Architecture](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#architecture)](#architecture)
- [[Installation Guide](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#installation-guide)](#installation-guide)
- [[Usage Instructions](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#usage-instructions)](#usage-instructions)
- [[Documentation](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#documentation)](#documentation)
- [[License](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#license)](#license)
- [[Contact](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#contact)](#contact)

---

## Introduction

**GANsForVirtualEye** provides a framework for generating synthetic time series data using GANs. It's particularly suited for sequences like velocity measurements and can be adapted for similar types of sequential numerical data. The package is modular and customizable, making it easy to adjust hyperparameters and swap out models to suit your specific needs.

---

## Architecture

![GAN Architecture](https://raw.githubusercontent.com/shailendrabhandari/GANsForVirtualEye/main/gan_package/results/Class_GAN_Arc.jpg)

The architecture allows you to mix and match generator and discriminator models:

- **Generator Models**:
  - **CNNGenerator**: Utilizes transpose convolutional layers to generate sequences from latent vectors.
  - **LSTMGenerator**: Uses LSTM layers to generate sequences over time.

- **Discriminator Models**:
  - **CNNDiscriminator**: Classifies sequences using convolutional layers.
  - **LSTMDiscriminator**: Processes sequences with LSTM layers for classification.

---

## Installation Guide

### Prerequisites

- Python 3.6 or higher
- `pip` package manager

### Steps

1. **Clone the Repository**

   ```bash
   git clone https://github.com/shailendrabhandari/GANsForVirtualEye.git
   cd GANsForVirtualEye
   ```

2. **Set Up a Virtual Environment (Recommended)**

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install Dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Install the Package**

   ```bash
   pip install .
   ```

---

## Usage Instructions

To use the package, run the `main.py` script with the desired parameters.

### Command-Line Arguments

- `--data_path`: Path to your data folder containing `.txt` files.
- `--save_path`: Directory where results and models will be saved.
- `--epochs`: Number of training epochs (default: 500).
- `--batch_size`: Batch size for training (default: 128).
- `--latent_dim`: Dimension of the latent space (default: 256).
- `--generator_model`: `'CNNGenerator'` or `'LSTMGenerator'`.
- `--discriminator_model`: `'CNNDiscriminator'` or `'LSTMDiscriminator'`.

### Example Command

```bash
python main.py \
--data_path '/path/to/your/data' \
--save_path './results' \
--generator_model 'CNNGenerator' \
--discriminator_model 'LSTMDiscriminator'
```

**Note:**

- Replace `'/path/to/your/data'` with the actual path to your data folder.
- The script will automatically use a GPU for training if one is available.

---

## Documentation

For detailed usage instructions and more information, please visit the [[official documentation](https://gansforvirtualeye.readthedocs.io/en/latest/)](https://gansforvirtualeye.readthedocs.io/en/latest/).

---

## License

This project is licensed under the [[MIT License](https://github.com/shailendrabhandari/GANsForVirtualEye/blob/main/LICENSE)](https://github.com/shailendrabhandari/GANsForVirtualEye/blob/main/LICENSE).

---

## Contact

For questions, suggestions, or feedback, please contact:

- **Shailendra Bhandari**
  - [[GitHub](https://github.com/shailendrabhandari)](https://github.com/shailendrabhandari)
  - [[Email](mailto:shailendra.bhandari@oslomet.no)](mailto:shailendra.bhandari@oslomet.no)

---

Thank you for using **GANsForVirtualEye**! Your contributions and feedback are greatly appreciated.

# Shortcuts

- [[Back to Read the Docs](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#documentation)](#documentation)
- [[Back to GitHub Repository](https://github.com/shailendrabhandari/GANsForVirtualEye)](https://github.com/shailendrabhandari/GANsForVirtualEye)

---

**Note:** This wiki is intended to provide a concise overview of the **GANsForVirtualEye** package, guiding you through the essential steps to get started. For more detailed information, please refer to the [[documentation](https://gansforvirtualeye.readthedocs.io/en/latest/)](https://gansforvirtualeye.readthedocs.io/en/latest/) or the [[GitHub repository](https://github.com/shailendrabhandari/GANsForVirtualEye)](https://github.com/shailendrabhandari/GANsForVirtualEye).