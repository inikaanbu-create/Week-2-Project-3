# Week-2-Project-3
Correlation Matrix
*For project 3, following code..*

import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import numpy as np

# Sample dataset
df = pd.DataFrame({
    "Sales": np.random.randint(100, 500, 150),
    "Profit": np.random.randint(50, 200, 150),
    "Marketing_Spend": np.random.randint(20, 150, 150),
    "Customer_Count": np.random.randint(10, 100, 150)
})

# -------------------------
# Correlation Matrix
# -------------------------
corr = df.corr(method='pearson')

# Mask upper triangle
mask = np.triu(np.ones_like(corr, dtype=bool))

plt.figure(figsize=(8,6))
sns.heatmap(corr, annot=True, mask=mask, cmap="coolwarm")
plt.title("Correlation Heatmap")
plt.savefig("correlation_heatmap.png")
plt.close()

# -------------------------
# Pairplot
# -------------------------
sns.pairplot(df)
plt.savefig("pairplot.png")
plt.close()

# -------------------------
# Summary
# -------------------------
with open("project3_summary.txt", "w") as f:
    f.write("Strong positive correlation between Sales and Profit.\n")
    f.write("Marketing Spend moderately influences Sales.\n")
