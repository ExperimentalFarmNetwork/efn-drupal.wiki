>There shall be only 1 wiki page 
>      -@dafeder

current site: http://experimentalfarmnetwork.org/

## Workflow

## Features

* Updates
* Map
* Contact info
* Volunteer relation
* ratings for Volunteers
* Questionaires from google forms (yaml form?)
     *  [Researcher/Project Designer Form:](https://docs.google.com/forms/d/e/1FAIpQLSdrzsDou1uzdQZ92npqDddIxP688HXyo0eZJGcR5dCm7wOcjQ/viewform)
     *  [Grower/Volunteer Form:](https://docs.google.com/forms/d/e/1FAIpQLSfDImmeZDgPskLOIrfKhwRxg1oh0yJgQNzEM-FUsWg5gBzCqg/viewform)

## Wireframes
* __Project Overview:__ https://projects.invisionapp.com/share/FT8DGRQK8#/screens/182808511
* __Project Page:__ https://projects.invisionapp.com/share/FT8DGRQK8#/screens
* __Project info:__ https://projects.invisionapp.com/share/FT8DGRQK8#/screens/182808509

## Design
ideas: clean and important info like [airbnb](https://www.airbnb.com/rooms/15238171?adults=1&children=0&infants=0&s=hKtwkEGo)

## API
a list of possibly interesting APIs:
+ http://www.usda.gov/wps/portal/usda/usdahome?navid=USDA_DEVELOPER

## Local environment

Use [this example](https://gist.github.com/dafeder/9a7ad9187358777325e40dfdb70cb10a) for a settings.local.php file, replacing the database connection info with your own.

## Drush on Pantheon

> you have to add ``--strict=01` to most drush commands to get them to work
> -@dafeder, Dec 8 2016

### updating core on pantheon:
1. Overwrite drupal core with Pantheon's latest updates

2. Let you resolve conflicts manually in composer.json

3. Blow away composer.lock and vendor and let composer rebuild them as they should be from the reconciled composer.json