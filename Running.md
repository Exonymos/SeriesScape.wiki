# ShowTrackr - Running the Application

After completing the [Setup Guide](./setup.md), follow these steps to run ShowTrackr.

There are two main ways to run the application: using the provided convenience scripts or executing the individual commands manually.

## Option 1: Using the Run Scripts (Recommended)

The project includes scripts (`run.sh` for Linux/macOS, `run.bat` for Windows) to simplify the startup process. These scripts typically handle:

- Activating the virtual environment.
- Applying any pending database migrations (`flask db upgrade`).
- Starting the Flask development web server.

1.  **Navigate:** Open your terminal or command prompt and navigate to the project's root directory (`showtrackr-web`).
2.  **Run the Script:**
    - **Linux/macOS:**
      ```bash
      # Ensure the script is executable (only need to do once)
      chmod +x run.sh
      # Run the script (activates venv, runs migrations, starts server)
      ./run.sh
      ```
    - **Windows:**
      ```bash
      # Run the batch script (activates venv, runs migrations, starts server)
      .\run.bat
      ```

You should see output indicating that migrations are being checked/applied and that the Flask development server is starting. It will usually display an address like `http://127.0.0.1:5000/`. Proceed to Step 4.

## Option 2: Running Individual Commands Manually

If you prefer to run the steps individually or if the scripts encounter issues, follow these commands:

**1. Activate Virtual Environment**

Ensure your virtual environment is active. If not:

- **Navigate:** Open your terminal or command prompt and navigate to the project's root directory (`showtrackr-web`).
- **Activate:**
  - **Windows (Command Prompt):** `.\.venv\Scripts\activate.bat`
  - **Windows (PowerShell):** `.\.venv\Scripts\Activate.ps1`
  - **macOS / Linux (Bash/Zsh):** `source .venv/bin/activate`

You should see `(.venv)` at the beginning of your prompt.

**2. Apply Database Migrations**

This step ensures your database schema matches the application's models. It's safe to run even if no changes are needed.

- **Set `FLASK_APP` Environment Variable (if not set by `.env`):**

  - Windows (PowerShell): `$env:FLASK_APP="src/watchlist"`
  - Windows (cmd): `set FLASK_APP=src/watchlist`
  - macOS/Linux: `export FLASK_APP="src/watchlist"`
    _(Note: The `create_app` function now loads `.env`, so explicitly setting `FLASK_APP` here might only be necessary if `.env` loading fails or for direct `flask` command use outside the run scripts)._

- **Run Upgrade Command:**
  ```bash
  flask db upgrade
  ```
  You should see output indicating the database schema is up-to-date or showing migration steps being applied.

**3. Start the Flask Development Server**

This command starts the local web server.

```bash
flask run
```

_(Ensure `FLASK_APP` is set as described in step 2, or rely on the `.env` file being loaded by Flask)._

The terminal will display output similar to this:

```
 * Serving Flask app 'src/watchlist'
 * Debug mode: on
WARNING: This is a development server. Do not use it in a production deployment. Use a production WSGI server instead.
 * Running on http://127.0.0.1:5000
Press CTRL+C to quit
```

**4. Access ShowTrackr**

Open your web browser (like Chrome, Firefox, Edge, Safari) and navigate to the address provided in the terminal, which is typically:

**[http://127.0.0.1:5000](http://127.0.0.1:5000)**

You should now see the ShowTrackr application interface.

**5. Stopping the Application**

To stop the web server:

1.  Go back to the terminal window where the application is running (`flask run` or the run script).
2.  Press `Ctrl + C`.

You might need to press it a couple of times. The server will shut down, and you'll return to your normal terminal prompt. Remember to deactivate your virtual environment if you're finished (`deactivate`).
