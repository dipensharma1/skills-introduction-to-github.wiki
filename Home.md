Welcome to the skills-introduction-to-github wiki!Args:
    city (str): The name of the city.
    api_key (str): Your OpenWeatherMap API key.

Returns:
    dict: The weather forecast data.
"""
base_url = "http://api.openweathermap.org/data/2.5/weather"
params = {
    "q": city,
    "appid": api_key,
    "units": "metric"  # Use "imperial" for Fahrenheit
}
response = requests.get(base_url, params=params)
if response.status_code == 200:
    return response.json()
else:
    print(f"Error: Unable to fetch weather data (Status Code: {response.status_code})")
    return None
