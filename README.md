# Tier 2. Module 7 - Design and Analysis of Algorithms

## Topics 7-8. Homework - Optimization algorithms and resource management

### Task 1 - Data access optimization using LRU cache

#### Task description

Implement a program to optimize the processing of queries to an array of numbers using the LRU cache.

#### Specifications

1. Given an array of size N, consisting of positive integers (`1 ≤ N ≤ 100_000`). It is necessary to process Q queries (`1 ≤ Q ≤ 50_000`) of the following type:

- `Range(L, R)` — find the sum of elements in the range from index `L` to `R` inclusive.
- `Update(index, value)` — replace the value of the element in the array at `index` with a new `value`.

2. Implement four functions for working with the array:

- `range_sum_no_cache(array, L, R)`

The function should calculate the sum of the elements of the array in the range from L to R inclusive without using the cache. For each query, the result should be calculated anew.

- `update_no_cache(array, index, value)`

The function should update the value of the array element at the specified index without using the cache.

- `range_sum_with_cache(array, L, R)`

The function should calculate the sum of the elements in the range from L to R inclusive, using the LRU cache. If the sum for this range has already been calculated before, it should be returned from the cache, otherwise the result is calculated and added to the cache.

- `update_with_cache(array, index, value)`

The function should update the value of the array element at the specified index and remove all corresponding values from the cache that have become irrelevant due to a change in the array.

3. To test the program, create an array of 100_000 elements filled with random numbers and generate 50_000 Range and Update queries in random order.

Example query list: `[('Range', 46943, 91428), ('Range', 5528, 29889), ('Update', 77043, 78), ...]`

4. Use an LRU cache of size `K = 1000` to store pre-computed results of `Range` queries. The cache should automatically remove the least recently used elements if its maximum size is reached.

5. Compare the execution times of the queries:

- Without using the cache.
- With using the LRU cache.
- Print the results in terms of execution times for both approaches.

#### Acceptance criteria

1. All functions: `range_sum_no_cache`, `update_no_cache`, `range_sum_with_cache`, `update_with_cache` — are implemented and working.
2. The program measures the execution time of queries with and without cache and displays the results in a clear form.
3. The test results are presented in a convenient format for understanding, so that you can evaluate the effectiveness of using the LRU cache.
4. The code executes without errors and meets the technical requirements.

Example of output to the terminal of the program execution

```bash
Execution time without caching: 3.11 seconds
Execution time with LRU cache: 0.02 seconds
```

### Task 2 - Implementing a Rate Limiter using the Sliding Window algorithm to limit the frequency of chat messages

#### Task description

The chat system needs to implement a mechanism for limiting the frequency of messages from users to prevent spam. The implementation should use the Sliding Window algorithm for precise control of time intervals, which allows you to track the number of messages in a given time window and limit users from sending messages if the limit is exceeded.

#### Specifications

1. The implementation should use the Sliding Window algorithm for precise control of time intervals.
2. Basic system parameters: window size (`window_size`) — 10 seconds and the maximum number of messages in the window (`max_requests`) — 1.
3. Implement the `SlidingWindowRateLimiter` class.
4. Implement the class methods:

- `_cleanup_window` — to clean up outdated requests from the window and update the active time window;
- `can_send_message` — to check whether a message can be sent in the current time window;
- `record_message` — to record a new message and update the user's history;
- `time_until_next_allowed` — to calculate the waiting time until the next message can be sent.

5. Data structure for storing message history — `collections.deque`.

#### Acceptance criteria

1. When trying to send a message before 10 seconds, the `can_send_message` method returns `False`.
2. When the user sends the first message, `True` is always returned.
3. When all messages are deleted from the user window, the user record is deleted from the data structure.
4. The `time_until_next_allowed` method returns the waiting time in seconds.
5. The test function according to the example has been run and works as expected.

#### Task template

```Python
import random
from typing import Dict
import time
from collections import deque

class SlidingWindowRateLimiter:
    def __init__(self, window_size: int = 10, max_requests: int = 1):
				pass
    def _cleanup_window(self, user_id: str, current_time: float) -> None:
        pass

    def can_send_message(self, user_id: str) -> bool:
        pass

    def record_message(self, user_id: str) -> bool:
        pass

    def time_until_next_allowed(self, user_id: str) -> float:
        pass

# Demonstration of work
def test_rate_limiter():
    # Create a rate limiter: 10 second window, 1 message
    limiter = SlidingWindowRateLimiter(window_size=10, max_requests=1)

    # Simulate a flow of messages from users (sequential IDs from 1 to 20)
    print("\\n=== Message Flow Simulation ===")
    for message_id in range(1, 11):
        # Simulate different users (ID from 1 to 5)
        user_id = message_id % 5 + 1

        result = limiter.record_message(str(user_id))
        wait_time = limiter.time_until_next_allowed(str(user_id))

        print(f"Message {message_id:2d} | User {user_id} | "
              f"{'✓' if result else f'x (waiting {wait_time:.1f}s)'}")

        # Small delay between messages for realism
        # Random delay from 0.1 to 1 second
        time.sleep(random.uniform(0.1, 1.0))

    # Wait until the window clears.
    print("\\nWaiting 4 seconds...")
    time.sleep(4)

    print("\\n=== New series of messages after waiting ===")
    for message_id in range(11, 21):
        user_id = message_id % 5 + 1
        result = limiter.record_message(str(user_id))
        wait_time = limiter.time_until_next_allowed(str(user_id))
        print(f"Message {message_id:2d} | User {user_id} | "
              f"{'✓' if result else f'x (waiting {wait_time:.1f}s)'}")
        # Random delay from 0.1 to 1 second
        time.sleep(random.uniform(0.1, 1.0))

if __name__ == "__main__":
    test_rate_limiter()
```

#### Expected output

```bash
=== Message Flow Simulation ===
Message 1  | User 2 | ✓
Message 2  | User 3 | ✓
Message 3  | User 4 | ✓
Message 4  | User 5 | ✓
Message 5  | User 1 | ✓
Message 6  | User 2 | × (waiting 7.0s)
Message 7  | User 3 | × (waiting 6.5s)
Message 8  | User 4 | × (waiting 7.0s)
Message 9  | User 5 | × (waiting 6.8s)
Message 10 | User 1 | × (waiting 7.4s)

Waiting 4 seconds...

=== New series of messages after waiting ===
Message 11 | User 2 | × (waiting 1.0s)
Message 12 | User 3 | × (waiting 0.7s)
Message 13 | User 4 | × (waiting 0.4s)
Message 14 | User 5 | × (waiting 0.0s)
Message 15 | User 1 | ✓
Message 16 | User 2 | ✓
Message 17 | User 3 | ✓
Message 18 | User 4 | ✓
Message 19 | User 5 | ✓
Message 20 | User 1 | × (waiting 7.0s)
```
