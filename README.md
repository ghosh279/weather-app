# Weather App

A desktop weather app built with Python and PyQt5. Enter a city name to see its current weather from the OpenWeather API.

<img src="screenshot.png" alt="Weather App showing 21°C / 71°F and a clear sky for Los Angeles" width="420" />

## Features

- Search for any city
- Shows the temperature in Celsius and Fahrenheit
- Displays a weather description and a matching icon
- Shows clear error messages for problems like an unknown city or no internet connection

## Setup

Requires Python 3.10 or newer and a free API key from [OpenWeather](https://openweathermap.org/api).

```bash
pip install -r requirements.txt
```

Set your API key as an environment variable.

Windows PowerShell:

```powershell
$env:OPENWEATHER_API_KEY = "your_api_key"
```

macOS or Linux:

```bash
export OPENWEATHER_API_KEY="your_api_key"
```

## Run

```bash
python main.py
```
