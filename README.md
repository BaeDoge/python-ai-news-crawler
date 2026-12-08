# AI News Crawler

[한국어 문서](README.ko.md)

AI News Crawler collects public technology news and developer resources, analyses them with an optional LLM, and produces technology-trend reports in PDF and XLSX formats. The application separates collection, preprocessing, analysis, report generation, and delivery into a repeatable pipeline.

**Demo:** [Watch the demo](https://github.com/user-attachments/assets/89b7d284-a93e-4390-adac-8e9c6647b418)

## Features

- Collects public materials from RSS feeds and the GitHub API.
- Normalises URLs, validates required fields, and removes duplicates.
- Uses an LLM to generate summaries, categories, keywords, and practical application points.
- Ranks and selects items by importance.
- Generates PDF reports, XLSX workbooks, and JSON execution logs.
- Sends reports through configured SMTP or creates an EML file for manual delivery.
- Continues with rule-based fallback insights when an LLM request fails or is unavailable.
- Includes sample data so the Streamlit interface and report format can be reviewed without external source collection.

## Pipeline

~~~text
RSS / GitHub API / Sample Data
             |
             v
          Collector
             |
             v
         Preprocess
  URL normalisation / validation
        / duplicate removal
             |
             v
         LLM Insight
  summary / category / keywords
      / practical relevance
             |
       +-----+------+
       |            |
       v            v
  LLM response   Fallback rules
       |            |
       +------+-----+
              |
              v
        Report Generator
          |     |     |
          v     v     v
         PDF   XLSX  JSON
              |
              v
       Email / EML delivery
~~~

## Technology

- Python
- Streamlit
- Playwright and BeautifulSoup
- Pandas
- ReportLab and openpyxl
- OpenRouter API
- SMTP email delivery

## Requirements

- Python 3.10 or later
- Network access to the configured public sources
- An OpenRouter API key when LLM analysis is enabled
- SMTP settings when sending email directly

## Run the demo

On Linux or macOS:

~~~bash
chmod +x scripts/run_demo.sh
./scripts/run_demo.sh
~~~

The script creates a virtual environment, installs requirements, copies .env.example to .env when needed, and starts the Streamlit application.

Open the local URL printed by Streamlit. In the sidebar, choose Sample Data to review the application without collecting live articles. Enter an OpenRouter API key to enable LLM-based analysis.

## Configuration

Create a local .env file:

~~~dotenv
OPENROUTER_API_KEY=your_api_key
OPENROUTER_MODEL=openrouter/free
~~~

The Streamlit sidebar also allows the API key and model to be entered for the current session.

The active source list is maintained in config/sources.json. SMTP delivery settings are read from environment variables; configure the host, port, credentials, sender, and recipient according to your mail provider.

Never commit API keys, SMTP credentials, or private environment files.

## Output

Each pipeline run creates a timestamped directory under outputs/ containing:

- A PDF technology-trend report
- An XLSX workbook with collected and analysed items
- A JSON run log with source status, pipeline metrics, warnings, and generated insights
- An EML file when email delivery is prepared for manual sending

## Reliability

- URL normalisation and duplicate checks reduce repeated source entries.
- Required-field validation removes incomplete items before analysis.
- Rule-based fallback insights keep report generation available when an LLM call fails, provided usable source data remains.
- Sample records are explicitly identified as demo content and should not be treated as real articles.
- Generated summaries and recommendations should be checked against the linked original sources before operational use.

## Repository layout

~~~text
app.py                  Streamlit application
config/                 Source configuration
public/                 Static assets
scripts/                Demo and utility scripts
src/                    Collection, preprocessing, LLM, reports, and delivery
tests/                  Automated tests
~~~

## License

See the repository's LICENSE file for applicable terms.
