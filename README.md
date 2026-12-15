# Weather Streaming

A serverless weather data pipeline built with Azure Functions and Azure Event Hubs, with reporting in Power BI.

## How it works

1. A timer-triggered Azure Function (`Weather_function_app.py`) runs on a schedule.
2. The function calls a weather API for current conditions, air quality, forecast, and weather alerts.
3. The API key is retrieved from Azure Key Vault using managed identity (`DefaultAzureCredential`), so no secrets are stored in code.
4. Current, forecast, and alert data are flattened into a single JSON event.
5. The event is published to Azure Event Hubs (`weatherstreamingeventhub`) for downstream processing and reporting.
6. `Weatherreport.pbix` contains the Power BI report built on the streamed data.

## Data captured

- Location: name, region, country, latitude, longitude, local time
- Current conditions: temperature, feels-like temperature, humidity, wind speed and direction, pressure, precipitation, cloud cover, UV index, and condition text
- Air quality: CO, NO2, O3, SO2, PM2.5, PM10, US EPA index, and GB DEFRA index
- Forecast: daily maximum and minimum temperature with condition summary
- Alerts: headline, severity, description, and instruction

## Files

- `Weather_function_app.py` - Azure Function that fetches, flattens, and streams weather data
- `Weatherstreamingnotebook.py` - notebook version of the streaming logic
- `Weatherreport.pbix` - Power BI report
- `requirements.txt` - Python dependencies for the Azure Function

## Tech stack

Python, Azure Functions, Azure Event Hubs, Azure Key Vault, managed identity, Power BI
