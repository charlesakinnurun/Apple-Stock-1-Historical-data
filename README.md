### Data Cleaning and Preprocessing
```python
import pandas as pd

# Load the dataset
df = pd.read_csv("datasets/apple.csv")

# Inspect the data before cleaning
print(df.info())

# Convert the "date" object to datetime
df["date"] = pd.to_datetime(df["date"])

# Check for duplicated values
df_duplicated = df.duplicated().sum()
print(f"Number of duplicated value(s) is {df_duplicated}")

# Check for missing values
df_missing = df.isnull().sum()
print(f"Number of missing value(s) is {df_missing}")

# Verify the changes after cleaning
print(df.info())

# Display the first 5 rows to confirm the changes
print(df.head())

# Save the cleaned as CSV file
df.to_csv("datasets/apple_cleaned.csv",index=False)
print("Saved Successfully")
```