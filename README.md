# CheckDomainRating.com API Collections (Bruno and Hoppscotch)

Ready-to-use API collections for [Bruno](https://www.usebruno.com/) and [Hoppscotch](https://hoppscotch.io/) to query the CheckDomainRating.com API.

The rating is an independent 0 to 100 logarithmic rating based on the number and authority of unique linking domains, computed from our own web-scale link index, refreshed monthly.

## Get a free API key

Create a free API key at https://checkdomainrating.com/account (25 requests per UTC day, up to 100 domains per request).

## Use in Bruno

1. Clone this repository.
2. Open Bruno and choose **Open Collection**, then select this folder.
3. Select the `Production` environment and paste your `cdr_...` key into `api_key`.
4. Run **Get single domain rating** or **Batch domain ratings (up to 100)**.

## Use in Hoppscotch

1. Open Hoppscotch, go to **Collections -> Import -> Import from JSON**.
2. Select `hoppscotch-collection.json`.
3. Set your `CHECKDOMAINRATING_API_KEY` environment variable.

## Licence

MIT.
