# Load Profile Inpainting for Missing Load Data Restoration

This repository contains a GAN-based Load Profile Inpainting (Load-PIN) implementation for reconstructing missing portions of electricity load profiles.

## Project Overview

The project explores deep-learning-based restoration of missing smart-meter load measurements using a generator-discriminator architecture.

## Repository Structure

- `notebooks/`: Paper-faithful implementation notebook
- `results/`: Training history, experimental metrics and visualizations

## Experimental Setup

- Training profiles: 30
- Profile length: 288 points
- Training epochs: 300
- Missing points: 1080
- Observed points: 7560

## Experimental Results

| Metric | Load-PIN | Zero-fill baseline |
|---|---:|---:|
| MAE | 0.225557 | 0.365626 |
| MSE | 0.065885 | 0.140598 |
| RMSE | 0.256680 | 0.374964 |

The observed RMSE improvement over the zero-fill baseline is 31.55%.

## Important Limitations

- All 30 profiles were used during training.
- Independent test performance has not been established.
- Some sharp load peaks are not reconstructed accurately.
- Some predictions fall outside the normalized range [0, 1].
- The implementation has not been verified as an exact reproduction of the original research paper.

Therefore, the reported metrics describe this experiment and should not be interpreted as independent test performance.

## Files

- `notebooks/Load_PIN_Paper_Faithful_Implementation.ipynb`: Implementation notebook.
- `results/training_history.json`: Epoch-wise training losses.
- `results/final_results_summary.txt`: Experimental summary.
- `results/consolidated_experimental_results.csv`: Experimental results.
- `results/`: Reconstruction and training figures.

## Requirements

See `requirements.txt`.

## Author

Ramavath Yogeshwar Rathod  
Department of Electrical Engineering  
Indian Institute of Technology Indore
