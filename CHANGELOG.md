# Changelog

## Unreleased

- Use the selected Playwright browser, reuse the active session for device emulation and remove requests for missing logos and an unused spreadsheet script.
- Initialize the optional AI rules on application startup and clear them on shutdown. Keep the API available if initialization fails.
- Preserve text columns under pandas 3 and use the current Dash startup method.
- Remove unused auto-sklearn and dash-table packages. The dashboard imports its table from Dash. Install Ray only on Python versions with compatible wheels.
- Update the web and production dependencies for supported Python versions. Fix package imports and install the missing HTTP client in the browser tests.
- Give concurrent uploads unique job IDs and reject invalid modes, unsupported files and directory-bearing filenames before writing data.
- Limit cleanup to files belonging to expired, completed or failed jobs.
- Preserve leading zeroes in CPF/CNPJ fields, retain newer duplicate records and handle missing optional contact columns.
- Keep numeric quality scores out of date detection and preserve the caller's labels during model training.
- Return a nonzero status when a pipeline command fails and launch the maintained backend from any working directory.
- Add a synthetic offline example, temporary test artifacts and CI coverage for the maintained application.
- Reuse the FastAPI application version (`1.0.2`) in OpenAPI, health and fallback root responses. The repository has no tagged release series.

The changes above apply to the maintained CRM application. Historical experiments and the attributed weather ETL tutorial are unchanged.
