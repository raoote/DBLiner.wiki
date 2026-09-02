Configure the execution of the `run_scheduller` function using any convenient method (e.g., bash or an orchestrator).
Recommendations:
1. Execute the function every 1–3 seconds.
2. Set the number of parallel executions per worker to 1–20.
3. Use workers 1–8 to host data mart construction processes.
4. Worker 9 is reserved for the task queue.

Example

`select dbliner.run_scheduller(1);`