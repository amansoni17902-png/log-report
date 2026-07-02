# Log Report

An Apache-style access log is available at `/app/access.log`.

Your task is to analyze the log and generate a summary report.

## Success Criteria

1. Read the access log from `/app/access.log`.

2. Create a file named `/app/report.json`.

3. The report must contain valid JSON with exactly the following fields:

```json
{
  "total_requests": <integer>,
  "unique_ips": <integer>,
  "top_path": "<string>"
}
```

Where:
- `total_requests` is the total number of requests in the log.
- `unique_ips` is the number of unique client IP addresses.
- `top_path` is the most frequently requested path.

Your solution will be evaluated by verifying that:
- `/app/report.json` exists.
- The file contains valid JSON.
- The JSON contains exactly the required fields.
- The values for `total_requests`, `unique_ips`, and `top_path` are correct.