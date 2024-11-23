# Welcome to the **GANsForVirtualEye** Wiki!

**GANsForVirtualEye** is a Python package that implements Generative Adversarial Networks (GANs) for time series data generation. It offers flexible architecture options, allowing you to choose between Convolutional Neural Networks (CNN) and Long Short-Term Memory networks (LSTM) for both the generator and discriminator models.

---

## Contents

- [[Introduction](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#introduction)](#introduction)
- [[Installation Guide](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#installation-guide)](#installation-guide)
- [[Usage Instructions](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#usage-instructions)](#usage-instructions)
- [[Architecture Overview](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#architecture-overview)](#architecture-overview)
- [[Documentation](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#documentation)](#documentation)
- [[Frequently Asked Questions](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#frequently-asked-questions)](#frequently-asked-questions)
- [[Contributing](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#contributing)](#contributing)
- [[License](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#license)](#license)
- [[Contact](https://chatgpt.com/c/6741f4e2-2f14-8002-9178-389145d88550#contact)](#contact)

---

## Introduction

**GANsForVirtualEye** provides a framework for generating synthetic time series data using GANs. It is particularly suited for sequences like velocity measurements and can be adapted for similar types of sequential numerical data. The package is modular and customizable, making it easy to adjust hyperparameters and swap out models to suit your specific needs.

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

2. **Set Up a Virtual Environment (Optional but Recommended)**

   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows use `venv\Scripts\activate`
   ```

3. **Install Required Packages**

   ```bash
   pip install -r requirements.txt
   ```

4. **Install the Package**

   ```bash
   pip install .
   ```

---

## Usage Instructions

The package operates through the `main.py` script, which handles data loading, model training, and evaluation.

### Running the Script

Use the following command structure to run the script:

```bash
python main.py --data_path '/path/to/your/data' --save_path './results' --generator_model 'GeneratorModel' --discriminator_model 'DiscriminatorModel'
```

### Command-Line Arguments

- `--data_path`: Path to your data folder containing `.txt` files.
- `--save_path`: Directory where results and models will be saved.
- `--epochs`: Number of training epochs (default: 500).
- `--batch_size`: Batch size for training (default: 128).
- `--latent_dim`: Dimension of the latent space (default: 256).
- `--generator_model`: Choose between `'CNNGenerator'` or `'LSTMGenerator'`.
- `--discriminator_model`: Choose between `'CNNDiscriminator'` or `'LSTMDiscriminator'`.

### Example Commands

**1. CNN Generator with CNN Discriminator**

```bash
python main.py \
--data_path '/path/to/your/data' \
--save_path './results' \
--generator_model 'CNNGenerator' \
--discriminator_model 'CNNDiscriminator'
```

**2. LSTM Generator with LSTM Discriminator**

```bash
python main.py \
--data_path '/path/to/your/data' \
--save_path './results' \
--generator_model 'LSTMGenerator' \
--discriminator_model 'LSTMDiscriminator'
```

**3. CNN Generator with LSTM Discriminator**

```bash
python main.py \
--data_path '/path/to/your/data' \
--save_path './results' \
--generator_model 'CNNGenerator' \
--discriminator_model 'LSTMDiscriminator'
```

**4. LSTM Generator with CNN Discriminator**

```bash
python main.py \
--data_path '/path/to/your/data' \
--save_path './results' \
--generator_model 'LSTMGenerator' \
--discriminator_model 'CNNDiscriminator'
```

**Note:**

- Replace `'/path/to/your/data'` with the actual path to your data folder.
- The script will automatically use a GPU for training if one is available.

---

## Architecture Overview

**GANsForVirtualEye** employs a modular architecture that allows you to mix and match generator and discriminator models.

### Generator Models

- **CNNGenerator**: Utilizes transpose convolutional layers to generate sequences from latent vectors.
- **LSTMGenerator**: Uses LSTM layers to generate sequences over time.

### Discriminator Models

- **CNNDiscriminator**: Classifies sequences using convolutional layers to determine if they are real or fake.
- **LSTMDiscriminator**: Processes sequences with LSTM layers for classification.

### Architecture Diagram

![GAN Architecture](https://raw.githubusercontent.com/shailendrabhandari/GANsForVirtualEye/main/gan_package/results/Class_GAN_Arc.jpg)

---

## Documentation

Detailed documentation, including API references and advanced usage, is available at the [[Read the Docs](https://gansforvirtualeye.readthedocs.io/en/latest/)](https://gansforvirtualeye.readthedocs.io/en/latest/) page.

---

## Frequently Asked Questions

### 1. What types of data can I use with this package?

The package is designed for time series data, specifically sequences of numerical values like velocities. It expects data in `.txt` files with sequences of measurements.

### 2. Can I use this package for other types of data?

Yes, but you may need to modify the data loader and potentially the models to accommodate different data structures.

### 3. How can I adjust the sequence length or number of sequences?

You can modify the `sequence_length` and `num_sequences` parameters in the `prepare_datasets` function within `dataloader.py`.

### 4. How do I know if the models are training correctly?

Monitor the loss values and divergence scores printed during training. Decreasing loss values generally indicate learning progress. You can also examine evaluation plots saved in the results directory.

### 5. Can I add new models to the package?

Absolutely! The package is designed to be modular. You can add new generator or discriminator models by defining them in `models.py` and updating the `get_generator` and `get_discriminator` functions.

---

## Contributing

We welcome contributions from the community. To contribute:

1. **Fork the Repository**

   Click the 'Fork' button on the top right of the [[GitHub page](https://github.com/shailendrabhandari/GANsForVirtualEye)](https://github.com/shailendrabhandari/GANsForVirtualEye).

2. **Clone Your Fork**

   ```bash
   git clone https://github.com/your-username/GANsForVirtualEye.git
   cd GANsForVirtualEye
   ```

3. **Create a New Branch**

   ```bash
   git checkout -b feature/your-feature-name
   ```

4. **Make Your Changes**

   Make sure to test any changes thoroughly.

5. **Commit and Push**

   ```bash
   git add .
   git commit -m "Describe your changes"
   git push origin feature/your-feature-name
   ```

6. **Submit a Pull Request**

   Go to the original repository and click on 'New Pull Request' to submit your changes for review.

---

## License

This project is licensed under the **MIT License**. See the [[LICENSE](https://github.com/shailendrabhandari/GANsForVirtualEye/blob/main/LICENSE)](https://github.com/shailendrabhandari/GANsForVirtualEye/blob/main/LICENSE) file for details.

---

## Contact

For questions, suggestions, or feedback, please contact:

- **Shailendra Bhandari**
  - [[GitHub](https://github.com/shailendrabhandari)](https://github.com/shailendrabhandari)
  - [[Email](mailto:shailendra.bhandari@oslomet.no)](mailto:shailendra.bhandari@oslomet.no)

---

Thank you for using **GANsForVirtualEye**! Your contributions and feedback are greatly appreciated.