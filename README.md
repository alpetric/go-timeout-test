# Go Timeout Test

Testing Go script execution time in CI to investigate httpx timeout issues in Windmill integration tests.

Hypothesis: Go script execution (especially first run/cold) takes longer than 10 seconds in CI environments.
