# =====================================================
# SMART DATASET ANALYZER
# Interactive Statistical Analysis Tool
# =====================================================

import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
from scipy.stats import skew, kurtosis, norm
import warnings

warnings.filterwarnings("ignore")


# -----------------------------------------------------
# FUNCTION: Load Dataset
# -----------------------------------------------------
def load_dataset():
file_path = input("\nEnter CSV file path: ")
    try:
        df = pd.read_csv(file_path)
        print("\nDataset loaded successfully.")
        return df
    except Exception as e:
        print("\nError loading file:", e)
        return None

# -----------------------------------------------------
# FUNCTION: Variable Information
# -----------------------------------------------------
def variable_information(df):
    print("\n===== VARIABLE INFORMATION =====")
    for col in df.columns:
        dtype = str(df[col].dtype)
        if pd.api.types.is_numeric_dtype(df[col]):
            var_type = "Quantitative"
            non_missing = df[col].dropna()
            if len(non_missing) > 0:
                if all(non_missing == non_missing.astype(int)):
                    measure_type = "Discrete"
                else:
                    measure_type = "Continuous"
            else:
                measure_type = "Unknown"
        else:
            var_type = "Qualitative"
            measure_type = "Categorical"
        print(f"\nVariable: {col}")
        print("Data Type:", dtype)
        print("Variable Type:", var_type)
        print("Measurement Type:", measure_type)

# -----------------------------------------------------
# FUNCTION: Dataset Summary
# -----------------------------------------------------
def dataset_summary(df):
    print("\n===== DATASET SUMMARY =====")
    print("Rows (Observations):", df.shape[0])
    print("Columns (Variables):", df.shape[1])
    print("\nMissing Values:")
    for col in df.columns:
        print(col, ":", df[col].isnull().sum())
# -----------------------------------------------------
# FUNCTION: Descriptive Statistics
# -----------------------------------------------------
def descriptive_statistics(df):
    column = input(
        "\nEnter numeric variable name: "
    )
    if column not in df.columns:
        print("Variable not found.")
        return
    if not pd.api.types.is_numeric_dtype(df[column]):
        print("Variable is not numeric.")
        return
    data = df[column].dropna()
    print("\n===== DESCRIPTIVE STATISTICS =====")
    print("Mean:", round(data.mean(), 4))
    print("Median:", round(data.median(), 4))
    try:
        print("Mode:", data.mode().iloc[0])
    except:
        print("Mode: No unique mode")
    print("Standard Deviation:",
          round(data.std(), 4))
    print("Skewness:",
          round(skew(data), 4))
    print("Kurtosis:",
          round(kurtosis(data), 4))

# -----------------------------------------------------
# FUNCTION: Box Plot
# -----------------------------------------------------
def box_plot(df):
    column = input(
        "\nEnter numeric variable name: "
    )
    if column not in df.columns:
        print("Variable not found.")
        return
    plt.figure(figsize=(8, 5))
    plt.boxplot(df[column].dropna())
    plt.title(f"Box Plot - {column}")
    plt.ylabel(column)
    plt.show()
# -----------------------------------------------------
# FUNCTION: Bell Curve
# -----------------------------------------------------
def bell_curve(df):
    column = input(
        "\nEnter numeric variable name: "
    )
    if column not in df.columns:
        print("Variable not found.")
        return
    data = df[column].dropna()
    mean = np.mean(data)
    std = np.std(data)
    plt.figure(figsize=(8, 5))
    plt.hist(
        data,
        bins=20,
        density=True
    )
    xmin, xmax = plt.xlim()
    x = np.linspace(xmin, xmax, 100)
    p = norm.pdf(x, mean, std)
    plt.plot(x, p, linewidth=3)
    plt.title(
        f"Bell Curve - {column}"
    )
    plt.xlabel(column)
    plt.ylabel("Density")
    plt.show()

# -----------------------------------------------------
# MAIN PROGRAM
# -----------------------------------------------------
def main():
    print("=" * 50)
    print("SMART DATASET ANALYZER")
    print("Interactive Statistical Analysis Tool")
    print("=" * 50)
    df = load_dataset()
    if df is None:
        return
    while True:
        print("\n")
        print("1. Variable Information")
        print("2. Dataset Summary")
        print("3. Descriptive Statistics")
        print("4. Box Plot")
        print("5. Bell Curve")
        print("6. Exit")
        choice = input(
            "\nSelect option: "
        )
        if choice == "1":
            variable_information(df)
        elif choice == "2":
            dataset_summary(df)
        elif choice == "3":
            descriptive_statistics(df)
        elif choice == "4":
            box_plot(df)
        elif choice == "5":
            bell_curve(df)
        elif choice == "6":
            print("\nProgram Ended.")
            break
        else:
            print("\nInvalid choice.")
if __name__ == "__main__":
    main()# cip
