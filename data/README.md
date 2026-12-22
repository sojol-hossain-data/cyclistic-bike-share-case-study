# Data

The raw trip data is **not included**. The Divvy licence does not allow it to be redistributed as a stand-alone dataset.

1. Read the [Divvy Data License Agreement](https://divvybikes.com/data-license-agreement).
2. Download `202611-divvy-tripdata.zip` from the [Divvy system data page](https://divvybikes.com/system-data).
3. Unzip it and place `202611-divvy-tripdata.csv` in this folder.

To analyse a longer period, add more monthly files. The notebook combines every `*-divvy-tripdata.csv` file it finds here.

## Columns

| Column | Meaning |
|---|---|
| `ride_id` | Unique ride identifier |
| `rideable_type` | `classic_bike` or `electric_bike` |
| `started_at`, `ended_at` | Start and end date and time |
| `start_station_name`, `start_station_id` | Start station (blank for some e-bike rides) |
| `end_station_name`, `end_station_id` | End station (blank for some rides) |
| `start_lat`, `start_lng`, `end_lat`, `end_lng` | Start and end coordinates |
| `member_casual` | `member` or `casual` |
