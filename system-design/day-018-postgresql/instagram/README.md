# Tech with Krishna

[Editable slides](carousel.pptx) · [10 PNGs](carousel.zip) · [Drafts PDF](drafts.pdf) · [Reel](reel-script.md) · [Stories](stories.md)

## Five openings for one story

### 1    The classroom

One missing lesson. 100 students waiting. What happened at 9 AM?

### 2    The mystery

The database was fine a minute ago. Then one saved copy expired.

### 3    The analogy

Would you send 100 librarians to fetch the same book?

### 4    The cost

How can one lesson turn into 100 database queries?

### 5    The interview

When can 100 requests share one database read?

### Direction

Start with the students. Reveal the duplicate work before naming the cache stampede. Use teal for the incoming request and gold for its consequence.

## Slides 1 to 5

### 1    One missing lesson. 100 students waiting.

At 9 AM, the entire class opens the same lesson. Why does the app suddenly slow down?  Visual: 100 requests to 1 lesson.

### 2    A shortcut disappears

The app usually serves a saved copy from a fast cache. At 9 AM, that copy expires.  Visual: Lesson 18 to Expired.

### 3    Everyone asks at once

Each request checks the cache before anyone has put the lesson back. Every check comes up empty.  Visual: 100 checks to 100 misses.

### 4    The database repeats itself

If each miss starts a separate query, the database could fetch the same lesson 100 times.  Visual: 100 misses to 100 queries.

### 5    A cache stampede

Duplicate work can tie up database connections. Now even students opening other lessons may have to wait.  Visual: Busy connections to Longer waits.

## Slides 6 to 10

### 6    One librarian can help

Imagine 100 students asking for the same handout. One librarian retrieves the original and shares copies.  Visual: 100 students to 1 retrieval.

### 7    Let one request lead

The first request starts a fetch for lesson 18. Others asking for that same key join the work in progress.  Visual: Same key to 1 shared fetch.

### 8    Share the result

The leader fills the cache and returns the lesson to everyone waiting. Engineers call this request coalescing.  Visual: 1 result to 100 replies.

### 9    What if the fetch fails?

Limit how long followers wait. Clear failed work and stagger retries so the whole class does not rush back at once.  Visual: Timeout to Stagger retries.

### 10    Your turn

Now 100 students open 10 different lessons. If each missing key gets one successful shared fetch, how many queries run?  Visual: 10 keys to ? queries.