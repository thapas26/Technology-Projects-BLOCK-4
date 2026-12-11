
# REPORT — Environmental Impacts of Data Centres & Digital Platforms

> **Instructions**: Work in **pairs**. Use this template to write your 2–3 page Markdown report. Replace all prompts with your content and delete helper text.

First, choose:
- **One data‑centre operator** (e.g., AWS, Azure/Microsoft, Google, Equinix, Digital Realty, OVH) and
- **One digital platform** (e.g., YouTube, Instagram, Netflix, TikTok, X, or a generative‑AI service).

> Keep claims grounded in the companies’ published reports or reputable analyses. **Link and cite every number.**

---

## 1) Executive summary (≈150 words)
<img width="625" height="323" alt="image" src="https://github.com/user-attachments/assets/e5eace98-e1e6-4611-bd23-4f3b31456411" />


---
Social media such as Instagram now have an immense reach and influence many people's lifestyles in a variety of ways. Many digital creators on Instagram use the platform to inspire their followers to live an environmentally conscious life. In today's throwaway society, Anke Schmidt, lecturer and author, has set herself the goal with her Instagram account Wasteless Hero of raising awareness of the waste of resources and showing ways in which we can reduce our ecological footprint. To this end, Anke Schmidt shares pictures and videos with creative and practical tips on how we can make our everyday lives more sustainable. Environmentally friendly choices are also important in family life. Lea, a mother of three, runs the Family sustainability account, where she presents practical tips and creative ideas for environmentally friendly choices in family life. From toy recycling and DIY projects for children to sustainable recipes for the whole family, the account offers a wealth of ideas on how to make a positive contribution to sustainability as a family. By this way we can improve the impact of this platform against the environment. [1]

## 2) Case A — Data‑centre operator: <Operator name>

### 2.1 What they report (energy, carbon by scope, water)
*Bullet the most recent **quantitative** facts the operator discloses. Include any notes on Scope 1/2/3, renewable/clean‑power strategy, and **water** (e.g., WUE or water‑reduction initiatives). Each item should end with an inline citation link.*

- Example: "Scope 2 (location‑based) trend in region X …" (source)
- Example: "Water reporting / WUE (if published) …" (source)

### 2.2 LB vs MB in practice (2–4 sentences)
*Explain the difference between **location‑based (LB)** and **market‑based (MB)** emissions for electricity, and why LB is the right view for **engineering choices** (region/time). If available, add one sentence referencing your operator’s cloud carbon tooling (e.g., AWS CCFT, Google Carbon Footprint, Azure Carbon Optimisation) and what it shows.*

### 2.3 Risks & trade‑offs (grid & water) (≈1 paragraph)
*Discuss siting/latency vs. carbon trade‑offs and **water** considerations (evaporative vs air/refrigerant cooling; potential **peak‑day water spikes**). Cite at least **two** sources here.*

---

## 3) Case B — Digital platform: <Platform name>

### 3.1 What’s public (policies, metrics)
<img width="706" height="414" alt="image" src="https://github.com/user-attachments/assets/cb1a8836-2cde-485f-89eb-33f509575be0" />

