<div align="center">

<img src="./assets/header.svg" width="100%" alt="Yusuf Shamsudeen, front-end developer with cybersecurity training" />

<br/><br/>

![BSc](https://img.shields.io/badge/BSc_Computer_Science-Kwara_State_University-064e3b?style=for-the-badge&logo=googlescholar&logoColor=white)
![Honours](https://img.shields.io/badge/First_Class-Honours-065f46?style=for-the-badge)
![Location](https://img.shields.io/badge/Location-Lagos%2C_Nigeria-065f46?style=for-the-badge&logo=googlemaps&logoColor=white)

<a href="https://portfolio-website-teal-sigma.vercel.app/"><img src="https://img.shields.io/badge/Portfolio-Visit-047857?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio" /></a>
<a href="https://www.linkedin.com/in/yusuf-shamsudeen/"><img src="https://img.shields.io/badge/LinkedIn-Connect-047857?style=for-the-badge" alt="LinkedIn" /></a>
<a href="mailto:yusufshamsudeen77@gmail.com"><img src="https://img.shields.io/badge/Gmail-Email_Me-065f46?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>

![Followers](https://img.shields.io/github/followers/Shamsudeen4?style=flat-square&color=047857&label=Followers&logo=github)

</div>

---

## About

I'm a front-end developer and First Class Computer Science graduate based in Lagos, Nigeria. I build responsive websites and web apps with React, Next.js and Tailwind CSS. From 2023 to 2024 I was front-end team lead on an internship at ToshConsult, where I led work on more than five projects.

I've also completed a 13-week cybersecurity programme with ALX and co-authored research on detecting network attacks. It tests whether stacking a deep learning model on top of XGBoost improves detection. It didn't, and the repository shows how we checked.

---

## Tech Stack

<div align="center">

**Front end**

<img src="https://skillicons.dev/icons?i=html,css,js,react,nextjs,tailwind&theme=dark" alt="HTML, CSS, JavaScript, React, Next.js, Tailwind CSS" />

**Back end**

<img src="https://skillicons.dev/icons?i=nodejs,express,mongodb&theme=dark" alt="Node.js, Express, MongoDB" />

**Security research**

<img src="https://skillicons.dev/icons?i=python,pytorch,sklearn&theme=dark" alt="Python, PyTorch, scikit-learn" />

Also: XGBoost, TabNet, pandas, NumPy

**Tools**

<img src="https://skillicons.dev/icons?i=git,github,vscode,npm,vercel&theme=dark" alt="Git, GitHub, VS Code, npm, Vercel" />

</div>

---

## Featured Projects

<details open>
<summary><b>Password Strength and Breach Checker</b> | the password never leaves the browser</summary>

<br/>

A web app that rates how strong a password is, explains why, and checks whether it has appeared in a known data breach.

| | |
|:--|:--|
| **Stack** | JavaScript, HTML, CSS, Web Crypto API, zxcvbn, Vercel |
| **Privacy** | Breach checks use k-anonymity: only the first 5 characters of the password's SHA-1 hash are sent to Have I Been Pwned |
| **Security** | Content Security Policy, no user input inserted as HTML, no storage or logging of passwords |
| **Features** | Live strength meter with crack time, tips for weak passwords, passphrase generator using the browser's secure random generator |
| **Links** | [Live site](https://password-strength-checker-live.vercel.app) and [repository](https://github.com/Shamsudeen4/password-strength-checker) |

</details>

<details>
<summary><b>Network Intrusion Detection Research</b> | does stacking TabNet with XGBoost help?</summary>

<br/>

Code for a paper written with Dominic Chukwunonso Okeke. It compares a stacked ensemble with its single models on two public intrusion detection datasets, with strict controls against data leakage.

| | |
|:--|:--|
| **Stack** | Python, XGBoost, TabNet, PyTorch, scikit-learn |
| **Data** | NSL-KDD (official train/test split) and CIC-IDS2017 (chronological split) |
| **Method** | Out-of-fold stacking with an MLP meta-classifier, six random seeds, Wilcoxon and McNemar significance tests |
| **Leakage control** | Scaling fitted on training data only, feature selection inside each fold, duplicates removed before splitting on CIC-IDS2017 |
| **Finding** | No evidence that the stack beats a well-configured XGBoost. On CIC-IDS2017, XGBoost reached 99.79% binary accuracy against 99.73% for the stack |
| **Limits** | Rare attack classes are missed by every model, and the CIC-IDS2017 scores are optimistic because training and test traffic come from the same capture sessions |
| **Repository** | [View on GitHub](https://github.com/Shamsudeen4/stacked-tabnet-xgboost-nids) |

</details>

<details>
<summary><b>Elan Fits</b> | online store for handcrafted leather footwear</summary>

<br/>

A storefront where shoppers pick a shoe, size and quantity, then check out on WhatsApp with the whole order already written out.

| | |
|:--|:--|
| **Stack** | Next.js, React, Tailwind CSS, Vercel |
| **Features** | Cart saved in the shopper's browser, women's, men's and unisex pages, separate prices per fit |
| **Search and sharing** | Generated sitemap, structured data for Google, a preview image for each shoe when its link is shared |
| **Easy to update** | Products, prices, contact details and testimonials all live in one file |
| **Links** | [Live site](https://elan-fits.vercel.app) and [repository](https://github.com/Shamsudeen4/elan-fits) |

</details>

<details>
<summary><b>ToshConsult Website</b> | course catalogue and applications</summary>

<br/>

A website for a tech training company, with pages for each course, its price and its details, and a form to apply.

| | |
|:--|:--|
| **Stack** | React, React Router, Tailwind CSS |
| **Links** | [Live site](https://tosh-website.vercel.app/) and [repository](https://github.com/Shamsudeen4/ToshWebsite) |

</details>

<details>
<summary><b>Web3Kwara Website</b> | community site</summary>

<br/>

A responsive multi-page site for the Web3Kwara community, with home, about and events pages.

| | |
|:--|:--|
| **Stack** | React, React Router, React Spring, Tailwind CSS |
| **Links** | [Live site](https://web3-kwara-x.vercel.app/) and [repository](https://github.com/Shamsudeen4/Web3KwaraX) |

</details>

<details>
<summary><b>Alphabills</b> | utility bill payment web app</summary>

<br/>

Front-end components for buying data, paying electricity bills and renewing TV subscriptions, connected to the payment APIs.

| | |
|:--|:--|
| **Stack** | HTML, CSS, EJS, Node.js, Express, MongoDB |
| **Year** | 2023 |

</details>

---

## Experience

### Safety Officer (NYSC) | Reliance Chemical Products Ltd.
`Sep 2025 to Sep 2026` | Nigeria

- Inspected contractors’ protective equipment, safety harnesses and scaffolding at a silicate factory with two furnaces
- Completed daily checklists for forklifts and tools, gave safety briefings, and reported and investigated incidents

### Volunteer, Tech and Development Team | Open Gov Africa
`Jul 2025 to Mar 2026`

- Built prototypes of civic tools, including open data portals and civic engagement dashboards
- Set up repositories, automated build pipelines and secure code review workflows for contributors
- Added sign-in, logging and error tracking to pilot projects

### Front-End Developer Intern | Dala Innovations
`Aug 2025`

- Worked with the team on the front end of Dala Note, a note-taking app

### Front-End Team Lead (Internship) | ToshConsult Inc.
`Sep 2023 to Dec 2024` | Ilorin, Nigeria

- Led the front-end team on more than five projects
- Led development of the company's official website
- Worked with UI/UX designers and back-end developers to ship responsive web applications

---

## Education

**BSc Computer Science, First Class Honours** | Kwara State University, Malete, 2024

CGPA 3.80/4.00, top 1% of the department. Awards: Faculty Honours List, Best Tutor, Undergraduate Research Distinction.

---

## Certifications

| Certificate | Issued by | Date |
|:--|:--|:--|
| [Cybersecurity, 13-week programme](https://savanna.alxafrica.com/certificates/65f2MXNTrJ) | ALX | Apr 2026 |
| [Foundations of Cybersecurity](https://coursera.org/verify/QQC3V5YJLXW1) | Google on Coursera | Nov 2025 |
| Frontend Development | ToshConsult Inc. | 2023 |

---

## GitHub Analytics

<div align="center">

<img src="https://raw.githubusercontent.com/Shamsudeen4/SHAMSUDEEN-OLADIMEJI-YUSUF/output/github-stats.svg" height="170" alt="GitHub stats" />
<img src="https://raw.githubusercontent.com/Shamsudeen4/SHAMSUDEEN-OLADIMEJI-YUSUF/output/top-langs.svg" height="170" alt="Top languages" />

<br/>

<img src="https://streak-stats.demolab.com?user=Shamsudeen4&theme=dark&hide_border=true&background=0D1117&ring=34d399&fire=6ee7b7&currStreakNum=a7f3d0&sideNums=c9d1d9&currStreakLabel=34d399&sideLabels=6ee7b7&dates=8b949e" alt="Contribution streak" />

<br/><br/>

<img src="https://raw.githubusercontent.com/Shamsudeen4/SHAMSUDEEN-OLADIMEJI-YUSUF/output/github-snake-dark.svg" width="100%" alt="Snake eating my contribution graph" />

</div>
