# Sales Data Simulation Project

## Overview
This project simulates **realistic sales data** for multiple customers over a period of 60 days. The generated dataset can be used for **data analysis, visualization, and database testing**.  
It includes sales transactions with **unique IDs, customer names, transaction dates, amounts, and last updated timestamps**.

---

## Dataset Details
- **Number of days simulated:** 61 (April 1, 2025 – May 31, 2025)  
- **Customers included:** Amazon, Walmart, Target, Best Buy, Costco, eBay  
- **Transactions per day:** Randomly between 3 and 6  

### Columns
| Column        | Description                                         |
|---------------|-----------------------------------------------------|
| `id`          | Unique transaction ID (random integer 1000–9999)  |
| `customer`    | Customer name                                      |
| `date`        | Date of transaction                                |
| `amount`      | Transaction amount in dollars (100–2000)          |
| `last_updated`| Timestamp of last update                            |

---

## Dependencies
Python libraries required:

```bash
pip install pandas numpy matplotlib seaborn
