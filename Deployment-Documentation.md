# Download Project

Download the latest release from the following link. Go to the `.zip`:

[Find Zip Here](https://github.com/CarlosC21/soccer_player_tracker_forecaster/releases/tag/v1.0.0)

# Extract the Program 

Extract all and choose folder for contents.

# Run Project in Visual Studio Code

1. Paste Earnings Call in:
* Earnings_Call_Analyzer/data/transcripts 
* Use same .txt file present
* Follow format: ticker_quarter_month_day_year.txt

2. Provide Earnings Day with respective Ticker in:
* Earnings_Call_Analyzer/data/earnings_dates.csv

3. To Execute scripts change directory to:
* `cd to Earnings_Call_analyzer`
* execute `python src\enhanced_parse_transcripts.py`
* execute `python src/price_data_collector.py`
* execute `python src/sentiment_transcript.py`
* execute `python src\generate_pdf.py`

4. Final Report PDF generated in root: final_report.pdf
* Open in File Explorer to Analyze Results