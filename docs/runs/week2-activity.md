- In one sentence: what did `as_completed` make visible that `gather` hides?
as_completed() showed me the answers one by one as soon as each task finished, whereas gather() returned all the answers together after every task was completed.
- In one sentence: when would you reach for `gather`, and when for `as_completed`?
I would use gather() when I want to collect all the results together. I would use as_completed() when I want to process the results as soon as they are ready, without waiting for the other tasks to finish.