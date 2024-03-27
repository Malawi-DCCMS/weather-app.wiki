# Malawi Weather App

## Purpose
The desired societal impact is for DCCMS to able to effectively and timely communicate the authoritative weather forecast for Malawi to the general public.

The assumption is that we can improve upon todays situation most effectively by communicating through a tailor-made mobile app.

## Usage

### Installing APKs (testing versions of the app)

See [here](Installing-APK-for-testing).

## Users

## Roadmap
https://rhetorical-shrine-ad6.notion.site/Weather-App-Timeline-214aebd535cb46609b11464092368d77

## Implementation

The app should at the minimum include data about:
- Forecast timeseries for 5? days.
- Weather Alerts for Malawi.

At a later stage other data sources can be included, like:
- Observations
- Maps

### App

This repo includes the code for the app.

### Backend: Forecast timeseries

Currently using https://api.met.no/weatherapi/locationforecast/2.0 as data source, but the plan is to setup a local webapi at DCCMS.

### Backend: Weather alerts

Use the official CAP feed from DCCMS: https://cap-sources.s3.amazonaws.com/mw-met-en/rss.xml


