# Giftly & Co. — Customer Behavior & Purchase Dataset

## About the Company

Giftly & Co. is a specialty gift shop chain founded in 2008 in Charleston, South Carolina. What started as a single boutique store selling handcrafted greeting cards, scented candles, and personalized keepsakes has grown into a beloved regional brand with 19 store locations across South Carolina, Georgia, and North Carolina. Giftly & Co. also operates a thriving online store that ships across the continental United States, which now accounts for nearly 40% of total annual sales.

The store's product range covers everything a gift-giver could need — from luxury scented candles, photo frames, and custom jewelry boxes to seasonal gift hampers, wedding favors, baby shower gifts, and corporate gifting packages. Giftly & Co. is particularly well known for its **"Build-A-Basket"** service, where customers can curate a personalized gift hamper by selecting individual items, choosing a theme, and adding a handwritten message card. This service alone contributes around 22% of total revenue and sees a massive spike during the holiday season (November–December) and around Valentine's Day and Mother's Day.

The company employs around 340 staff across its stores and fulfillment center, and generates approximately $48 million in annual revenue. Its core customer base skews slightly female, covers a wide age range, and tends to make purchases around key gifting occasions rather than on a regular shopping cadence — making customer behavior analysis both challenging and highly valuable.

---

## Background & Data Collection

Because Giftly & Co.'s sales are so heavily driven by seasonal gifting occasions, the company found that its customer data was deeply uneven — some customers would make a large purchase once a year around Christmas, while others would visit multiple times a month to pick up small items. A standard loyalty program analysis was not capturing this nuance effectively, and the marketing team kept sending "we miss you" emails to customers who had purchased just two weeks prior.

In 2021, Giftly & Co.'s operations manager partnered with a small analytics consultancy to build a proper customer data pipeline. Data was pulled from three sources: the in-store point-of-sale (POS) system across all 19 locations, the Shopify-based e-commerce platform, and the company's email loyalty program database. Customer records were matched across channels using email address as the common key, and combined into a single unified customer view.

The dataset shared here is a sample of **400 customer records** drawn from this unified database, reflecting purchases and engagement activity recorded between January 2016 and December 2023.

---

## Dataset Description

This dataset contains **400 rows and 10 columns** covering customer demographics, gifting and purchase behavior over the past 12 months, and Giftly & Co.'s customer engagement scoring.

### Columns

**CustomerID**
A unique numeric identifier assigned to each customer in Giftly & Co.'s loyalty and CRM system.

**Gender**
The customer's gender as recorded at loyalty program sign-up. Values are `Male` and `Female`.

**Age**
The customer's age in years at the time the dataset was compiled. Ranges from 18 to 70, with an average of approximately 34.6 years.

**Annual Income (k$)**
The customer's estimated annual household income in thousands of USD. Sourced from a combination of voluntary survey responses collected during loyalty registration and third-party demographic modelling. Ranges from $15,000 to $118,000.

**Recency (days)**
The number of days since the customer's most recent purchase, either in-store or online. Given that many Giftly & Co. customers shop seasonally, this metric is especially important — a customer with 200+ days recency may simply be between gifting occasions rather than a churned customer.

**Frequency (visits)**
The total number of shopping visits — combining in-store visits and online sessions that resulted in a purchase — over the 12 months preceding dataset compilation. Frequent visitors tend to be customers who buy small gifts regularly (e.g., birthday cards, candles for friends) rather than large occasional purchases.

**Monetary ($)**
The total amount spent by the customer across all channels in the past 12 months, in USD. This includes individual product purchases, Build-A-Basket orders, and seasonal hamper bundles. Ranges from $146.46 to $3,982.47.

**Spending Score (1-100)**
A proprietary engagement score developed by Giftly & Co.'s analytics team. It is calculated using a weighted combination of purchase recency, visit frequency, total spend, and loyalty point activity. Higher scores indicate more engaged and valuable customers. Ranges from 9 to 97.

**Customer Since**
The date the customer first made a purchase or registered for the Giftly & Co. loyalty program. Dates range from January 2016 to December 2023.

**Email**
The customer's registered email address used for order confirmations and promotional communications. All email addresses in this dataset are synthetically generated.

---

## Potential Use Cases

- **Customer segmentation** — identifying groups such as seasonal shoppers, frequent small-purchase buyers, and high-value occasional customers.
- **Gifting occasion analysis** — exploring how recency and frequency patterns map onto major gifting seasons (Christmas, Valentine's Day, Mother's Day).
- **Churn vs. seasonal inactivity** — building models that distinguish between truly lapsed customers and those who are simply between gifting occasions.
- **RFM analysis** — applying Recency, Frequency, and Monetary scoring to rank customers by overall value and engagement.
- **Personalized marketing** — using spending scores and demographics to design targeted email campaigns for different customer groups.
- **Customer lifetime value modeling** — estimating the long-term value of different customer segments based on tenure and historical spend.

---

## Notes & Limitations

- All email addresses are synthetically generated and do not correspond to real individuals.
- Income values are approximations based on a mix of self-reported and modeled data.
- Monetary values reflect total gross spend and do not subtract returns or refunds.
- The dataset is a 400-record sample and is not a statistically precise representation of Giftly & Co.'s full customer base.
- This dataset is intended for educational, research, and portfolio demonstration purposes only.

---

*Data compiled by the Giftly & Co. Operations & Analytics Team — Customer Intelligence Project, 2023.*
