# Wallet Worth

**A full-stack subscription manager for understanding recurring expenses and upcoming renewals.**

[**Live Demo**](https://subscription-manager-mu-one.vercel.app/) · [**GitHub Profile**](https://github.com/HugoG10)

Wallet Worth is a personal finance web application built with **Python, Flask, JavaScript, and MongoDB Atlas**. It brings subscription records, recurring spending summaries, and renewal reminders into one dashboard. The project includes an interactive public demo and a signed-in experience with a Plaid bank connection interface.

## Screenshots

### Landing page and interactive demo
Explore the product and experiment with sample subscriptions without creating an account.

![Wallet Worth landing page and demo](screenshots/landing-page.png)

### Subscription overview
Review monthly and annual totals, active plans, reminder counts, upcoming renewals, and category spending.

![Wallet Worth subscription dashboard](screenshots/dashboard.png)

### Renewal reminders
Identify subscriptions that are approaching their configured reminder window or are overdue.

![Wallet Worth renewal reminders](screenshots/reminders.png)

## Features

- **Subscription tracking:** Manage recurring plans and see subscription information in one place.
- **Spending overview:** View monthly and annualized totals and a category-level spending breakdown.
- **Renewal reminders:** Surface upcoming and overdue renewals based on reminder settings.
- **User accounts:** Sign in to access a personalized subscription dashboard.
- **Bank connection interface:** Access a Plaid-based connection flow and bank-related actions. The interface should not be interpreted as a guarantee that all bank-data workflows are available in every environment.
- **Interactive demo:** Try sample plans from the landing page without an account or saved data.

## Tech Stack

| Layer | Technologies |
| --- | --- |
| Backend | Python, Flask |
| Frontend | HTML, CSS, JavaScript |
| Database | MongoDB Atlas |
| Bank connectivity | Plaid |
| Deployment | Vercel |
| Testing | Python `unittest` |
| Development | Git, GitHub, Cursor |

## Architecture

```text
Browser (HTML / CSS / JavaScript)
          |
          v
Flask application (routes and business logic)
          |
          +---- MongoDB Atlas (application data)
          |
          +---- Plaid connection interface
          |
          v
       Vercel deployment
```

The browser presents subscription data and user interactions; Flask handles server-side application logic; MongoDB Atlas stores application records. The deployed site runs on Vercel. The diagram is a high-level overview, not a complete specification of authentication or Plaid data flows.

## Running Locally

> The commands below are a general Flask setup guide. Check the repository's actual entry point, dependencies, and configuration before running.

1. Clone your repository (replace the URL with the actual repository URL):

   ```bash
   git clone https://github.com/HugoG10/wallet-worth.git
   cd wallet-worth
   ```

2. Create and activate a virtual environment:

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # macOS / Linux
   # Windows: .venv\Scripts\activate
   ```

3. Install dependencies, if the project includes `requirements.txt`:

   ```bash
   pip install -r requirements.txt
   ```

4. Configure the environment variables required by the Flask application, MongoDB Atlas, and any enabled Plaid features. Use the exact variable names expected by the source code; **never commit real credentials**.

5. Start Flask using the actual application entry point. For a project whose Flask app is defined in `app.py`, for example:

   ```bash
   flask --app app run
   ```

## Testing

The project uses Python's `unittest` framework for backend validation. If tests follow standard discovery conventions, run:

```bash
python -m unittest discover
```

Adjust the command to match the test directory and project configuration.

## Security and Privacy

- Keep MongoDB connection strings, Plaid credentials, secret keys, and other sensitive settings out of Git history.
- Use environment variables for secrets and add `.env` files to `.gitignore`.
- Use fictional account and bank details in public screenshots and demo content.
- Do not upload real financial statements, customer data, or private logs.
- This is a portfolio project and is not represented as independently security-audited financial software.

## Future Improvements

- Expand automated test coverage and error handling.
- Improve accessibility and mobile usability.
- Enhance spending analytics and reporting.
- Continue hardening authentication and bank-connection workflows.

## Author

**Hugo Guerra-Garcia**  
Computer Science undergraduate · California State Polytechnic University, Pomona  
[GitHub](https://github.com/HugoG10)

---

*Wallet Worth is an independent educational and portfolio project and is not affiliated with any bank or financial institution.*
