# ShowTrackr - Detailed Setup Guide

This guide provides detailed instructions for setting up the ShowTrackr application on your local machine.

## Prerequisites

1.  **Python:** You need Python installed. Version 3.13 or newer is recommended.
    - **Check Installation:** Open your terminal or command prompt and type `python --version` or `python3 --version`.
    - **Download:** If you don't have Python or need a newer version, download it from the official website: [python.org/downloads/](https://www.python.org/downloads/)
    - **Installation Note:** During installation (especially on Windows), ensure you check the box that says **"Add Python X.Y to PATH"**.
2.  **Git (Optional):** Required only if you want to clone the repository directly. You can download the code as a ZIP file otherwise. [git-scm.com/downloads](https://git-scm.com/downloads)

## Getting the Code

Choose one of the following methods:

**Method A: Using Git (Recommended for updates)**

1.  Open your terminal or command prompt.
2.  Navigate to the directory where you want to store the project.
3.  Clone the repository:
    ```bash
    git clone https://github.com/Exonymos/showtrackr-web.git
    ```
4.  Change into the project directory:
    ```bash
    cd showtrackr-web
    ```

**Method B: Downloading ZIP**

1.  Go to the GitHub repository: [github.com/Exonymos/showtrackr-web](https://github.com/Exonymos/showtrackr-web)
2.  Click the green "<> Code" button.
3.  Select "Download ZIP".
4.  Extract the downloaded ZIP file to a location of your choice.
5.  Open your terminal or command prompt and navigate into the extracted folder (e.g., `cd path/to/showtrackr-web-main`).

## Setup Steps

These steps assume you are in the project's root directory (`showtrackr-web`) in your terminal.

**1. Create and Activate Virtual Environment (Highly Recommended)**

A virtual environment keeps the project's dependencies separate from your global Python installation.

- **Create:**

  ```bash
  python -m venv .venv
  ```

  (If `python` doesn't work, try `python3`)

- **Activate:**

  - **Windows (Command Prompt):** `.\.venv\Scripts\activate.bat`
  - **Windows (PowerShell):** `.\.venv\Scripts\Activate.ps1`
    (If you get an execution policy error, run PowerShell as Administrator and execute: `Set-ExecutionPolicy RemoteSigned -Scope CurrentUser`. Then try activating again.)
  - **macOS / Linux (Bash/Zsh):** `source .venv/bin/activate`

  You should see `(.venv)` at the beginning of your terminal prompt after activation.

**2. Install Dependencies**

Ensure your virtual environment is active. Then run:

```bash
pip install -r requirements.txt
```

This command reads the `requirements.txt` file and installs all the necessary Python libraries (Flask, SQLAlchemy, HTMX, etc.) into your virtual environment.

**3. Configure Environment Variables (`.env` file)**

The application needs a secret key for security. This is stored in a `.env` file within the `data/` directory.

- **Navigate to `data/`:** If the `data` directory doesn't exist, create it (`mkdir data`).
- **Create `.env`:** Create a file named exactly `.env` (note the leading dot) inside the `data/` directory.
- **Add Content:** Copy and paste the following into the `.env` file:

  ```dotenv
  # data/.env
  # --- IMPORTANT: REPLACE WITH YOUR OWN SECRET KEY ---
  SECRET_KEY='YOUR_SUPER_SECRET_KEY_HERE'

  # --- Default Flask Settings (Usually no need to change) ---
  FLASK_APP=src/watchlist
  FLASK_DEBUG=True # Set to False for slightly better performance if not debugging

  # --- Database Location (Usually no need to change) ---
  DATABASE_URL=sqlite:///../data/database.db
  ```

- **Generate Secret Key:** Replace `'YOUR_SUPER_SECRET_KEY_HERE'` with a strong, random key. You can generate one using Python in your terminal:
  ```bash
  python -c "import secrets; print(secrets.token_hex(24))"
  ```
  Copy the output and paste it between the single quotes for `SECRET_KEY=`.
- **Security:** The `.gitignore` file is configured to prevent the `data/` directory (including `.env` and your database) from being accidentally committed to Git. **Never share your `.env` file or commit it to version control.**

**Alternative: Using Setup Scripts (Optional)**

The project includes convenience scripts (`setup.sh` for Linux/macOS, `setup.bat` for Windows) that attempt to automate steps 1 and 2 (creating the venv and installing requirements).

- **Linux/macOS:**
  ```bash
  chmod +x setup.sh  # Make executable (only need to do once)
  ./setup.sh
  ```
- **Windows:**
  ```bash
  .\setup.bat
  ```

After running the setup script, **you still need to perform Step 3 (Configure `.env`) manually.** Remember to activate the virtual environment (`source .venv/bin/activate` or `.\.venv\Scripts\activate`) before running the application if the setup script doesn't leave it active.

---

Setup is complete! You can now proceed to [Running the Application](./running.md).