INSTAGRAM "our data centers use while investing in local jobs and 
infrastructure, workforce development, and education 
initiatives designed to benefit the broader community. 
It means working closely with local partners to broaden 
access to the economic opportunities associated with 
our operations, and investing directly through programs 
and grants that support local priorities and help address 
community needs. 
That’s why in the US we recently launched the Future Is 
for Everyone Fund, a $1 billion commitment to provide 
direct support to each US data center community we 
work in. We’re also proud to have launched America’s 
Workforce Academy (AWA), a nationwide program that 
helps participants gain the skills needed for infrastructure 
careers while providing a direct pathway to employment 
after they graduate. 
Supporting our data center communities is about 
more than mitigating impacts. It’s about helping create 
lasting economic opportunity and ensuring the benefits 
of infrastructure investment extend well beyond the 
boundaries of our campuses.
Our Path Forward on Climate Action
At the beginning of the decade, we set our ambitious 
goals: to achieve net zero emissions across our value 
chain and to become water positive in 2030. Our long
term ambitions haven’t changed, but our operating 
environment has. 
When we set our net zero emissions goal, we anticipated 
steady growth, falling clean energy costs, and changes 
in the broader system that would enable progress at 
the pace we envisioned. The reality has been far more 
complex. Demand for AI infrastructure has grown faster 
than almost anyone projected, arriving on a timeline 
measured in quarters rather than decades, and meeting  
it has meant building at a pace and scale the industry  
has never attempted. 
At the same time, while we’ve continued to help  
drive deployment of clean energy and other  
low-carbon solutions, progress hasn’t kept pace with 
the extraordinary growth in infrastructure demand. 
Interconnection queues run years long, permitting 
timelines have not meaningfully shortened, transmission 
buildout lags demand, and supply chains for low-carbon 
fuels, materials, and hardware are still maturing.
Transforming these systems will take time and 
collective effort, which is why we are doing two things 
at once: continuing to invest, innovate, and partner 
at pace, and evolving our pathway to net zero. We are 
re-evaluating our timelines, sequencing, and interim 
milestones — including the 2030 timeframe for our net 
zero emissions goal and our near-term intensity targets 
— so our approach reflects current operating realities 
while keeping progress transparent year over year. 
We will share where this work lands. Please follow our 
sustainability website↗ for updates.
The path forward is complex, and the route may continue 
to evolve, but the outcomes we are working toward 
remain unchanged: to establish a long-term pathway 
to net zero emissions, to restore more water than we 
consume, and to build infrastructure in a way that 
supports surrounding communities and grids.
RACHEL PETERSON
BLAIR SWEDEE"[2]
### 3.2 Operational realities & carbon‑aware opportunities (≈1 paragraph)
The dominant workloads in large data centres are generally video streaming, cloud services, web applications, social media, and AI processing (training and inference). Video streaming and other online services generate continuous, user-driven demand, while AI inference processes requests in real time. AI model training and background analytics are more flexible because they do not usually require immediate responses. ENTSO-E (2026) identifies web services, content delivery networks, video streaming, and AI as significant data-centre workloads. [3]

### 3.3 Water awareness (3–5 sentences)
<img width="864" height="672" alt="image" src="https://github.com/user-attachments/assets/84ac2661-4fba-409e-b88e-f1233850244f" />

<img width="702" height="403" alt="image" src="https://github.com/user-attachments/assets/4fb77bdb-3aaf-427d-b211-50d1f4e0d23c" />

<img width="647" height="376" alt="image" src="https://github.com/user-attachments/assets/89431084-3612-4b85-a107-8db6c8e02c33" />


<img width="916" height="502" alt="image" src="https://github.com/user-attachments/assets/9163738d-1627-4278-b169-ee69c09dbc9a" />



Water usage and WUE implications
Meta operates its own data centres, meaning that water consumption for cooling and other operational activities is an important environmental consideration. This is particularly relevant for facilities located in water-stressed regions, where increased demand during hot weather can put additional pressure on local water supplies.

According to Meta's 2026 Sustainability Report, its data centre Water Usage Effectiveness (WUE) improved to 0.14 L/kWh in 2025, representing a 26% improvement compared with 2024. However, Meta's total data centre water withdrawal increased to approximately 1,145 million US gallons in 2025, compared with 1,094 million gallons in 2024. Furthermore, approximately 386 million gallons were withdrawn from areas classified as having high or extremely high baseline water stress [1].

Peak-day implications: During heatwaves and periods of drought, data centres may require additional cooling, potentially increasing water demand when local water resources are already under pressure. Annual WUE figures alone do not reveal these short-term pressures. Therefore, it is important to consider both average water efficiency and peak-day water consumption.

