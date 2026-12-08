
<img src="assets/banner_synthwave_horizon.png" width="100%" alt="Marco Sitta, Data &amp; Business Analyst">

## Data & Business Analyst

For twenty years I sold and managed relationships in Brazilian retail banking. The job was always the same: find the leak. The account that stopped moving, the product that stopped selling, the number that didn't add up, and then convince someone to act on it.

I now do that with data. **Every project below ends in a decision.**

<img src="assets/regra_60_30_10.png" width="100%" alt="60/30/10 colour proportion of the Synthwave Horizon system">

### Featured · Can a public credit registry be sliced by company size?

**[Blind Spot](https://github.com/msitta/scrdata-borrower-size)**

SCR.data is the Central Bank of Brazil's public credit registry, and it carries a borrower-size field that looks reliable. Across 90 months and 25.9 million source rows, I tested whether it holds. It doesn't hold evenly: in June 2026, 40.3% of outstanding fintech business credit had no borrower size on file, against 3.1% for banks. My reading, from credit work, is that the empty field describes how the lender underwrites, not who the borrower is. In absolute value, banks hold R$ 67.8 bn of credit with no size on file, against R$ 1.4 bn for fintechs.

→ *Check the field by lender type before segmenting any lending by company size.*

<img src="assets/regra_60_30_10.png" width="100%" alt="60/30/10 colour proportion of the Synthwave Horizon system">

### 1 · Can the data carry the question?

**[callcenter-data-quality-audit](https://github.com/msitta/callcenter-data-quality-audit)**

A telephony company wanted its "inefficient" operators ranked. Across 53k call records I showed the ranking could not be built fairly: corrupted call durations, a missed-call flag that measured something else entirely, and 12 of the "operators" turning out to be automated dialers.

→ *Fix collection at the source before evaluating anyone.*

### 2 · Where is value leaking?

**[callcenter-revenue-leakage](https://github.com/msitta/callcenter-revenue-leakage)**

A 100-agent operation simulated from scratch to practise financial diagnosis. Traced USD 46.6k/month leaking through system-dropped calls and short-call gaming, and costed the fix.

→ *Renegotiate the dialer contract; monitor sub-15-second calls.*

Chapters 1 and 2 share a domain on purpose: the same call-centre operation, two different questions.

### 3 · Can the experiment carry the decision?

**[recommendation-system-ab](https://github.com/msitta/recommendation-system-ab)**

An A/B test of a new recommender, picked up after the previous analyst left. Before running any z-test I checked the design: 2,594 valid participants against roughly 6,000 expected, a 75/25 split between groups, 24% of users also enrolled in a parallel test, and a holiday promotion inside the window.

→ *Don't ship the recommender on this result; rerun the test with a clean design.*

### 4 · Who is about to leave?

**[gym-churn-prediction](https://github.com/msitta/gym-churn-prediction)**

26% monthly churn. Logistic Regression at 85.4% recall, chosen over Random Forest because missing a leaver costs more than a false alarm. K-Means isolated two clusters carrying 52% and 44% churn.

→ *Four retention programmes, targeted at those clusters.*

### 5 · Who drives engagement in a book catalog?

**[book-catalog](https://github.com/msitta/book-catalog)**

SQL on a PostgreSQL database of 1,000 books. Only 19 titles reach 50 or more ratings, and 6 users who rated over 50 books each also write about 24 reviews.

→ *Any "top rated" ranking needs a minimum number of ratings, or a handful of reviews inflates it.*

<img src="assets/regra_60_30_10.png" width="100%" alt="60/30/10 colour proportion of the Synthwave Horizon system">

**Stack:** Python (pandas, NumPy, SciPy, scikit-learn) · SQL (PostgreSQL) · Power BI · Tableau · matplotlib & seaborn · Jupyter · Git

**Languages:** Portuguese (native) · English (C2, Cambridge Certificate of Proficiency) · Italian (B1)

<img src="assets/regra_60_30_10.png" width="100%" alt="60/30/10 colour proportion of the Synthwave Horizon system">

**Relocating to Reggio Emilia, Italy.**
*Italian citizenship, no visa sponsorship required.*
Available for remote work now; on-site in the EU once relocated.

Rolândia, PR, Brazil
[LinkedIn](https://www.linkedin.com/in/marcositta) · msitta@gmail.com
