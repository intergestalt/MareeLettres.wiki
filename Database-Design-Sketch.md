# Mongo Database Design Sketch

## Thoughts, guidelines
- Try to make it fast from the beginning
- Make very scalable -> use stateless REST API
- Use pagination. 
- Only get really relevant stuff.
- Create Update queries (for example for Proposals and letters)
- Update derived values at write (hooks)
- Make use of the $inc operator
- Do regular calculations in background instead of recalculating at write? -> centralize calculations, so this could be switched later
- User (cleaner, more modular) or phone ids (less queries)?

The main problem is live tracking of users position. the best solution might be to put this data seperately in redis. See estimations below.

## Models
- Challenges
    - title (text)
    - start_time (Date)
    - end_time (Date)
    - winningProposal

- Proposals
    - challenge_id
    - origin (phone id)
    - banned (bool)
    - score (number)
    - yes_votes_amount
    - no_votes_amount
    - votes_amount
    - score_trending (number)
    - created_at (date)
    - status (in review / live / )
    - [number of authors]

- [TinderProposals: candidates for tinder mode, updated by long running background process]

- Reports
    - created_at
    - origin
    - proposal_id

- [ReportsInactive]

- Votes -> may go as UserVotes into User Object
    - _id: combine proposal_id and origin_id, use upsert
    - proposal_id
    - challenge_id 
    - vote_origin (phone id) [Index]
    - value (int)
    - weight (float)

- Players
    - origin_id _String_
    - primary_letter Object # Primary Letter
        - character _String_ # One uppercase character
        - acquired_at _Date_ # When it was acquired - either by sharing or by choosing the primary letter
        - last_used_at _Date_ # When it was last used (needed for regeneration)
    - secondary_letters _Array_ # Secondary Letters
        - character _String_ # One uppercase character
        - acquired_at _Date_ # When it was acquired - either by sharing or by choosing the primary letter
        - last_used_at _Date_ # When it was last used (needed for regeneration)
    - votes _Object_ # Object of type: { proposal_id1: value1, proposal_id2: value2, ... } e.g. { 1234: true, 1235: false }
    - last_seen _Date_ # Update when player object gets modified
    - banned _Boolean_ # A banned player is banned from the MAP game


- Letters
    - coords ({lat, lng})
    - character
    - created_at
    - origin_id
    - active ?

- LettersRecent (within the map update interval time)

- LettersInactive

- LetterTransfer
    - transaction_id (like a transaction id, used in URL: http://lettres.paris/x/123456)
    - sender_origin_id
    - receiver_origin_id
    - [letter object ?]

- Content
    - _id = key
    - en (markdown)
    - fr (markdown)

- SystemConfig
    - "high load flag" ...
    - reload button delay time -> feeds fastly purge cycle too
    - auto-accept new proposals
    - letter decay time
    - letter regeneration time
    - drop zone radius
    - update player positions (- api/letters: send player coordinates when updating map & disable fastly)

- ServerStatus
    - server ID
    - last heartbeat
    - load data...

## Load estimation

### Letters
- max. size: 10,000users * 12hours * 6perhour * 5letters = 3.600.000 -> maybe have 2 models: active_letters?, inactive_letters?
- max. write frequency: 10,000users * 1changeperminute = 166Hz = every 6 ms!
- max. write amount: latlng ~16bytes + id... + character ~2bytes = 
- max. read frequency: large read when view is opened, small read whenever updated (?). 10,000users * 1openperminute = 16Hz = every 62ms
- max. read amount: all active letters, but can be reduced due to visibility on screen. maybe 1000 letters per screen ~ 40bytes * 1000 = 40kb
- estimated size: 10,000users * 50actions = 500.000
- estimated write frequency: 2,000activeusers * 1changeperminute = 33Hz = every 30ms

-> there needs to be a way to limit active characters in an area. system should clean up in a cron task

#### derived performance targets: 
* **System must handle 1kb write every 30ms = 33kb per second**
* **System must handle 40kb read every 62ms = 640kb per second**

see also: Object.bsonsize(db.test.findOne({test:"auto"})); https://stackoverflow.com/questions/22008822/mongo-get-size-of-single-document

### Users

Problem: Position tracking
Let's set update frequency to every 10s when the view is open

2000activeusers * 6updatesperminute = 200 per second (!)

### Votes

Tinder Mode: 5s pro Entscheidung
5000activeusers * 12perminute = 1000 per second (!)
=> More than 500 tinderers are a problem

Possible optimization: only update the score of the proposal with $inc. Do not have Votes but store the votes in the user model.

# Links

https://wiki.dandascalescu.com/essays/why_meteor#BONUS_-_Scalability

### Hosting Meteor:
Heroku (eu-west-1)

Low Traffic: 1 App
Hight Traffic: 3 Apps: API, admin (& live tables), website

Hosting Database:
mlab (eu-west-1)