What should be reported: Meta should ideally disclose:
- Annual and peak-day WUE for individual data centre locations.
- Monthly water withdrawal and consumption, particularly during summer and drought periods.
- The percentage of water sourced from high- and extremely high-water-stress regions.
- The proportion of cooling water obtained from recycled or reclaimed sources.
- Local water availability and the impact of data centre operations on surrounding communities.
Overall, although Meta demonstrates improvements in water efficiency, reporting more detailed location-specific and peak-day water data would provide a clearer understanding of its environmental impact and the pressure its data centres may place on water-stressed communities.[4]

## 4) Two concrete recommendations (≈150–200 words total)
- **For the operator**:<img width="716" height="510" alt="image" src="https://github.com/user-attachments/assets/fa0077af-319a-4dc5-bd84-9b46cbd9cb8e" />

-
- AWS should expand its region-level location-based (LB) emissions reporting in 2026, allowing customers to identify the carbon intensity of electricity used in each data centre region and make more informed workload-placement decisions. It should also publish monthly and peak-day WUE figures for individual regions, particularly those experiencing high water stress, and accelerate the use of recycled water and water-efficient cooling technologies. These actions are feasible because AWS already reports regional WUE and achieved a global WUE of 0.12 L/kWh in 2025. [5]
- **For the platform**:
-<img width="498" height="271" alt="image" src="https://github.com/user-attachments/assets/6dd365fd-ed33-4299-a629-72a9379585e3" />

-   In 2026, Instagram should introduce carbon-aware scheduling for non-urgent background workloads, such as AI model training, content analytics and data backups, shifting them to times or data centre regions with lower electricity carbon intensity. Real-time activities, including Instagram Reels, Stories, uploads and AI-powered recommendations, should remain unaffected to maintain user experience. Meta should also expand transparency by publishing more granular region-level location-based emissions and electricity consumption data, helping users understand the environmental impact of Instagram's growing digital infrastructure.[6] [7]. 
## References (numbered list with links)
*List every source you cited, as a numbered list. Use direct links to official reports or reputable analyses. Example:*  
1. N. Riaz-Ahmed, “Sustainability 2.0: How Instagram accounts raise ecological awareness,” Steinbeis Papier Blog, Aug. 22, 2023. [Online]. Available: https://blog.stp.de/en/sustainability-20-how-instagram-accounts-raise-ecological-awareness. [Accessed: Dec. 11, 2026].
2. Meta Platforms, Inc., 2026 Sustainability Report. [Online]. Available: https://sustainability.atmeta.com/wp-content/uploads/2026/08/Meta-2026-Sustainability-Report.pdf. [Accessed: Dec. 11, 2026].
3. ENTSO-E, Data Centres and the Power System: Expected Trends, Challenges, and Opportunities. May 2026. [Online]. Available: https://eepublicdownloads.blob.core.windows.net/public-cdn-container/clean-documents/Reports/2026/FINAL_ENTSO-E_Data_Centres_260430.pdf
4. Meta Platforms, Inc., 2026 Sustainability Report, 2026. [Online]. Available: https://sustainability.atmeta.com/wp-content/uploads/2026/08/Meta-2026-Sustainability-Report.pdf. [Accessed: Dec. 11, 2026].
5. Amazon Web Services, “AWS Cloud Sustainability,” Amazon Sustainability. [Online]. Available: https://sustainability.aboutamazon.com/products-services/aws-cloud. [Accessed: Dec. 11, 2026].
6. Meta Platforms, Inc., 2026 Sustainability Report, 2026. [Online]. Available: https://sustainability.atmeta.com/wp-content/uploads/2026/08/Meta-2026-Sustainability-Report.pdf.
7. Meta Engineering, “RETINAS: Real-Time Infrastructure Accounting for Sustainability,” Aug. 26, 2024. [Online]. Available: https://engineering.fb.com/2024/08/26/data-infrastructure/retinas-real-time-infrastructure-accounting-for-sustainability.
   
