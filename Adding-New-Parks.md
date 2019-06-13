# Warning

This page is out-of-date. Please update this for version 5.0

# Supporting New Parks

## Directory & File Naming

To implement a new park, you'll want to create a new directory inside the lib/ folder of the source code.
For example, I am implementing the Universal Studios parks, so I've made a new folder called "universal" inside lib/. If this were a single park that shares no common API with any other park, I might choose to actually add this to the misc/ directory in lib/, instead of creating a whole new directory for just one park.

Since the API I'm implementing actually supports multiple parks, I've decided to create an index.js file that will implement the core park APIs. Then I will create new separate scripts for each park that inherits from that to implement each park's setup.

## Script Setup

Each park should extend the core Park object and override the constructor. Call super(options) to call the base Park.constructor where appropriate.

```
// include core Park class
var Park = require("../park");

/**
 * Implements the Universal API framework. All UNiversal parks use this one API.
 * @class
 * @extends Park
 */
class UniversalPark extends Park {
    constructor(options = {}) {
        options.name = options.name || "Universal Park";

        // inherit from base class
        super(options);
    }
}

// export the class
module.exports = UniversalPark;
```

See other park implementations for examples of how to setup parks further, but this should always be the base framework to use.

## Making HTTP Requests

We use the needle library for making HTTP requests. However, we wrap this in our own mini-library called "HTTP", which helps us with network errors and some automated niceties to make life a little easier (such as parsing JSON for us if we detect a JSON object response).

Each park has a helper function called simply "HTTP". This passes on the park's User-Agent string for you. Call it like so (see docs for all options):

```
this.HTTP({
  url: `http://api.com/waittimes`,
  data: {
    token: this[s_sessionToken],
    date: "now"
  }
}).then(function(result) {
  // use data
}.bind(this), reject);
```

HTTP uses Promises. Usage can be seen through other park implementations or in the needle documentation. HTTP passes options through to needle.request. [https://github.com/tomas/needle](https://github.com/tomas/needle)

## Implementing Wait Times

To implement wait times, create a function in your new class called "FetchWaitTimes". This should return a Promise, which will resolve and reject with no additional arguments based on whether it was successful.

Once your FetchWaitTimes function has fetched the wait time data it needs, you'll need to setup each ride object and update it's WaitTime status.


An example loop is below:
```
for(var i=0; ride; ride=waitTimeData[i++];)
{
    // get the ride object for updating (if this ride doesn't exist, it'll automatically make a new one)
    var rideObject = this.GetRideObject({
        id: ride.id,
        name: ride.name,
    });

    // set/update the WaitTime (-1 means closed)
    rideObject.WaitTime = ride.wait_time || -1;
}
```

This will obviously change from park to park, but the core loop should be roughly the same.

You can use ```GetRideObject``` or ```FindRideObject``` to grab ride objects to update them. ```GetRideObject``` will create the ride if it doesn't already exists, whereas ```FindRideObject``` will return null if the ride doesn't exist yet.

In this loop you can also update the ride FastPass status (if the park supports FastPass, make sure you override ```get FastPass()``` so the park is labelled as such)
```
rideObject.FastPass = ride.fast_pass.available;
```
or the ride opening hours
```
rideObject.Schedule.SetDate({
    date: scheduleData.date,
    openingTime: scheduleData.openingTime,
    closingTime: scheduleData.closingTime,
});
```

See API docs for more information about how to use the Ride object. [https://cubehouse.github.io/themeparks/Ride.html](https://cubehouse.github.io/themeparks/Ride.html)

Note, if you implement ride hours, you should also override the Get property ```SupportsRideSchedules``` so that code using the library can know in advance whether to expect ride schedule data.

Schedule data can be set using the ```Schedule``` object belonging to each Park object. Documentation on getting and setting dates is available here [https://cubehouse.github.io/themeparks/Schedule.html](https://cubehouse.github.io/themeparks/Schedule.html)

```
// override ride schedule getter to state this park supports ride schedules
get SupportsRideSchedules() {
    return true;
}
```

## Implement Park Opening Hours

To implement park opening times, create a function in your new class called "FetchOpeningTimes". This should return a Promise, which will resolve and reject with no additional arguments based on whether it was successful.

The schedule data for each park is contained in this.Schedule.

After fetching opening hours from the API, call this.Schedule for each date or date-range you have. For example:

```
this.Schedule.SetDate({
  date: Moment(openingTime.date, "YYYY-MM-DD", this.Timezone),
  openingTime: Moment(openingTime.open, "YYY-MM-DDTHH:mm:ss", this.Timezone),
  openingTime: Moment(openingTime.close, "YYY-MM-DDTHH:mm:ss", this.Timezone),
  type: "Operating"
});
```

You can also set ranges of dates in one go with SetRange. For example:
```
for (var i = 0, sched; sched = openingTimes[i++];) {
  this.Schedule.SetRange({
    startDate: Moment.tz(sched.from, "YYYY-MM-DD", this.Timezone),
    endDate: Moment.tz(sched.until, "YYYY-MM-DD", this.Timezone),
    openingTime: Moment(sched.start, "HH:mm"),
    closingTime: Moment(sched.end, "HH:mm")
  });
}
```

See already implemented parks for good examples of various ways of setting this. Also the documentation provides good descriptions of what you can pass into SetDate and SetRange. [Themeparks Schedule Documentation](https://cubehouse.github.io/themeparks/Schedule.html)