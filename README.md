# Zomato Data Analysis Using Python

Exploratory data analysis of a Zomato restaurant dataset using Python, Pandas, Matplotlib and Seaborn, done in a Jupyter Notebook.

## Objective

To understand customer preferences and restaurant trends by answering:

- Do more restaurants offer online ordering than offline-only service?
- Which restaurant types (dining, cafes, buffet, etc.) are most favoured by people?
- What price range do couples prefer when dining out?
- Do restaurants accepting online orders get better ratings?

## Tech Stack

- Python 3
- Pandas, NumPy
- Matplotlib, Seaborn
- Jupyter Notebook

## Dataset

File: `Zomato-data-.csv` (included in this repository)

- **Size:** 148 restaurants, 7 columns
- **Missing values:** none
- **Restaurant types:** Dining (110), Cafes (23), Buffet (7), Other (8)
- **Online ordering:** 58 restaurants accept online orders, 90 do not

| Column | Description |
|---|---|
| `name` | Restaurant name |
| `online_order` | Whether online ordering is available (Yes/No) |
| `book_table` | Whether table booking is available (Yes/No) |
| `rate` | Rating (e.g. `4.1/5`, cleaned to a float) |
| `votes` | Number of votes |
| `approx_cost(for two people)` | Approximate cost for two people (in rupees) |
| `listed_in(type)` | Restaurant category (Dining, Cafes, Buffet, etc.) |

## Project Workflow

1. **Import libraries**: Pandas, NumPy, Matplotlib, Seaborn
2. **Load data**: read the CSV into a DataFrame
3. **Clean data**: convert `rate` from text (`4.1/5`) to a float, check data types with `info()`, check for null values
4. **Explore restaurant types**: count plot of categories, total votes per category
5. **Most voted restaurant**: find the restaurant with the highest votes
6. **Online order availability**: count plot of online vs offline restaurants
7. **Ratings analysis**: histogram of rating distribution
8. **Cost for couples**: count plot of approximate cost for two
9. **Online vs offline ratings**: box plot comparison
10. **Order mode by restaurant type**: pivot table and heatmap

## Key Insights

- Most restaurants fall in the **Dining** category, and Dining also gets the most votes.
- A majority of restaurants rate between **3.5 and 4.0**.
- Most couples prefer places costing around **₹300 for two**.
- Restaurants with online ordering tend to have **higher ratings** than offline-only ones.
- **Dining** restaurants mostly take offline orders, while **cafes** mostly take online orders.

## How to Run

1. Clone the repository:

   ```bash
   git clone https://github.com/<your-username>/<your-repo-name>.git
   cd <your-repo-name>
   ```

2. Install the required libraries:

   ```bash
   pip install pandas numpy matplotlib seaborn notebook
   ```

3. Make sure `Zomato-data-.csv` is in the same folder as the notebook.

4. Start Jupyter Notebook:

   ```bash
   jupyter notebook
   ```

5. Open the `.ipynb` file and run all cells (**Kernel > Restart & Run All**).

## Project Structure

```
├── Zomato-data-.csv        # Dataset
├── <notebook-name>.ipynb   # Analysis notebook
└── README.md               # Project documentation
```

## What I Learned

- Loading and cleaning data with Pandas
- Creating charts with Matplotlib and Seaborn (count plot, histogram, box plot, heatmap)
- Using `groupby` and `pivot_table` for summarising data
- Turning charts into written conclusions

## Acknowledgement

Project based on the GeeksforGeeks article "Zomato Data Analysis Using Python".

## Author

**Priti Vishwakama**
YouTube: Pricodin
GitHub: [@your-username](https://github.com/your-username)
