To release a new version of the gem:

1. Search and replace old version with new version.
2. Commit changes.
3. Tag 2 with new version number.
4. Build gem:
    ```bash
    gem build google_maps_geocoder.gemspec
    ```
5. Push gem (with version number from 3):
    ```bash
    gem push google_maps_geocoder-1.0.0.gem
    ```