# Agent Rules

## Error handling

If a command exits with a non-zero status (e.g. exit code 1) or otherwise
errors, stop execution immediately. Do not retry, work around, or fix the
problem on your own. Report the error to the user and ask how to proceed.
