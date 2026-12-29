![Mohammed Gadrab — Data Science and Analytics](assets/ridgelines.webp)

<p align="center">
  <strong>Open to data science and analytics roles</strong> &nbsp; · &nbsp; <code>Python</code> <code>SQL</code> <code>R</code>
</p>

## Selected projects

![Insider Alpha · 145,081 Form 4 purchase rows. InvoiceGuard · 2,430 pricing test cases. DiFrauD · 1,528 test emails. Fashion-MNIST · 10,000 test images.](https://raw.githubusercontent.com/MGadrab/MGadrab/80cc6f026493e3842a69a8d663089def36eeb10f/assets/projects.png)

### Insider Alpha &nbsp; · &nbsp; Financial data analysis

`Python` `pandas` `scikit-learn` `CatBoost`

I’m studying whether stocks outperform SPY in the 30 trading sessions after insiders disclose a purchase. I extracted **145,081 purchase records from 80,120 SEC filings**. For a pilot, I matched five securities to historical prices and compared logistic regression with CatBoost. The 19 events let me check the pipeline, but the sample is too small to establish a trading signal.

**What I’m learning** &nbsp; Using the trade date would let the model act before investors saw the filing. I built the trading calendar into the analysis so each return window starts at the close of the first session after disclosure. That also handles filings made on market holidays.

### InvoiceGuard &nbsp; · &nbsp; API development and payment reconciliation

`Python` `FastAPI` `JavaScript` `Stripe API` `Gmail API` `OAuth 2.0` `Docker`

I’m building an invoicing app for creating invoices, reviewing fields extracted from PDFs and tracking balances. I built FastAPI endpoints for PDF processing and connected the hosted app to the Gmail API so users can send invoices through their own accounts with OAuth 2.0. I also integrated Stripe Checkout and tested payment updates in Stripe’s sandbox.

**What I’m learning** &nbsp; A payment service can send the same notification twice. I verify signed webhooks and test that repeated deliveries credit the invoice only once. I also checked the Python and JavaScript pricing calculations against an independent reference across **2,430 test cases**.

### DiFrauD &nbsp; · &nbsp; Email phishing detection

`R` `text2vec` `glmnet` `nnet` `caret`

I kept about **10% of the training labels** to test whether classifiers could improve by learning from their own high-confidence predictions. I converted emails into word counts and compared logistic regression with a neural network on **1,528 test emails**. Self-training reduced accuracy for both models in the original experiment.

**What I learned** &nbsp; The supervised neural network caught **32 more phishing emails** than logistic regression and flagged **42 more legitimate emails**. I learned to weigh missed threats against review time. I also found 14 test messages in the training data, so I’d group duplicates before splitting the data in a follow-up study.

### Fashion-MNIST &nbsp; · &nbsp; Image classification

`Python` `TensorFlow` `Keras` `NumPy` `scikit-learn`

I trained a convolutional neural network to recognize ten clothing categories. I used a separate validation set during training, then evaluated the model on **10,000 test images**. It reached **91.29% accuracy**.

**What I learned** &nbsp; I used a confusion matrix and per-class scores to see where the model struggled. It recognized **81.9% of actual shirts**, but only **69.9% of its shirt predictions** were correct. That distinction between recall and precision showed me which mistakes to investigate first.

---

**Practice** &nbsp; [Deep-ML exercises](https://github.com/MGadrab/deep-ml)
