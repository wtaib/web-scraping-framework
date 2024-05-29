<p align="center">
  <img src="https://github.com/Walid-Taib/web-scraping-framework/blob/main/NGISearch_Sticler.png" widh="200" height="200" />
</p>
<h2 align="center">HeReFaNMi NGI Search project</h2>
<p align="center">
    Health-Related Fake News Mitigation
    <br />
    <a href="https://github.com/Walid-Taib/web-scraping-framework/blob/main/documentation.pdf"><strong>Explore the docs </strong></a>
    <br />
    <br />
    <a href="http://localhost:3000/">View Demo</a>

 
</p>
<h3>HeReFaNMi 🚀</h3>

HeReFaNMi  is one of ten <a href="https://www.zdnet.fr/blogs/l-esprit-libre/ngi-search-la-commission-europeenne-finance-dix-logiciels-open-source-de-recherche-39960000.htm"> NGI search</a> project stands for Health-Related Fake News Mitigation. It's an AI-beased system designed to detect and identify fake news related healthcare.
The proposed system will use continuous learning to distinguish between fake news and real news. Current NLP techniques for detecting fake news have limitations, as most rely on supervised learning. The proposed system aims to overcome these limitations by continuously updating the knowledge base with emerging events.

<h3>Automatic web scraping framework 🚀</h3>
<p>As part of this project, we developed an automatic web scraping framework that will automatically scrape data from various online sources. Currently, we are utilizing 8 credible platforms:
  <li><a href="https://www.cdc.gov/">  CDC (Centers for Disease Control and Prevention)</a>:  The CDC is the national public
health agency of the United States, operating under <B> the Department of Health and Human
Services </B>. Headquartered in Atlanta, Georgia and it provides authoritative information on various
health-related topics.
</li>
<li><a href="https://www.nhs.uk/">NHS (National Health Service) </a>: The NHS is a <B> government-funded healthcare platform in the United Kingdom </B>. Established in 1948, it provides comprehensive medical services to residents, primarily financed through taxation and It operates under the oversight of government health departments in England, Scotland, Wales, and Northern Ireland, offering healthcare that is largely free at the point of use.</li>

  <li>
   <a href="https://medlineplus.gov/"> MedlinePlus </a>: It is a government-operated online health information platform provided by the National Library of Medicine, a division of the National Institutes of Health (NIH) in the United States. It offers a vast array of reliable and up-to-date health information to empower individuals in making informed decisions about their well-being.
  </li>

  <li><a href="https://www.statnews.com/ ">STAT News</a>: It is a credible source of health and medical news due to its commitment to accuracy, thorough reporting, and transparency. With seasoned professionals in health journalism, the company ensures expertise in covering complex topics. Rigorous fact-checking and in-depth analysis further enhance credibility, while transparent sourcing allows readers to verify information. Recognition and awards within the healthcare industry also validate STAT News' reputation for quality journalism.</li>

  <li><a href="https://www.medpagetoday.com/">MedPage Today </a>: It is a reputable online news source dedicated to providing healthcare professionals with up-to-date medical news and information. It covers a wide range of topics, including clinical research, medical guidelines, healthcare policy, and professional development. MedPage Today is known for its rigorous reporting, evidence-based content, and contributions from experts in the field. It is considered credible due to its commitment to accuracy, transparency, and adherence to journalistic standards.</li>

  <li><a href="https://www.webmd.com/">WebMD </a>: It is a leading source for trustworthy and timely health and medical news and information providing credible health information. The Medical Team collaborates with over 100 doctors and health experts nationwide, ensuring that its content is accurate, up-to-date, and promotes healthier living.</li>
  <li ><a href="https://www.news-medical.net/">News Medical </a> : It is a trusted online platform focused on life sciences, medical, and healthcare news. It provides reliable information, articles, and resources covering various aspects of life sciences, including research, developments, and innovations in the field. News Medical is considered credible due to its commitment to accuracy, evidence-based reporting, and contributions from experts in the life sciences community. The platform aims to educate and inform readers about the latest advancements and discoveries in life sciences and healthcare.</li>
</p>

This repository houses the codebase for Automatic web scraping to scrape news related to healthcare from online sources.

## Features:


```
 web-scraping-framework/
 ├── Backend/ --- Holds the backend code responsible for server-side logic and data interactions.
 |    ├── DQL.py  --- Contains the adapted DDQL implementation.
 |    └── MLP.py --- The neural network structure used for the DDQL agent.
 | 
 ├── clientFL/ --- Defining the FL client class. 
 ├── data_division/ --- Creating and storing different non-iid data divisions.
 |    ├── MobiAct/MobiAct_divisions.py  --- Script for creating the MobiAct divisions.
 ├── data_manipulation/ --- Enabling the creation of structured non-iid data divisions among the clients for CIFAR-10 and MNIST. 
 ├── data_preprocessing/ --- Contains a script that pre-processes MobiAct data.
 ├── models/ --- Contains the different neural networks used for each dataset.
 └──serverFL/
      ├── Server_FAVOR.py  --- Contains the FAVOR implementation.
      ├── Server_FLASHRL.py  --- Contains the **FLASH-RL** implementation.
      └── Server_FedProx.py --- Contains the FedProx and FedAVG implementation.
```

The repository is organized as follows:
**`documenation.pdf`** the file contains the documenation framework
**`frontend/`**: Contains all frontend code for the user interface.

* **`components/`**: Holds your source code for the frontend application.
    * **`App.js`**: The main entry point for your frontend application.
    * **`components/`**: Contains reusable UI components for your application.
        * **`Main.js`**: An example component file


**Backend/**: Holds the backend code responsible for server-side logic and data interactions.
* **server.py**: The main entry point for the backend server.
* **requirements.txt**:file lists the project's backend dependencies.
* **`components/`**: This directory contains the main functionality of the backend
    * **`clean.py`**: A script for data cleaning and preprocessing.
    * **`visualize.py`**: A script for data visualization.
* **`router/`**: Contains all scripts for scraping data from external sources.
    * **`scraper_1.py`**: script for scraping data from external source



## Getting Started

### Prerequisites

Before you begin, ensure you have the following tools installed on your development machine:

- A code editor or IDE of your choice (e.g., Visual Studio Code, Sublime Text)
- Node.js and npm (or yarn) for frontend development (https://nodejs.org/en)
- Python 3 for backend development with Flask (https://www.python.org/downloads/)
- Git for version control (https://git-scm.com/downloads)

### Development Setup

1. **Clone the repository:**

   Use Git to clone this repository from your GitHub account.

2. **Navigate to the project directory:**

   Use your terminal or command prompt to navigate to the newly cloned repository directory.

3. **Install frontend dependencies:**

   Go to the `frontend` directory and run the appropriate command (e.g., `npm install` or `yarn install`) to install the necessary frontend libraries.

4. **Set up backend environment:**

   Go to the `Backend` directory and run the appropriate command `pip install requirements.txt` to install the necessary backend libraries.

## Running the Application

### Frontend

1. **Start the development server:**

   This typically involves running a command `npm start` in the `frontend` directory. The server will launch the frontend application in your web browser, usually accessible at `http://localhost:3000` (or a different port depending on your setup).

### Backend

1. **Start the backend server:**

   This typically involves running a specific file by `python server.py` in the `backend` directory. The backend server will typically listen on a specific port (e.g., `http://localhost:3001`). Consult the  backend framework's documentation for details.


