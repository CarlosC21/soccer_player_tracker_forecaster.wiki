# Download Project

Download the latest release from the following link. Go to the `.zip`:

[Find Zip Here](https://github.com/CarlosC21/soccer_player_tracker_forecaster/releases/tag/v1.0.0)

# Extract the Program 

Extract all and choose folder for contents.

# Run Project in Visual Studio Code

1. Activate Virtual Environment
* Go to `soccer-tracker\backend` and use command `.\venv\Scripts\activate`

2. Run backend from root `soccer-tracker`
* `uvicorn backend.main:app --reload`

3. Run frontend from `soccer-tracker\frontend`
* use command `npm start`

4. Frontend should run on `http://localhost:3000/`

5. Backend should run on `http://127.0.0.1:8000/docs`
* docs allows you to test all CRUD functionalities with Swagger UI

4. Test Project
* Create/Edit/Delete Players
* Go to player details to find stats
* Add/Edit/Delete stats 
* Analyze Predictions for Injuries and Investment Forecast
* Performance Trends
* Scouting Metrics - Compare to Rest of Team