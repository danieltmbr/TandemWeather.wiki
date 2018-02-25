## Tandem   

### iOS Test Project Challenge


### OpenWeather

Use the OpenWeather API call [http://openweathermap.org/forecast5](http://openweathermap.org/forecast5) to retrieve data for displaying weather forecast by every 3 hours for upcoming 5 days for specific city in UK.

Present data in visual layout, where every day represents a row and every 3 hour weather forecast represents a cell in a row. User has to be able to scroll the cells within the row.

Each row should clearly show date and each cell in the row should clearly show temperature and time of the day.  Present city/town/postcode as well, whatever applicable.

Make the same version of visual presentation (use perhaps radio button/ segmented control, whatever more appropriate for the platform to, to switch between), but don’t read from OpenWeather API, but from a CSV file, which you can create yourself in a following format with the same data you got from API call, but for simplicity sake you put only the data you need, like date, time and temperature:

```
2017-07-23 09:00:00,291.12,
2017-07-23 12:00:00,292.00
2017-07-23 15:00:00,289.34
```

You can add quotes, if you like, with or without line breaks, important is it is a simple CSV file.



**Bonus 1:** you can show weather icon in each cell
**Bonus 2:** you can show weather for specific location within UK

#### Instructions:

* don’t pay too much attention to design, use standard UI elements if applicable
* consider running it on different devices and orientations
* code in Swift, Java, Kotlin, Javascript, regarding the platform you are preparing test for
* use iOS/Android SDK version of your choice
* don’t use any 3rd party tools/frameworks for iOS, it is allowed for Android and Frontend
* don’t force yourself to do your best, you can obviously take the shortcuts, but be prepared to discuss them and describe how you would do it if you would have more time
* Whilst coding, consider good practices of OOP
* return the project, zipped and few words about your code, or link to your Github repository.
