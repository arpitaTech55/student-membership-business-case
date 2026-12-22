# Survey Questions

A short survey (about 4 minutes) for college students in Delhi-NCR on how they use quick-commerce apps and what a student membership would need to offer. Built in Google Forms. The questions follow what I heard in five student interviews (`research/interview_summary.md`).

## Intro text shown on the form

> I am a student doing a small project on how students use quick-commerce apps like Blinkit, Zepto and Swiggy Instamart. This takes about 4 minutes. It is anonymous: I do not ask for your name, phone number or email. Answers are used only for this project. Thank you!

## What the survey needs to find out

| Guess | What the survey measures | Questions |
|---|---|---|
| H1: Most baskets are below the ₹199 free-delivery limit | Typical cart value, how often students add items to reach free delivery | Q8, Q11 |
| H2: Students would pay only up to a certain monthly price | Share who say yes at each price, and the highest price they would pay | Q17, Q18 |
| H3: Waived fees matter more than a percentage discount | Which benefits students rank highest | Q16 |
| H4: Students would accept a college ID check | Comfort with ID verification | Q19 |
| H5: A membership makes students order more | Expected change in ordering with a plan | Q20, Q21 |

Q7, Q8 and Q21 also feed the profit model (orders per month, cart value, extra orders).

## Questions

### Section A: About you

**Q1. Are you currently a college student?** (single choice)
- Yes
- No

*If "No", end the form. This keeps the sample to students.*

**Q2. Which city do you study in?** (single choice)
- Delhi
- Noida / Greater Noida
- Gurugram
- Ghaziabad / Faridabad
- Other

**Q3. Which year are you in?** (single choice)
- 1st year
- 2nd year
- 3rd year
- 4th year or above
- Postgraduate

**Q4. Where do you live while studying?** (single choice)
- Hostel
- PG
- Shared flat
- With family

### Section B: How you order

**Q5. Which quick-commerce apps have you used in the last 3 months?** (tick all that apply)
- Blinkit
- Zepto
- Swiggy Instamart
- Amazon Now / Flipkart Minutes
- Other
- None

*If "None", skip to Q13.*

**Q6. Which one do you use most?** (single choice, same options as Q5 without "None")

**Q7. How many orders did you place on quick-commerce apps in the last 30 days?** (single choice)
- 1 to 2
- 3 to 5
- 6 to 10
- 11 to 15
- More than 15

**Q8. What is your typical cart value for one order, before fees?** (single choice)
- Under ₹100
- ₹100 to ₹199
- ₹200 to ₹299
- ₹300 to ₹499
- ₹500 or more

**Q9. What do you mostly order?** (tick up to 3)
- Snacks and drinks
- Daily groceries (milk, eggs, bread)
- Late-night or exam-time food
- Stationery or college supplies
- Personal care
- Other

**Q10. In the last 30 days, how often did you cancel or skip an order because the fees were too high?** (single choice)
- Never
- Once
- 2 to 3 times
- 4 or more times

**Q11. How often do you add extra items just to reach free delivery?** (single choice)
- Never
- Sometimes
- Often

**Q12. Do you split orders with roommates or use one shared account to save on fees?** (single choice)
- No
- Sometimes
- Yes, most of the time

### Section C: Memberships

**Q13. Which of these have you paid for? (tick all that apply)**
- Swiggy One or Swiggy One Lite
- Swiggy Student offer
- Zepto Pass or Zepto Club
- Zomato Gold
- Amazon Prime or similar
- None of these

**Q14. If you paid for one: after joining, did you order more, the same, or less?** (single choice)
- More
- About the same
- Less
- Not sure
- Does not apply

**Q15. If you have never paid for a delivery membership, what is the main reason?** (single choice)
- Did not order often enough
- Too expensive
- Did not know about it
- Did not see enough benefit
- Other
- Does not apply

### Section D: A student membership

*Intro line before this section:* Imagine a quick-commerce app offered a monthly membership for students, verified with a college ID.

**Q16. Which benefits would matter most to you? Choose your top 2.**
- Free delivery on every order
- Lower minimum order for free delivery
- No handling or small-cart fee
- No rain or late-night fee
- Percentage discount on items
- Cashback

**Q17. Would you buy the membership at each monthly price?** (grid: Yes / Maybe / No for each row)
- ₹19 per month
- ₹29 per month
- ₹49 per month
- ₹79 per month
- ₹99 per month

**Q18. What is the highest monthly price you would pay for it?** (single choice)
- I would not pay anything
- Up to ₹19
- Up to ₹29
- Up to ₹49
- Up to ₹79
- Up to ₹99
- More than ₹99

**Q19. The plan would be for verified students only, using a college ID or college email. How do you feel about that?** (single choice)
- Fine
- Fine if it takes under 2 minutes
- I would rather not

**Q20. If you had this membership, how would your ordering change?** (single choice)
- I would order more often
- I would order the same amount but spend less on fees
- I would order bigger baskets
- No real change

**Q21. If you had it, about how many orders would you place per month?** (single choice)
- 1 to 2
- 3 to 5
- 6 to 10
- 11 to 15
- More than 15

**Q22. Anything else you would want from a student plan?** (short answer, optional)

## Design notes

- No names, phone numbers or emails are collected.
- Question wording is neutral, so the answer is not suggested.
- Q17 asks about price three ways (yes, maybe, no) to see where interest drops. People usually overstate what they would pay, so I treat "Yes" as an upper limit and may count "Maybe" at a lower weight in the model.
- Q10 and Q11 are about the last 30 days, which are easier to remember than a general habit.
- The price points come from the interviews: ₹19 to ₹49 felt acceptable to most students, and ₹99 matches Zepto Club's entry price.

## Before sending the survey

1. Ask 3 friends to complete it and say where they got stuck or confused.
2. Fix unclear wording, then send it.
3. Target 45 or more responses, with a mix of hostel, PG, shared flat and home-living students.

## Cleaning notes (for `survey_responses_clean.csv`)

- Remove responses where Q1 is "No".
- Remove duplicates (same answers submitted twice in a row).
- Use short column names, such as `year`, `living`, `main_app`, `orders_30d`, `cart_band`, `skipped_for_fees`, `adds_to_reach_free`, `shares_account`, `paid_membership`, `top_benefit_1`, `top_benefit_2`, `yes_19`, `yes_29`, `yes_49`, `yes_79`, `yes_99`, `max_price`, `id_check`, `change`, `orders_with_plan`.
- Keep a note of how many responses were removed and why.

## Limitations

- Sent through my own circle, so respondents are not representative of all students in Delhi-NCR.
- Answers about what students would do can differ from what they actually do.
- A one-month recall question (Q7, Q10) can be inexact.
