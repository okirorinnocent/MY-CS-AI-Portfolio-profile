# Innocent Okiror — CS & AI Portfolio

A personal portfolio for **Innocent Okiror**, a Computer Science student and AI/ML enthusiast. Built with Python and Streamlit to showcase projects, skills, education, and ways to get in touch.

## Features

- Featured projects with search and category filters
- About, education, skills, and learning sections
- Responsive light and dark themes
- GitHub profile statistics and social links
- CV download
- Optional Supabase-powered guestbook and contact form

## Tech stack

- Python 3.10+
- Streamlit
- Pandas and Requests
- Supabase (optional, for guestbook and contact submissions)

## Run locally

1. Clone the repository and enter its directory:

   ```bash
   git clone https://github.com/okirorinnocent/my-profile.git
   cd my-profile
   ```

2. Create and activate a virtual environment, then install dependencies:

   ```bash
   python -m venv .venv
   source .venv/bin/activate  # Windows: .venv\Scripts\activate
   pip install -r requirements.txt
   ```

3. Start the app:

   ```bash
   streamlit run app.py
   ```

## Optional Supabase setup

The portfolio itself runs without Supabase. To enable the guestbook and contact form, add your Supabase credentials to `.streamlit/secrets.toml`:

```toml
SUPABASE_URL = "your-supabase-project-url"
SUPABASE_KEY = "your-supabase-anon-key"
```

Configure the Supabase `guestbook` and `contact_messages` tables and their access policies for the fields used by the app. Keep credentials out of source control; configure the same values in your Streamlit deployment's secrets settings.

## Deployment

Deploy the repository with [Streamlit Community Cloud](https://share.streamlit.io/), set `app.py` as the entry point, and add the optional Supabase secrets if you want submissions enabled.
