<p>
  <img src="./assets/desk.png" width="100%" alt="Abdullah Uzair, AI automation engineer. A retro computer and a sleeping cat overlook Peshawar at sunset.">
</p>

I'm an **AI automation engineer** studying computer science at **UET Peshawar**. I build n8n workflows, AI agents and retrieval-augmented generation (RAG) systems. At Opatrip, my workflow cut month-end invoicing from **about 15 days of manual work to 15 minutes of review**.

I'm open to remote, freelance and contract roles in AI, machine learning and automation.

<p>
  <a href="https://www.linkedin.com/in/abdullah-ai-engineer/"><img src="./assets/linkedin.svg" height="40" alt="LinkedIn"></a>
  <a href="mailto:abdullahuzair066@gmail.com"><img src="./assets/mail.svg" height="40" alt="Email Abdullah"></a>
  <a href="https://github.com/Abdullah-uz007?tab=repositories"><img src="./assets/repos.svg" height="40" alt="Repositories"></a>
</p>

<p>
  <a href="#-featured-projects"><img src="./assets/go-projects.svg" alt="Featured projects" height="32"></a>
  <a href="#-work-experience"><img src="./assets/go-work.svg" alt="Work experience" height="32"></a>
  <a href="#-open-source"><img src="./assets/go-oss.svg" alt="Open source" height="32"></a>
  <a href="#-education"><img src="./assets/go-lab.svg" alt="Education" height="32"></a>
  <a href="#-tools-i-use"><img src="./assets/go-tools.svg" alt="Tools I use" height="32"></a>
</p>

## <img src="./assets/projects.svg" height="36" alt="" align="absmiddle"> Featured projects

Each section shows one thing I can do: build fast, save a business time, solve everyday problems and measure results.

### Build fast: a live app in 90 minutes

<a href="https://github.com/Abdullah-uz007/constellation-builder-day"><img width="100%" src="./assets/constellation.svg" alt="Constellation. First place at Supabase Builder Day Peshawar. Built solo in 90 minutes."></a>

