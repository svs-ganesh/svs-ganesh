<a href="https://svs-ganesh.github.io/My_Portfolio/"><img src="./assets/ganesh.svg" width="100%" alt="SVS Ganesh · Backend development and data science · Visit my portfolio"></a>

<p align="center">
  <a href="https://svs-ganesh.github.io/My_Portfolio/"><b>Portfolio</b></a> ·
  <a href="https://svs-ganesh.github.io/My_Portfolio/assets/Sunnam_Ganesh_SDE_Resume.pdf"><b>Résumé</b></a> ·
  <a href="https://www.linkedin.com/in/svsganesh/"><b>LinkedIn</b></a> ·
  <a href="mailto:sunnamvsganesh@gmail.com"><b>Email</b></a>
</p>

I'm **Ganesh**, a computer science student specializing in data science at **Pragati Engineering College** in Andhra Pradesh, India. I graduate in **2027** and I'm looking for backend and full-stack roles.

I work with **Java, Python and SQL**. I like figuring out the details people notice when an app gets them wrong, like a missing paisa on a split bill or a transfer that goes through twice.

## Projects

<img align="left" width="44" height="44" src="./assets/travel.svg" alt="">

**[Smart Travel Planner](https://github.com/svs-ganesh/Smart-Travel-Planner)** · [Demo](https://smart-travel-planner-sigma-murex.vercel.app/)  
Plan a trip, split each bill among the people who shared it, and see who owes whom.

<details>
<summary>How do three friends split ₹100?</summary>

Three shares of ₹33.33 leave one paisa unassigned. I split the bill in integer paise and give the remainder to the first traveller by ID. The same group always gets the same split, even if you select people in a different order.

**₹33.34 + ₹33.33 + ₹33.33 = ₹100.00**

Select **Try the Goa demo** to explore a trip with a ₹10,000 budget.

[Read the Java split function](https://github.com/svs-ganesh/Smart-Travel-Planner/blob/c3eb9bdfedc28974e11bf386e6f6dbfc0724d018/backend/src/main/java/in/travel/planner/Money.java#L9-L28) · Spring Boot, React, MySQL

</details>

<img align="left" width="44" height="44" src="./assets/bank.svg" alt="">

**[SmartBank](https://github.com/svs-ganesh/SmartBank)** · [Demo](https://smartbank-gve7.onrender.com/)  
A banking simulator with fictional accounts, transfers and an admin dashboard.

<details>
<summary>What if a transfer succeeds but the response gets lost?</summary>

In SmartBank, each transfer has a request key. When the same user retries with that key and identical details, the API returns the original receipt. Change the amount and reuse the key, and the API returns `409 Conflict`.

[See the retry check](https://github.com/svs-ganesh/SmartBank/blob/32e9aeb350f9217bbbf48bd19cdd36cd8c95c59d/backend/src/main/java/com/smartbank/service/BankingService.java#L64-L71) · Java, Spring Boot, PostgreSQL

</details>

<img align="left" width="44" height="44" src="./assets/resume.svg" alt="">

**[AI Resume Analyzer](https://github.com/svs-ganesh/AI-Resume-Analyzer)** · [Demo](https://ai-resume-analyzer-jfrn.onrender.com/)  
Compare a résumé with a job posting and see which skills match, with a breakdown of the score.

<details>
<summary>Does repeating “Python” ten times improve keyword coverage?</summary>

Once “Python” matches a selected keyword, extra mentions add nothing to coverage. I use TF-IDF to select up to 20 terms from the posting, then count how many distinct terms appear in the résumé. You can see the breakdown in this [sample report](https://github.com/svs-ganesh/AI-Resume-Analyzer/blob/main/docs/report.pdf).

[Explore the scoring code](https://github.com/svs-ganesh/AI-Resume-Analyzer/blob/c910459391148d86632b4cebb1edbd08d440c889/analyzer.py#L48-L66) · Python, Flask, scikit-learn

</details>

<img align="left" width="44" height="44" src="./assets/farm.svg" alt="">

**[AI Farming Assistant](https://github.com/svs-ganesh/AI-Farming-Assistant)** · [Demo](https://ai-farming-assistant-ard2.onrender.com/)  
Check local weather, explore crop options and track spending through the growing season.

<details>
<summary>How can a farmer compare spending across seasons?</summary>

I group expenses by Kharif, Rabi and Zaid. The seasonal report shows each subtotal alongside the overall spend, so a farmer can compare seasons without adding up individual entries.

[See how the report groups expenses](https://github.com/svs-ganesh/AI-Farming-Assistant/blob/1e982a5fd7771162cc8dcbfbf47789531387ac0b/app/routes.py#L2229-L2242) · Python, Flask, SQLAlchemy

</details>

<sub>Some demos may take a minute to wake up. Use fictional data when trying them.</sub>

## More of my work

- **[Mileage prediction](https://github.com/svs-ganesh/YBI_PY_Project)** · I used linear regression to estimate fuel economy from four vehicle features. The mean absolute error on the test set was **3.33 mpg**.
- **[Railway reservation system](https://github.com/svs-ganesh/Railway-Reservation-System)** · A Python desktop app for finding trains, booking tickets and cancelling by PNR. It inspired the train in my banner.

**Coding profiles** · [LeetCode](https://leetcode.com/24A35A4429) · [HackerRank](https://www.hackerrank.com/profile/24A35A4429) · [CodeChef](https://www.codechef.com/users/svsganesh_29) · [Codeforces](https://codeforces.com/profile/svsganesh077)
