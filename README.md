# LeadScout

I built LeadScout to keep track of local businesses I wanted to research for website projects. Each record brings together the original listing, my notes, the last homepage check and a draft message.

## Run locally

From the project directory, use Python 3.10 or later.

```sh
python -m pip install -r requirements.txt
python -m streamlit run app.py
```

Open the local address printed in the terminal.

## Try it with sample data

Save these fictional entries as `sample.csv`, choose the file in the sidebar and click **Import CSV rows**.

```csv
name,category,location,website,source,status
Harbour Example,bakery,Cork,https://example.org,Sample,New
Meadow Example,florist,Galway,,Sample,New
```

Select **No website listed** to narrow the list to the florist. I use that filter to flag records that need another look. A blank field can simply mean the listing is incomplete.

Open the record, add a note and save the pipeline stage. Switch back to **All** to see both records. You can also import small samples from [OpenStreetMap contributors](https://www.openstreetmap.org/copyright) in six Irish towns and cities. That option needs an internet connection.

## How I built it

I used Streamlit for the dashboard and SQLite for storage. I made the business name and location a unique pair so importing the same row twice leaves my existing notes intact. Two branches with identical names and locations will also count as one record.

The homepage check records the HTTP response and stops at redirects. I review the site myself before drawing conclusions. I also kept sending separate from drafting. The app opens a message in the default email client for review and hides that option when the selected stage is **Do not contact**.

## Data and privacy

The app creates `leads.sqlite3` beside `app.py`. CSV imports process the first 1,000 rows. Exports include all fields for the filtered records, including notes and drafts. Keep the database and exports out of version control. Check source terms, verify recipients and respect opt-outs before contacting anyone.
