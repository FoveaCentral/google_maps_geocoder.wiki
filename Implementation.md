`GoogleMapsGeocoder` is a simple plain-old Ruby object initialized with an address:

```ruby
chez_barack = GoogleMapsGeocoder.new '1600 Pennsylvania DC'
```

Upon initialization, `GoogleMapsGeocoder`:

1. requests the Google Maps API to geocode the given address
2. parses the results
3. makes the results available via [standard getters](https://github.com/ivanoblomov/google_maps_geocoder#api)

For example, to get the complete, formatted address:

```ruby
chez_barack.formatted_address
 => "1600 Pennsylvania Avenue Northwest, President's Park, Washington, DC 20500, USA"
```

...standardized name of the city:

```ruby
chez_barack.city
 => "Washington"
```

...full name of the state or region:

```ruby
chez_barack.state_long_name
 => "District of Columbia"
```

...standard abbreviation for the state/region:

```ruby
chez_barack.state_short_name
 => "DC"
```

For more information, review the gem's [unit test](https://github.com/ivanoblomov/google_maps_geocoder/blob/master/spec/lib/google_maps_geocoder_spec.rb), which can also be run via:

```bash
bundle ex rspec -f d
```