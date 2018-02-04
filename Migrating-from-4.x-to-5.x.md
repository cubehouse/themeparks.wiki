The API has had a significant overhaul for 5.x.

Key changes:
* No longer back-compiling for older versions of Node.JS
  * Now requires Node 6 or above
  * Removed dependency on source-map library and babel for compiling down to pre-ES6 JavaScript
* Requires a local SQLite database
  * This will be setup automatically in Node's current working directory. Can also be supplied a custom location
  * Based on analysing projects using this library, no known projects are utilising caching
  * Because caching isn't being used, theme park servers are being queried significantly more than is needed by users of this library
  * Recent changes to the Walt Disney World API also requires a consistent park data state to be maintained
* New Resort objects
  * Groups multiple parks under a single Resort object, for easier automated grouping of parks by resort
* Stricter Park Instantiation
  * A common pattern seen in projects using themeparks is to re-construct the park object every single time wait data is requested, rather than construct once and keep in-memory
  * Re-constructing park objects will slow down fetching updates, as the library will pointlessly re-fetch all park data every time it is re-constructed
  * This is the fault of an over-simplified README that doesn't teach correct JavaScript usage
  * In 5.x, instantiating the same park multiple times will throw an error

# Method/Variable Changes

|Previously (themeparks 4.x)|Now (themeparks 5.x)|
|:---------------------|:-------------------|