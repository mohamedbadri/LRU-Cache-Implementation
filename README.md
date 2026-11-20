# LRU Cache in C

A Least Recently Used (LRU) cache written from scratch in C, on top of my own hash table and set implementations. When the cache reaches capacity, it evicts the entry that was used least recently.

## Design

- **Hash table for lookup:** keys map to cache nodes through a chained hash table (array of buckets with linked collision lists), so finding an entry does not require scanning the cache.
- **Doubly linked list for recency:** every node carries `prev` and `next` pointers. A hit moves the node to the front; eviction removes the tail. Both are constant-time pointer updates.
- **Generic items:** entries store `void *` payloads with caller-supplied print, iterate and destructor callbacks, so the cache works for any data type.
- **API:** `lru_new`, `lru_insert`, `lru_find`, `lru_iterate`, `lru_print`, `lru_delete`.

## Quality

- Unit tests for the set, the hash table and the LRU cache (insert, hit, miss, eviction order, capacity limits).
- Checked for memory leaks with Valgrind (`--leak-check=yes`).
- About 800 lines of C across the three data structures and their tests.

## Tech

C (C99), GCC, Valgrind

## Source code

Built as UC Santa Cruz coursework, so the source is kept private to respect course policy. I'm happy to walk through the code or share it with recruiters on request: [LinkedIn](https://www.linkedin.com/in/mohamedsbadri/).
