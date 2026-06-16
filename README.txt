SHEHaven Bedding - Stock Acquisition Cost Build

Upload these files to the root of your GitHub repo:

app.py
requirements.txt
runtime.txt
README.txt

Streamlit secret required:
SUPABASE_DB_URL = "your Supabase connection string"

Changes in this build:
- Stock value is now treated and labelled as Cost of Acquiring Current Stock.
- Dashboard shows Stock Acquisition Cost This Month.
- Estimated Profit This Month now uses:
  Paid Sales This Month - Expenses This Month - Stock Acquisition Cost This Month
- Credit balances are still excluded from profit until paid.
- Added a Stock Acquisition Cost Report based on Stock In movements.

After upload:
1. Commit changes in GitHub.
2. Go to Streamlit.
3. Reboot app.
