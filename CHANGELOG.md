# Changelog

## 0.1.1

- `decide_image` accepts `drex-max-v1.2` and `drex-max-v2`, and every id Drex's `GET /v1/models` lists as an alias
  for one of them, as image models. Since Drex answers `drex-max` and `drex-max-v1.1` with `drex-max-v1.2` and
  `drex-latest` with `drex-max-v2`, 0.1.0 refused every image call, the default `drex-max` included. The defaults
  don't change.
- The error for images on a model that doesn't read them suggests `drex-latest`.
- The docs name `drex-latest` (`drex-max-v2`) as the image model to use, and the default `drex-v2.0` and `drex-max`
  as retired ids answered by `drex-max-v1.2`.

## 0.1.0

The first release.

- Five BigQuery remote functions, `noul`, `choice`, `score`, `decide` and `decide_image`, answered by a Cloud Run
  function that calls Drex through `nace-sdk` 0.6.2, or OpenRouter.
- A Terraform module that deploys the function, the BigQuery connection, the dataset and its routines, reading the API
  key from Secret Manager so it never enters Terraform state.
- Images from Cloud Storage object tables for `decide_image`, through signed URLs.
- Query-failing checks for questions, labels, models and image URLs; NULL with a logged warning for rows Drex can't
  answer; retries with a per-request budget; a batch deadline under the function's timeout.
