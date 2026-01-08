These are _potential_ projects. Nothing has been set in stone.

## Refactor tests:
- Use [`pytest`](https://pytest.org).
- Allow tests to run in parallel.

## Optional new plot generator
- Candidate would be [`plotly.py`](https://github.com/plotly/plotly.py)

## New, more interactive skin.
- Highcharts style
- Possibly real-time

## Support for running more than one driver.
- Would require asynchronous drivers.

## Upload interface
- `weectl upload` that is analogous to `weectl import`, but pushes data from WeeWX instead of pull data into WeeWX. It would upload
to the various RESTful services offered by restx, using user's configuration.  Would include options for specific time ranges to support backfill, for example push data to influx database after an outage.

## Update the fousb driver
- ensure compatibility with python 3.12
