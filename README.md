# Zomato Data Analysis

A comprehensive data analysis project exploring Zomato restaurant data using Python, Pandas, and visualization libraries.

## 📋 Overview

This project analyzes restaurant data from Zomato to uncover insights about restaurant types, ratings, pricing, customer preferences, and online ordering patterns. The analysis includes data cleaning, exploratory data analysis, and various visualizations.

## 📊 Dataset

The dataset (`Zomato-data-.csv`) contains information about 148 restaurants with the following features:

- **name**: Restaurant name
- **online_order**: Whether the restaurant accepts online orders (Yes/No)
- **book_table**: Whether table booking is available (Yes/No)
- **rate**: Restaurant rating (initially in "X.X/5" format)
- **votes**: Number of customer votes/reviews
- **approx_cost(for two people)**: Approximate cost for two people
- **listed_in(type)**: Type of restaurant (Buffet, Cafes, Dining, etc.)

## 🛠️ Technologies Used

- **Python 3**
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical operations
- **Matplotlib**: Data visualization
- **Seaborn**: Advanced statistical visualizations

## 📁 Project Structure

```
Foodie App/
│
├── Zomato_Data_Analysis.ipynb    # Main analysis notebook
├── Zomato-data-.csv              # Restaurant dataset
└── README.md                      # Project documentation
```

## 🚀 Getting Started

### Prerequisites

Make sure you have Python installed on your system. You'll also need to install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### Installation

1. Clone this repository or download the project files.

2. Install the required dependencies:

```bash
pip install -r requirements.txt
```

(Note: If you don't have a `requirements.txt` file, install the packages manually using the command above.)

### Running the Analysis

1. Open Jupyter Notebook:

```bash
jupyter notebook
```

2. Navigate to and open `Zomato_Data_Analysis.ipynb`

3. Run all cells to execute the complete analysis

Alternatively, you can use JupyterLab:

```bash
jupyter lab
```

## 📈 Analysis Features

The notebook performs the following analyses:

### 1. Data Exploration
- Dataset dimensions and structure
- Missing value detection
- Data type information

### 2. Data Cleaning
- Rate column conversion from "X.X/5" format to float
- Column renaming for better readability

### 3. Visualizations

#### Restaurant Types Analysis
- Bar plot showing distribution of different restaurant types
- Identifies the most common restaurant categories

#### Online Order Analysis
- Bar chart displaying online order availability across restaurants

#### Restaurant Insights
- Identification of the most voted restaurant (Empire Restaurant)
- Cost distribution analysis for couples
- Rating distribution histogram

#### Advanced Analytics
- Votes aggregation by restaurant type (line plot)
- Average rating by restaurant type analysis
- Heatmap showing online order preferences across different restaurant types

## 🔍 Key Insights

- **Most Voted Restaurant**: Empire Restaurant with 4,884 votes
- The dataset contains restaurants categorized as: Buffet, Cafes, Dining, and others
- Analysis of online ordering preferences across different restaurant types
- Cost and rating distributions provide insights into market positioning

## 📝 Usage

1. **Data Loading**: The notebook loads data from `Zomato-data-.csv`
2. **Data Processing**: Rate values are cleaned and converted to numeric format
3. **Exploratory Analysis**: Various statistics and visualizations are generated
4. **Visualization**: Multiple charts and plots help understand patterns in the data

## 🤝 Contributing

Feel free to fork this project and submit pull requests for any improvements or additional analyses.

## 📄 License

This project is open source and available for educational purposes.

## 👤 Author

Created as part of a food data analysis project.

---

**Note**: This analysis is for educational and demonstration purposes. Make sure to have the dataset file (`Zomato-data-.csv`) in the same directory as the notebook for the code to run successfully.

