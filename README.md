# IoT Energy Monitoring Sensor Flow

## Project Overview
This project demonstrates an IoT energy monitoring sensor data validation pipeline. It processes sensor readings and checks whether the collected data meets the required validation rules.

## Project Objectives
- Validate sensor input data.
- Identify missing or invalid values.
- Separate valid and rejected records.
- Generate validation results for analysis.

## Project Structure

- `src/` - Python validation program.
- `tests/` - Test case documentation.
- `evidence/` - Validation execution evidence.
- `practice-data.csv` - Input sensor dataset.
- `mock-input.json` - Sample sensor input.
- `validation-template.csv` - Validation template.
- `validated-data.csv` - Validated sensor records.
- `validation-errors.csv` - Rejected records.
- `validation-results.csv` - Validation summary.
- `architecture.png` - Project architecture diagram.

## Validation Results

- Total input records: 160
- Valid records: 160
- Rejected records: 0
- Test cases: 3 passed

## Technologies Used

- Python
- CSV
- JSON
- GitHub
- IoT sensor data concepts

## Conclusion

The project demonstrates a basic sensor data validation workflow that helps ensure the quality and reliability of IoT energy monitoring data.
