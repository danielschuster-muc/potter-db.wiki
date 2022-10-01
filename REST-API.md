# General
The Potter DB REST API is a json api which follows the specifications of the [JSON:API](https://jsonapi.org/).

# API Routes
To access data from the API you need to make a GET request to one of the followings endpoints.

## Books 
- `v1/books` (list all books)
- `v1/characters/:slug` (show a specific book)
- `v1/characters/:chapters` (list all chapters of a specific book)
- `v1/characters/:chapters/:slug` (show a specific chapter of a specific book)

## Characters 
- `v1/characters` (list all characters)
- `v1/characters/:slug` (show a specific character)

## Movies 
- `v1/movies` (list all movies)
- `v1/movies/:slug` (show a specific movie)

## Potions 
- `v1/potions` (list all potions)
- `v1/potions/:slug` (show a specific potion)

## Spells 
- `v1/spells` (list all spells)
- `v1/spells/:slug` (show a specific spell)

# Filtering, Sorting and Pagination
You can also filter and paginate the results of collections via query params

## Filtering
We use Ransack to filter the results. Checkout their [list of search matchers](https://activerecord-hackery.github.io/ransack/getting-started/search-matches/). 
### Example
`v1/characters?filter[name_cont_any]=Harry` to filter by the name `Harry`.

## Sorting
You can also sort the results by a specific field. Add a minus before the field to sort descending. 
### Example
`v1/characters?sort=name` (sort all characters by name)

## Pagination
To paginate the results use the following query params:
- `page[number=1]`
- `page[size]=5`
### Example: 
`v1/characters?page[number=10]&page[size=20]` (display the result of page 10 with 20 results per page)
