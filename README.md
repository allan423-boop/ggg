  # Weather App 🌤️

A beautiful, responsive weather application that displays real-time weather information and forecasts for any location in the world.

## Features

- 🔍 **City Search** - Search weather for any city
- 📍 **Geolocation** - Get weather for your current location
- 🌡️ **Current Weather** - Temperature, feels like, humidity, wind speed, pressure, and more
- 📅 **5-Day Forecast** - View weather predictions for the next 5 days
- 📱 **Responsive Design** - Works perfectly on desktop and mobile devices
- 🎨 **Beautiful UI** - Modern gradient design with smooth animations
- ⚡ **No API Key Required** - Uses free Open-Meteo API

## How to Use

1. **Search by City**
   - Enter a city name in the search box
   - Press Enter or click the Search button
   - View current weather and 5-day forecast

2. **Use Your Location**
   - Click the "📍 Use My Location" button
   - Allow browser to access your location
   - See weather for your current position

## Weather Information Displayed

- **Current Conditions**: Temperature, weather description, and emoji icon
- **Feels Like**: Apparent temperature
- **Humidity**: Current humidity percentage
- **Wind Speed**: Current wind speed in m/s
- **Pressure**: Atmospheric pressure in hPa
- **Visibility**: Current visibility in km
- **UV Index**: Simple UV exposure indicator
- **5-Day Forecast**: High/low temperatures and weather conditions

## Technology Stack

- **HTML5** - Structure
- **CSS3** - Styling with gradients and animations
- **JavaScript (ES6+)** - Functionality
- **Open-Meteo API** - Free weather data
- **Geocoding API** - City name to coordinates conversion

## API Used

This app uses the **Open-Meteo API**, which is:
- ✅ Free (no API key required)
- ✅ Open-source and transparent
- ✅ Provides accurate weather data
- ✅ No rate limiting for reasonable usage

[Learn more about Open-Meteo](https://open-meteo.com/)

## Installation

1. Clone the repository:
```bash
git clone https://github.com/allan423-boop/ggg.git
cd ggg
```

2. Open `index.html` in your web browser or serve it with a local server:
```bash
python -m http.server 8000
# or
npx http-server
```

3. Visit `http://localhost:8000` in your browser

## Browser Compatibility

- Chrome/Chromium (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Features in Detail

### Weather Icons
- ☀️ Clear sky
- ⛅ Partly cloudy
- ☁️ Overcast
- 🌫️ Fog
- 🌧️ Rain
- ❄️ Snow
- ⛈️ Thunderstorm

### Responsive Design
The app adapts to different screen sizes:
- **Desktop**: Full featured layout with side-by-side forecast items
- **Tablet**: Adjusted spacing and grid layout
- **Mobile**: Stacked layout for optimal viewing

## Error Handling

- Clear error messages for invalid city searches
- Geolocation permission handling
- Network error management
- User-friendly notifications

## Future Enhancements

- [ ] Weather alerts and warnings
- [ ] Hourly forecast
- [ ] Historical weather data
- [ ] Weather charts and graphs
- [ ] Multiple location bookmarks
- [ ] Local storage for saved cities
- [ ] Air quality index
- [ ] Sunrise/sunset times
- [ ] Weather radar
- [ ] Dark mode theme

## License

This project is open source and available under the MIT License.

## Contributing

Feel free to fork this repository and submit pull requests for any improvements!

---

**Created with ❤️ by allan423-boop**