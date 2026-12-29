![Mohammed Gadrab — Data Science and Analytics](assets/ridgelines.webp)

<p align="center">
  <strong>Open to data science and analytics roles</strong> &nbsp; · &nbsp; <code>Python</code> <code>SQL</code> <code>R</code>
</p>

## How did seven items end up with the wrong customer?

I turned three [NumPy exercises](https://github.com/MGadrab/deep-ml) into a sales report for two fictional customers. They bought **21 items** over three months. When I rearranged the orders by month, the grand total still matched.

[![Orders before and after reshaping. Customer A went from 6 to 9 items and B went from 15 to 12. Two items moved from A to B and five moved from B to A.](assets/orders.png)](https://github.com/MGadrab/deep-ml#same-shape-different-customer-totals)

Two items moved from A to B and five went the other way. **Checking totals by customer** exposed the mistake. A had three extra items and B was missing three.

<details>
<summary><strong>Trace the seven items through the data</strong></summary>

Each row started as one customer’s monthly orders. Customer A ordered 1, 2 and 3 items. Customer B ordered 4, 5 and 6.

| Operation | Customer A | Customer B |
| --- | --- | --- |
| Transpose | 1 + 2 + 3 = **6** | 4 + 5 + 6 = **15** |
| Reshape in row order | 1 + 3 + 5 = **9** | 2 + 4 + 6 = **12** |

Transposing turns each customer’s row into a column. Reshaping reads across the original rows and fills the new table in sequence. Both outputs have three rows and two columns, so a check on dimensions alone would also pass.

**Python solutions** &nbsp; [Transpose](https://github.com/MGadrab/deep-ml/blob/main/problems/0002-transpose-of-a-matrix/solution.py) &nbsp; · &nbsp; [Reshape](https://github.com/MGadrab/deep-ml/blob/main/problems/0003-reshape-matrix/solution.py) &nbsp; · &nbsp; [Matrix–vector product](https://github.com/MGadrab/deep-ml/blob/main/problems/0001-matrix-vector-dot-product/solution.py)

</details>

[**Explore the Deep-ML walkthrough →**](https://github.com/MGadrab/deep-ml#same-shape-different-customer-totals)

---

**Data analysis** &nbsp; SQL, pandas, NumPy, R<br>
**Visualization** &nbsp; Matplotlib, Jupyter Notebook<br>
**Model evaluation** &nbsp; scikit-learn, logistic regression, precision and recall
