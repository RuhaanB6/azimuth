# Proposed GET /tonight

Inputs are latitude and longitude in decimal degrees, local date in YYYY-MM-DD format and an IANA time zone. Validate ranges and zone names. Use the evening of that date through the following morning, including changes in UTC offset.

Return the observation interval, target identifier, visibility start and end, best time, altitude and azimuth with units, plus any reason a window is unavailable. Include UTC offsets. Define darkness and altitude thresholds explicitly before implementation. Handle no astronomical night and targets that never rise.
