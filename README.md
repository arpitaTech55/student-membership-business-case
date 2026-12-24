# Student Membership for Blinkit: A Business Case

**What would a student membership need to look like, in price and benefits, for Blinkit to launch it profitably among college students (18 to 25) in Delhi-NCR?**

*Status: complete. Research, student interviews, the survey (25 eligible responses), the Excel financial model, and the final presentation deck are all finished.*

## Executive Recommendation
Launch a verified Blinkit Student Pass at **₹49/month** targeting college students in Delhi-NCR. At ₹49, **68% of surveyed students (17/25) gave a clear "Yes"** and **88% (22/25) said "Yes" or "Maybe"**, capturing strong adoption while keeping unit economics profitable at an estimated **₹118/member/month** in net profit (using conservative assumptions).

## Why this question
Zepto and Swiggy both run paid memberships, and Swiggy also has a rewards programme for students that verifies them with a college ID. In my research I found no active paid membership on Blinkit, so it is a case where the offer is still open. Zepto has also changed its membership several times, which suggests this is hard to get right.

## Key Findings (n = 25 Eligible Students)
- **Order behavior:** Students place an average of **8 orders/month** with an average cart value of **₹338** (1 non-user response was filtered out from 26 raw Google Form entries).
- **Highest-frequency segments:** Students in shared flats (**13 orders/month**, ₹442 avg cart) and PGs (**9 orders/month**, ₹310 avg cart) order the most often, compared to those living with family (**6 orders/month**) or in hostels (**5 orders/month**).
- **App preference:** Blinkit is the primary app for **52% of respondents (13/25)**, followed by Swiggy Instamart (6), Zepto (3), and Amazon Now / Flipkart Minutes (3).
- **Unit economics (₹49/month):** Assuming 18% gross margin on extra orders, a 50% realism haircut on stated extra orders, and ₹20/order in waived fees, the plan generates **₹118/member/month** in net profit.
- **1-Year Scenario (1,000-student campus cohort):**
  - Low Case (15% join rate / 150 members): **₹17,642/month** (**₹2,11,700/year**)
  - Base Case (25% join rate / 250 members): **₹29,403/month** (**₹3,52,834/year**)
  - High Case (35% join rate / 350 members): **₹41,164/month** (**₹4,93,967/year**)

## Approach
1. **Research:** compared what Blinkit, Zepto, and Swiggy offer, checked in the apps and dated.
2. **Interviews:** spoke with students about how they use quick-commerce apps and deal with fees.
3. **Survey:** collected 26 responses via Google Forms (25 eligible college students who ordered in the last 3 months) on order size, willingness to pay, and benefits.
4. **Model:** built a simple, formula-driven Excel model comparing membership revenue + incremental order margin against waived delivery/handling fees across Low, Base, and High cases.
5. **Recommendation:** compiled the findings and pilot plan into a final PDF business case deck.

The detailed hypotheses and plan are in `research/project_brief.pdf`.

## Repository contents
- `research/`: project brief, competitor table, interview summary, and dated app screenshots
- `data/`: `survey_questions.md` and `survey_responses_clean.csv`
- `model/`: `membership_model.xlsx` (live Excel model with Survey Data, WTP, Unit Economics, Scenarios, and Breakdowns)
- `deck/`: `student_membership_business_case.pdf` (final business case presentation)

## Assumptions and limitations
- This is a hypothetical case. I am not connected to Blinkit and have no access to its internal data, so cost figures in the model are stated assumptions with editable inputs in the Excel sheet.
- A survey of 25 students from my own circle is not representative of all Delhi-NCR students. It is used to test ideas, not to prove them.
- App fees and offers change often, so the comparison is accurate only for the dates it was checked.
- A survey shows what students say they would do, which is not always what they do (a 50% haircut was applied to stated extra orders to account for this).
- Survey data is anonymised: no names, contact details, or timestamps are included in the cleaned dataset.

**Tools:** Google Forms, Excel
