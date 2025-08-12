## Releases

To release a new version of the gem:

1. Search and replace old version number with new.
2. Commit changes.
3. Tag 2 with version from 1.
4. Open a PR and merge.
5. Build gem using RubyGems credentials:
    ```bash
    gem build google_maps_geocoder.gemspec
    ```
6. Push gem (with version from 1):
    ```bash
    gem push google_maps_geocoder-1.0.0.gem
    ```

## Badges

* To update cached badges:
    ```bash
    curl -X PURGE [image URL]
    ```