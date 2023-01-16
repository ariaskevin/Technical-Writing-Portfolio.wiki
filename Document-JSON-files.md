# One day's forecast
Describes the weather forecast for one day.


## Sample JSON response

```
{
 "date": "2015-09-01",
 "description": "sunny",
 "maxTemp": 22,
 "minTemp": 20,
 "windSpeed": 12,
 "danger": false
}
```
## Headers
| Element | Description | Type | Notes |
| --- | --- | --- | --- |
| **date** | The date of the forecast | string | Format is YYYY-MM-DD. |
| **description** | Text description of the weather | string | Values can be: "sunny", "overcast", "partly cloudy", "raining", and "snowing". |
| **maxTemp** | The maximum temperature for the date | number | In degrees Celsius. |
| **minTemp** | The minimum temperature for the date | number | In degrees Celsius. |
| **windSpeed** | The wind speed | number | In kilometers per hour. |
| **danger** | The possibility of dangerous event due to the weather | boolean | True if the weather conditions are dangerous; otherwise, false. |
