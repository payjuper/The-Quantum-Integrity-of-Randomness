# 🏆 The Quantum Integrity of Randomness

**Elevator Pitch:** We prove classical PRNG is predictable via seed cracking and implement true, verifiable fairness using Qiskit's QRNG.

## 📄 Project Story

### Inspiration: The Flaw in Fairness
This project was inspired by a fundamental question in computer science: Can systems reliant on classical **Pseudo-Random Number Generators (PRNGs)** truly guarantee fairness? I realized that the **deterministic** nature of PRNGs—where output is mathematically tied to a **seed**—creates a critical vulnerability. Our project visually exposes this 'predictable destiny' and proposes **Quantum Random Number Generation (QRNG)** as the ultimate solution for absolute integrity.

### Core Demonstration: Prediction vs. Unpredictability

We built a direct comparative simulator to visually contrast the two systems:

1.  **Section A: Exposing the PRNG Flaw:** We publicly fix a PRNG seed (using `random.seed()`) and demonstrate **100% successful prediction** of the output sequence. This proves that classical systems are **theoretically susceptible to prediction** and manipulation if the seed is compromised.
2.  **Section B: Proving QRNG Integrity:** We use Qiskit's **Hadamard-based circuit** to generate genuinely unpredictable results. By showing that **every measurement yields a physically unpredictable outcome** (no matter how many times the code is rerun), we prove that true, verifiable fairness can only be achieved through non-deterministic quantum physics.

### What I Learned

* **Deterministic vs. Non-Deterministic:** I learned the critical difference between PRNG's mathematical predictability and QRNG's physical unpredictability.
* **Qiskit for Fairness:** Gained hands-on experience using the **Hadamard Gate (`H`)** to guarantee a perfect **50:50 superposition**, which is the physical basis for true statistical fairness.

***

## ⚙️ Built with

* **Qiskit SDK:** Used for defining the Quantum Circuit and Gates.
* **Qiskit Aer Simulator:** Used for simulating the true physical randomness of quantum measurement.
* **Python (`random` module):** Used to demonstrate the predictable flaw of classical PRNG by fixing the seed.
* **Jupyter Notebook (Google Colab):** Used as the integrated execution and documentation platform.

***

## 🔗 How to Run and Verify the Project

This project is designed for seamless execution using Google Colab.

1.  **Access the Code:** Click on the `Quantum_RNG_Integrity_Proof.ipynb` file in this repository.
2.  **Open in Colab:** Click the "Open in Colab" button (or choose "Open with Google Colaboratory").
3.  **Run All Cells:** Go to **Runtime -> Run All** in the Colab menu.

### 🔬 Verification Output

Observe the terminal output for the following verification steps:

* **Section A Verification (PRNG):** The "Predicted Roll Sequence" will **match 100%** with the "Actual Generated Sequence" (`✅ PREDICTION SUCCESS!`). This visually confirms the flaw in classical PRNG.
* **Section B Verification (QRNG):** The "QRNG Generated Sequence" will display a truly random set of numbers. To verify its non-deterministic nature, **rerun the notebook,** and observe that the QRNG sequence will be **different** every time, while the PRNG sequence remains fixed.
