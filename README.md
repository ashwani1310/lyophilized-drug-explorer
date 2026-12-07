# Lyophilized Drug Explorer

A data pipeline and dashboard for exploring which active and inactive ingredients are used in FDA-listed freeze-dried (lyophilized) drugs. I built it in 2022 as a research assistant at Purdue University.

![Dashboard showing drugs with their active and inactive ingredients](docs/dashboard.png)

## How it works

1. **Collect.** `fda_drugs.py` downloads the openFDA Drugs@FDA dataset and loads it into MongoDB.
2. **Match.** `dailymed.py` looks up each application number in DailyMed and flags the lyophilized drugs, using label titles plus DailyMed searches of the description and dosage-form sections.
3. **Extract.** It then parses each drug's label (SPL XML) for active and inactive ingredients and their strengths.
4. **Explore.** `app.py` serves a Dash app with searchable tables, ingredient counts, and ingredient use over time.

Database writes are bulk upserts, and failed connections are retried.

## Run it

You need Python 3 and a MongoDB server. The host and port are set in `config` (default `localhost:27017`).

```bash
pip install -r requirements.txt
python run.py    # build the database; makes many DailyMed requests, so it takes a while
python app.py    # open http://localhost:8050
```

To skip building the database, restore the May 2022 snapshot from [excipientData](https://github.com/ashwani1310/excipientData).

## Limitations

- The dashboard has no login. Run it locally or put it behind an authenticating proxy.
- There are no automated tests.
- This is a research project from 2022 and is not actively maintained.

Data comes from [openFDA](https://open.fda.gov/) and [DailyMed](https://dailymed.nlm.nih.gov/dailymed/). It is not medical advice.
