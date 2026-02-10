# F1 Race Winner Predictor

This project is a machine learning model that predicts a Formula 1 driver’s finishing position based on race and driver data.

The model is trained using historical Formula 1 data (Ergast dataset), including race results, drivers, constructors, circuits, and starting grid positions. A neural network is used to learn patterns from past races and estimate finishing positions for upcoming races.

## Features
- Uses historical F1 race data from multiple CSV files
- Neural network built with PyTorch
- One-hot encoding for categorical features (driver, constructor, circuit)
- Standard scaling for numerical features

## How to Run
1. Install dependencies:
   ```bash
   pip install torch pandas scikit-learn matplotlib
   ```

2. Run the training and prediction script:
   ```bash
   python training.py
   ```

3. Enter the driver name, constructor, and circuit in training.py to see predicted finishing positions.

## Notes
- Input driver, constructor, and circuit names must exist in the training dataset.
- Predictions are based on historical trends and are not guaranteed to reflect real race outcomes.
