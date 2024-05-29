#  Automatic Web Scraping Framework 🚀
<p align="center">
  <img src="https://github.com/Walid-Taib/web-scraping-framework/blob/main/NGISearch_Sticler.png" widh="200" height="200" />
</p>
<h3 align="center">HeReFaNMi NGI Search project</h3>
<p align="center">
    An awesome README template to jumpstart your projects!
    <br />
    <a href="https://github.com/othneildrew/Best-README-Template"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/othneildrew/Best-README-Template">View Demo</a>
    ·
    <a href="https://github.com/othneildrew/Best-README-Template/issues/new?labels=bug&template=bug-report---.md">Report Bug</a>
    ·
    <a href="https://github.com/othneildrew/Best-README-Template/issues/new?labels=enhancement&template=feature-request---.md">Request Feature</a>
 
</p>


The project is known as HeReFaNMi stands for Health-Related Fake News Mitigation funded by NGI-Search. It's an AI-powered system designed to detect and identify fake news articles related healthcare.
<h3>Automatic web scraping framework </h3>
<p>Automatic web scraping framework is a platform to scrape RAW dataset (news and articles related to healthcare) from diverse online sources that can be useed to train large language models. These models are meant to detect fake news specifically in the healthcare domain
</p>

This repository houses the codebase for Automatic web scraping to scrape news related to healthcare from online sources.

## Project Structure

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


