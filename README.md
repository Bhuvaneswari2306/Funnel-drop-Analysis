# Funnel-drop-Analysis
E-commerce Funnel Drop-off Analysis
Project Overview
This project examines how visitors move through an online shopping journey and identifies the stages where sessions are most likely to leave before completing a purchase. The funnel stages are Home, Product Page, Cart, Checkout, and Confirmation.

The analysis uses Python and pandas to inspect the data, measure stage-to-stage conversion and drop-off, compare customer behaviour across device types and referral sources, review cart abandonment, and explore time-based patterns. The results are used to suggest practical improvements to the shopping experience.
Project Objectives
- Measure the number of sessions reaching each funnel stage.
- Calculate conversion and drop-off rates between consecutive stages.
- Compare purchase behaviour across device types and referral sources.
- Examine browsing time, cart activity, and cart abandonment.
- Use statistical tests to check whether selected segment differences are significant.
- Present findings and recommendations for improving conversion.
Files Included
File	Description
funnel_drop_analysis_rephrased.ipynb	Jupyter Notebook containing the analysis, code, visualisations, and written interpretation.
funnel_drop_data_reconstructed.csv	Companion dataset used by the notebook.
README_funnel_drop_analysis.md	Project description and instructions.


Dataset Description
The companion CSV contains 12,719 page-event records, 10 columns, and represents 5,000 distinct sessions.
Column	Description
SessionID	Identifier for a browsing session.
UserID	Identifier for a user.
Timestamp	Date and time when the page event occurred.
PageType	Funnel page or event type, such as home, product page, cart, checkout, or confirmation.
DeviceType	Device category used during the session.
Country	Country associated with the visitor.
ReferralSource	Channel through which the visitor arrived.
TimeOnPage_seconds	Time spent on the page, in seconds.
ItemsInCart	Number of items in the cart.
Purchased	Purchase indicator, represented as 0 or 1.


Important Dataset Note
The original CSV referenced in the notebook was not included with the uploaded files. The supplied companion CSV is therefore a reconstructed synthetic dataset, not the original Kaggle dataset or the original customer-level records. It was generated to match the notebook's recorded funnel totals and general structure. Individual records and some segment-level results are synthetic; statistical results may differ when the notebook is rerun. Do not describe this companion file as the original source dataset.
Tools and Libraries
- Python
- Jupyter Notebook
- pandas
- NumPy
- Matplotlib
- Seaborn
- SciPy
How to Run the Project
1. Download the notebook and CSV dataset.
2. Save both files in the same folder.
3. Open a terminal or command prompt in that folder.
4. Install the required libraries:
   pip install pandas numpy matplotlib seaborn scipy jupyter
5. Start Jupyter Notebook:
   jupyter notebook
6. Open funnel_drop_analysis_rephrased.ipynb.
7. Run the notebook cells from top to bottom. The notebook loads the companion dataset with:
   df = pd.read_csv('funnel_drop_data_reconstructed.csv')
Analysis Workflow
1. Load the CSV file and review its dimensions, columns, and data types.
2. Check missing values and basic descriptive statistics.
3. Convert timestamps and derive time-related features.
4. Validate the sequence of funnel stages for each session.
5. Calculate session counts, conversion rates, and drop-off rates.
6. Compare funnel behaviour by device type and referral source.
7. Examine purchase behaviour, cart activity, and abandoned carts.
8. Explore conversion by hour and day of the week.
9. Apply statistical tests to selected relationships.
10. Summarise the findings and propose business recommendations.
Main Finding and Recommendations
The notebook's saved funnel results identify the transition from Product Page to Cart as the largest drop-off point. Recommended actions include making the add-to-cart control easier to notice, improving product descriptions and images, communicating pricing and delivery costs clearly, strengthening trust signals, and monitoring conversion before and after changes.

Treat these findings as the interpretation of the notebook's saved results. Because the supplied CSV is synthetic, rerunning the analysis may produce different detailed findings.
Limitations
- The supplied CSV is reconstructed synthetic data rather than the original dataset.
- Synthetic row-level records cannot reproduce all original customer behaviour or statistical relationships.
- Results from the rerun should be interpreted as an exercise using the companion dataset, not as verified findings about the original population.
- Revenue impact cannot be established without reliable transaction-value and revenue data.
Author's Note
This project is intended for educational and analytical practice. It demonstrates how funnel analysis can help identify friction in an online purchasing journey and guide further investigation and testing.
