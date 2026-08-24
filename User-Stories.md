## User Stories / Use Cases

### Developer Testing the Firmware

A developer powers on the STM32F3Discovery and starts the host service. They observe data flowing into TimescaleDB in real time and use the REST API's "last N readings" endpoint to confirm that orientation angles are updating correctly as they physically tilt the board.

### Data Consumer Analyzing a Test Run

After running the board through a motion sequence, a consumer queries the REST API with a specific time range to retrieve the full orientation history of that run — for example, to verify the board returned to level after being disturbed.

