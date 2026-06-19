# Setup and Execution Instructions

## Quick Start

### 1. Install Dependencies

```bash
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn jupyter nbconvert
```

Or create a virtual environment (recommended):

```bash
# Create virtual environment
python3 -m venv venv

# Activate it
source venv/bin/activate  # On Mac/Linux
# OR
venv\Scripts\activate  # On Windows

# Install packages
pip install tensorflow numpy pandas matplotlib seaborn scikit-learn jupyter nbconvert
```

### 2. Execute the Notebook

**Option A: Automated Execution (generates all outputs)**

```bash
cd stock-prediction-rnn-project
python3 execute_notebook.py
```

This will run all cells and save the notebook with outputs. Takes ~15-20 minutes.

**Option B: Manual Execution in Jupyter**

```bash
cd stock-prediction-rnn-project
jupyter notebook stock_market_forecasting.ipynb
```

Then in Jupyter:
- Click `Kernel` → `Restart & Run All`
- Wait for all cells to complete
- Save the notebook (Ctrl+S or Cmd+S)

### 3. Verify Output

After execution, check that:
- All code cells show outputs
- All plots are visible
- Model training logs are present
- Performance metrics are displayed

## Project Structure

```
stock-prediction-rnn-project/
│
├── stock_market_forecasting.ipynb    # Main notebook (execute this)
├── execute_notebook.py                # Automated execution script
├── README.md                          # Project documentation
├── SETUP.md                           # This file
├── stock_data/                        # Data directory
│   ├── AMZN_stocks_data.csv
│   ├── GOOGL_stocks_data.csv
│   ├── IBM_stocks_data.csv
│   └── MSFT_stocks_data.csv
└── .gitignore
```

## Expected Runtime

- Full notebook execution: 15-20 minutes
- Hyperparameter search phases take the most time
- GPU acceleration will speed up training (if available)

## Troubleshooting

**Issue: ModuleNotFoundError**
- Solution: Install missing package with `pip install <package-name>`

**Issue: TensorFlow errors**
- Solution: Ensure TensorFlow 2.10+ is installed: `pip install --upgrade tensorflow`

**Issue: Out of memory**
- Solution: Reduce batch size or model complexity in the notebook

**Issue: Kernel dies during execution**
- Solution: Restart kernel and run cells individually to identify problem cell

## System Requirements

- Python 3.8 or higher
- 8GB RAM minimum (16GB recommended)
- 2GB free disk space
- Internet connection (first run downloads TensorFlow models)

## Notes

- The notebook uses fixed random seeds for reproducibility
- First execution may take longer due to TensorFlow initialization
- All plots are generated inline
- Model checkpoints are not saved (training from scratch each time)
