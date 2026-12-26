# EP Advance

Advance skills for small executive protection teams (1 to 3 people), created by **David MacVittie**. One of the first skill sets built for EP.

It holds two skills today, and new advance skills will be added here over time. Each skill stands alone.

- **EP Route Planner:** builds a route advance for the drive team from a list of addresses and a date and time.
  See the [route planner project](https://github.com/davidmacvittie/ep-route-planner) for a sample and how-to.
- **EP Site Advance:** builds a 7-page site advance for one venue from the location, the event date and time, and when the client arrives.
  See the [site advance project](https://github.com/davidmacvittie/ep-site-advance) for a sample and how-to.

## Recommended connectors

Connect them in Claude before you start. Both skills still build a packet without them, but it is less complete and says so.

- **Mapbox:** maps, routes, drive times and address checks.
- **TomTom:** live traffic, closures and places nearby.
- **AccuWeather:** the forecast for the day (route planner).

## What happens when you use it

Claude looks up public information on the web and through the connectors you have turned on, then draws the packet as a PDF inside your own Claude session. EP Advance is made of written guidance and sample data only, so Claude writes the drawing code fresh for each packet. That code does not use the internet. Nothing is sent, booked or shared for you.

## Comments and suggestions

All advance skills live here. To comment, use the Issues tab on GitHub and pick the skill it is about (EP Route Planner or EP Site Advance), so feedback stays with the right skill.

The older repos, ep-route-planner and ep-site-advance, keep their samples and how-to pages and point back here.

## Privacy

[Privacy policy](PRIVACY.md): the skills use only what you type and public map and web data, send nothing to the author and store nothing.
