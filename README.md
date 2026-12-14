# Hi, I'm Ayush Kamath 👋

**Information Technology student at George Mason University** (graduating December 2026, concentration in Database Fundamentals & Programming), focused on **cloud computing, generative AI on AWS, and backend development**.

📧 [ayushkamath02@gmail.com](mailto:ayushkamath02@gmail.com) · 💼 [LinkedIn](https://www.linkedin.com/in/ayushkamath02) · 📄 [Résumé](Ayush_Kamath_Resume.pdf) · 📍 Northern Virginia

---

## 🎧 Featured project: [Sonically](https://github.com/ayush-kamath02/Sonically)
**A mood-based music recommendation web app** · Team project · Sep 2026 – Dec 2026

Describe how you feel, like *"late night drive after a long week"*, and Sonically recommends songs that match. **I built the AI recommendation backend on AWS:**

- **AWS Bedrock knowledge base:** built the knowledge base of songs, with valence, energy and mood scores, that the app searches to find matches.
- **AWS Lambda:** set up the Python Lambda function behind the API Gateway `/recommend` route. It turns a user's mood text into a list of songs by searching the knowledge base and asking a Bedrock model to choose.
- **Prompt engineering:** steered the model toward accurate and creative picks. It first estimates target valence and energy for the mood, then picks songs from the closest matches and explains each choice in validated JSON.
- **Ranking and personalization:** ranked search results by how close each song's audio features are to the mood's targets, and merged each user's saved taste profile from DynamoDB into the prompt.

```
Mood text → API Gateway → [Lambda] → [Bedrock knowledge base] → [Bedrock model + prompts] → Song cards
                           └──────────────── the parts I built ────────────────┘
```

---

## 💼 Experience

**AI Intern · South Asian Business Council of Virginia (SABCVA)** · Herndon, VA · Jun 2026 – Aug 2026
- With my team, built an **AI-powered résumé reader** that reviews a résumé, recommends changes, and suggests better formats.
- Added **job and internship matching** that gives users a list of openings that fit their skills.
- Used **AWS Bedrock** for the AI analysis and recommendations, and **Amazon CloudFront** to deliver the web app.
- Completed the program's training in AI, innovation and teamwork, and its community service requirements. ([Certificate](certificates/SABCVA_AI_Internship_Certificate.jpg))

**Digital Intern · Voya Financial** · Remote · May 2022 – Aug 2022
- Worked on a Java backend service that accessed a remote database and its caching layer; built a system to clear and rebuild caches.
- Developed an admin landing page that significantly reduced the time spent clearing caches by hand.
- Built a front-end JavaServer Page from scratch using HTML and the JSP framework.

**Tutoring Specialist II · PassCS** · Fairfax, VA · Mar 2022 – Dec 2023
- Taught Java and Python to college students who were struggling in their programming courses, with customized study plans and goals for each student.


---

## 🛠️ Skills

**Languages**
![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat&logo=openjdk&logoColor=white)
![C](https://img.shields.io/badge/C-A8B9CC?style=flat&logo=c&logoColor=black)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat&logo=javascript&logoColor=black)
![SQL](https://img.shields.io/badge/SQL-4479A1?style=flat&logo=postgresql&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-E34F26?style=flat&logo=html5&logoColor=white)

**Cloud & AI**
![AWS Bedrock](https://img.shields.io/badge/AWS_Bedrock-232F3E?style=flat&logo=amazonwebservices&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS_Lambda-FF9900?style=flat&logo=awslambda&logoColor=white)
![API Gateway](https://img.shields.io/badge/API_Gateway-FF4F8B?style=flat&logo=amazonapigateway&logoColor=white)
![CloudFront](https://img.shields.io/badge/CloudFront-8C4FFF?style=flat&logo=amazonwebservices&logoColor=white)
![DynamoDB](https://img.shields.io/badge/DynamoDB-4053D6?style=flat&logo=amazondynamodb&logoColor=white)
![Prompt Engineering](https://img.shields.io/badge/Prompt_Engineering-6E40C9?style=flat)

**Tools & frameworks**
![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat&logo=github&logoColor=white)
![JSP](https://img.shields.io/badge/JSP-007396?style=flat&logo=openjdk&logoColor=white)
![JetBrains](https://img.shields.io/badge/JetBrains-000000?style=flat&logo=jetbrains&logoColor=white)
![Eclipse](https://img.shields.io/badge/Eclipse-2C2255?style=flat&logo=eclipseide&logoColor=white)
![Wireshark](https://img.shields.io/badge/Wireshark-1679A7?style=flat&logo=wireshark&logoColor=white)
![Agile](https://img.shields.io/badge/Agile-0052CC?style=flat)

---

## 🏅 Certifications
- **AWS Certified AI Practitioner**, Amazon Web Services
- **Management Essentials**, Harvard Business School Online
- **AI Internship Program, Certificate of Completion**, South Asian Business Council of Virginia (Aug 2026) · [view](certificates/SABCVA_AI_Internship_Certificate.jpg)

## 🚀 Leadership & activities
- **Software Team Co-Lead, GMU Inventors & Innovations Team** (2021 – 2023): co-led the software group building the team's forest-fire-detecting drone, and served on the executive board of GMU's first hardware hackathon.
- **Co-Chair, Events & Registration, GMU HackOverflow** (2021 – 2023): organized the registration system for all attendees and coordinated workshop hosts.

## 🎓 Education
**George Mason University** · Information Technology, concentration in Database Fundamentals & Programming · GPA 3.4 · Expected December 2026