[**Constellation**](https://github.com/Abdullah-uz007/constellation-builder-day) won **first place at Supabase Builder Day Peshawar**. I built it solo in 90 minutes to help people find teammates in a crowded room.

Scan a QR code and pick up to three interests. You appear as a star on a live map, connected to people who share those interests. Tap a star for a conversation starter. [See how the map updates in real time](https://github.com/Abdullah-uz007/constellation-builder-day/blob/master/app/page.tsx).

<br>

---

### Save time: automation for businesses

<a href="https://github.com/Abdullah-uz007/n8n-automations"><img width="100%" src="./assets/automation.png" alt="Automating business bottlenecks. Days of work become one review. A pile of letters goes into a smiling machine and comes out as finished work."></a>

[**Automating business bottlenecks**](https://github.com/Abdullah-uz007/n8n-automations): I find the slow, repetitive work that holds a business up and build automations that do it.

<p>
  <img width="49%" src="./assets/impact-invoicing.png" alt="Month-end invoicing: from 15 days to 15 minutes">
  <img width="49%" src="./assets/impact-photos.png" alt="Catalogue photos: more than 2,000 made in one month">
</p>

**Month-end invoicing went from about 15 days to 15 minutes.** In one run, for four sales platforms, the automation:

1. calculates all invoices of the month
2. writes the monthly report
3. lists the mistakes managers made in their records
4. creates the invoices in QuickBooks after one approval

**More than 2,000 catalogue photos in one month.** People needed about 20 minutes to make ten photos with Gemini. The automation makes, checks and files them on its own, day and night, which saves both time and money.

<br>

---

### Solve everyday problems: two small tools

<table>
<tr>
<td width="50%" valign="top">

<a href="https://github.com/Abdullah-uz007/nod"><img width="100%" src="./assets/nod.svg" alt="Nod, permission prompts for Claude Code and Codex"></a>

[**Nod**](https://github.com/Abdullah-uz007/nod) brings Claude Code and Codex permission requests to a floating card. I can read the command or diff and approve or deny it without switching windows.

</td>
<td width="50%" valign="top">

<a href="https://github.com/Abdullah-uz007/bijli-guard"><img width="100%" src="./assets/bijli.svg" alt="Bijli Guard, electricity alerts by SMS"></a>

[**Bijli Guard**](https://github.com/Abdullah-uz007/bijli-guard): SMS service built to warn families in Pakistan before they cross the 200-unit electricity limit. An AI assistant answers questions from the official rules and shows its source.

</td>
</tr>
</table>

<br>

---

### Measure results: AI agents that test their own work

[**CodeHive**](https://github.com/Abdullah-uz007/codehive): LLM agents that write, test and repair small Python programs in a Docker sandbox. A test step raised the solve rate from 63% to 73% on 30 unseen tasks.

---

<details>
<summary>More projects in AI, machine learning and data analysis</summary>

**AI agents and retrieval**

- [**Agentic Travel Planner**](https://github.com/Abdullah-uz007/agentic-travel-planner): Plans city trips from real travel guides. An AI agent changes plans on request, and code checks every plan.
- [**Emotional Support AI**](https://github.com/Abdullah-uz007/emotional-support-ai-rag) is a FastAPI and Streamlit prototype that adjusts how many notes it retrieves from ChromaDB based on the emotion it detects in a message.

**Machine learning and analytics**

- [**Higgs boson classification**](https://github.com/Abdullah-uz007/higgs-boson-classification) compared a Keras neural network with XGBoost. The network reached 84.0% accuracy and a ROC AUC of 0.909.
- [**Earthquake and tsunami classification**](https://github.com/Abdullah-uz007/earthquake-tsunami-detection) used a random forest to classify historical earthquakes. It reached 93.6% accuracy and a tsunami F1 score of 0.92.
- [**Image segmentation**](https://github.com/Abdullah-uz007/point-supervised-segmentation) used at most 50 labeled pixels per image to train a U-Net. It reached 0.93 mean IoU on synthetic remote sensing images.
- [**Multi-store sales dashboard**](https://github.com/Abdullah-uz007/multi-store-sales-dashboard) compares weekly sales across 45 stores and 81 departments in Power BI.

</details>

## <img src="./assets/work.svg" height="36" alt="" align="absmiddle"> Work experience

### <img src="./assets/opatrip.png" height="23" alt="" align="absmiddle"> Opatrip · AI Automation Engineer

*July – November 2026 · Freelance, remote*

- **Invoicing.** I built a 145-step n8n workflow that combined bookings from four marketplaces. A reviewer could approve the invoices in one click before the workflow wrote them to QuickBooks Online.
- **Image production.** I used Claude and Gemini to generate, check and file marketing images. The pipeline saved the team **about 100 hours of photography a month**.

<details>
<summary>How I handled failures and duplicate invoices</summary>

Both workflows ran on a schedule. I prevented overlapping runs, added retries and made repeated writes safe so a retry wouldn't create a second invoice. More than 87,000 offline checks caught over 20 defects in the invoicing workflow.

</details>

### <img src="./assets/database.svg" height="23" alt="" align="absmiddle"> Afkar Tech · AI Engineer

*July – August 2026 · Remote*

I built a risk management platform with **React, FastAPI and PostgreSQL**. Teams could investigate cases, monitor risk indicators and manage models from draft through deployment. I kept each organization's data separate and wrote SQL views to calculate risk indicators across roughly **8,700 payroll records from 60 employers**.

### <img src="./assets/star.svg" height="23" alt="" align="absmiddle"> Sukrat AI · Product Development & AI Intern

*May – July 2026 · Hybrid*

I worked on Sukrat's AI study tutor and [**CSS NorthStar**](https://cssnorthstar.pk/), a tool for choosing exam subjects. In NorthStar's prompt sandbox, I fixed blank candidate cards and restored subject suggestions when student profiles had missing fields. I also helped test prompts and third-party API integrations.

## <img src="./assets/oss.svg" height="36" alt="" align="absmiddle"> Open source

<img src="./assets/elara.png" width="26" alt="" align="absmiddle"> **[Project Elara](https://elaraproject.org/)** · Two merged contributions

- [**Urdu localization**](https://codeberg.org/elaraproject/website/pulls/45) · I translated all 36 website pages and 33 interface strings, added right-to-left layouts and verified that every Urdu page built correctly.
- [**Neural network tutorial**](https://codeberg.org/elaraproject/elara-handbook/pulls/94) · I wrote a runnable NumPy example that learns to approximate sin(πx) and verified that all 81 handbook pages built with code execution enabled.

<img src="./assets/imagine.png" width="23" alt="" align="absmiddle"> **[ImagineArt](https://github.com/imagine-art/CreativeWorkshop-for-Agents/pulls?q=is%3Apr+author%3AAbdullah-uz007)** · Submitted pull requests

I proposed two tools for CreativeWorkshop for Agents that [extract slides from a recorded talk](https://github.com/imagine-art/CreativeWorkshop-for-Agents/pull/1208) and [turn a table into a project timeline](https://github.com/imagine-art/CreativeWorkshop-for-Agents/pull/1209).

## <img src="./assets/lab.svg" height="36" alt="" align="absmiddle"> Education

**B.Sc. Computer Science · UET Peshawar** · Expected 2028

- **AI Co-Lead, Computer Cell Society** · October 2025 – November 2026. I co-organized project showcases and competitions where students demonstrated their work.
- **University lab** · For [RoutineMate](https://github.com/adotak/RoutineMate), a Flutter app, I added Cloud Firestore sync, weekly progress tracking and reminders for routines, deadlines and focus sessions.

**Certifications** · [Data Science & AI Bootcamp, atomcamp](https://credsverse.com/credentials/65756ccb-92bd-4b93-8bad-fdb540e14cb8) · [AI Fundamentals, Google via Coursera](https://www.coursera.org/account/accomplishments/verify/A1GKTBG16XOV)

## <img src="./assets/tools.svg" height="36" alt="" align="absmiddle"> Tools I use

<p>
  <a href="https://www.python.org/"><img src="./assets/tool-python.svg" alt="Python" title="Python" width="46"></a>
  <a href="https://n8n.io/"><img src="./assets/tool-n8n.svg" alt="n8n" title="n8n" width="46"></a>
  <a href="https://www.langchain.com/"><img src="./assets/tool-langchain.svg" alt="LangChain" title="LangChain" width="46"></a>
  <a href="https://claude.ai/"><img src="./assets/tool-claude.svg" alt="Claude" title="Claude" width="46"></a>
  <a href="https://gemini.google.com/"><img src="./assets/tool-gemini.svg" alt="Gemini" title="Gemini" width="46"></a>
  <a href="https://fastapi.tiangolo.com/"><img src="./assets/tool-fastapi.svg" alt="FastAPI" title="FastAPI" width="46"></a>
  <a href="https://www.postgresql.org/"><img src="./assets/tool-postgresql.svg" alt="PostgreSQL" title="PostgreSQL" width="46"></a>
  <a href="https://supabase.com/"><img src="./assets/tool-supabase.svg" alt="Supabase" title="Supabase" width="46"></a>
  <a href="https://www.typescriptlang.org/"><img src="./assets/tool-typescript.svg" alt="TypeScript" title="TypeScript" width="46"></a>
  <a href="https://flutter.dev/"><img src="./assets/tool-flutter.svg" alt="Flutter" title="Flutter" width="46"></a>
  <a href="https://pytorch.org/"><img src="./assets/tool-pytorch.svg" alt="PyTorch" title="PyTorch" width="46"></a>
  <a href="https://www.docker.com/"><img src="./assets/tool-docker.svg" alt="Docker" title="Docker" width="46"></a>
</p>

I also work with SQL, LangGraph, scikit-learn, TensorFlow, XGBoost, React, Redis and Power BI.

---

**Have a workflow you'd like to automate?** [Email me](mailto:abdullahuzair066@gmail.com) or [connect on LinkedIn](https://www.linkedin.com/in/abdullah-ai-engineer/).
