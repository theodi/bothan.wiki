There are two software libraries that make adding a batch of data to Bothan straightforward:

* [Ruby](https://github.com/theodi/bothan.rb)
* [Node.js](https://github.com/theodi/bothan.js

This tutorial will detail how to use the Ruby library to get a batch of data (say historical data for a metric you would like to track over a long time) onto Bothan.

This tutorial will demonstrate how the library can be used to consume a JSON file and store it on the Bothan platform.

### Batch Upload: Single Value Metric

If you have data in a JSON file (named say, single-value-metric-data.json) structured like this:

```JSON
[
  {
  "time": "2017-08-10T07:00:42.534+00:00",
  "value": 60
  },
  {
  "time": "2017-08-11T07:00:42.519+00:00",
  "value": 17
  },

]
```
> JSON file that is an array of JSON objects
it's straightforward to use ruby to store all the data on Bothan.

Create a ruby file and include the bothan gem and the json gem

```ruby
require 'bothan'
require 'json'
```
next initialise a connection to your Bothan instance

```ruby
@bothan = Bothan::Connection.new('your_username, 'your_password', 'https://yourbothaninstance.herokuapp.com')
```

Then open the JSON file and push its contents to Bothan using the following script

```ruby
data_file = File.read('single-value-metric-data.json')
json_array = JSON.parse(data_file)
json_array.each {|array_element|
    @bothan.metrics.create("single-value-metric-endpoint", array_element["value"], array_element["time"])
}
```

### Batch Upload: Multiple Value Metric

### Next Steps

* Code for uploading a large file to Bothan (to use File streaming or a similarly non-blocking approach)  
* How to construct your data in a CSV file and add it to Bothan  