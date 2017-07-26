# Mongo Database Design Sketch

## Thoughts, guidelines
- Try to make it fast from the beginning
- Always carefully scope and limit publications! Use pagination for example. Only get really relevant stuff.

- Save derived values too and update them at write 
- Make use of the $inc operator
- Where to store the associations? Maybe on both sides? Or maybe the User model is a good place to cluster relevant data?
- Do regular calculations in background instead of recalculating at write? -> centralize calculations, so this could be switched later
- User (cleaner, more modular) or phone ids (less queries)?

The main problem is live tracking of users position. the best solution might be to put this data seperately in redis. See estimations below.

## Models
- Challenges
    - text
    - end_time (time)

- Proposals
    - challenge_id
    - origin (phone id)
    - banned (bool)
    - score
    - [number_of_votes]

- Votes
    - proposal_id
    - challenge_id
    - vote_origin (phone id)
    - value (int)
    - weight (float)

- Users
    - level
    - position (latlng)
    - phone_id
    - primary_letters (string)
    - secondary_letters (string)

- Letters
    - position (latlng)
    - character
    - created_at
    - user_id
    - active

- AppContent
    - key
    - value_en (markdown?)
    - value_fr (markdown?)

- SystemConfig
    - "high load flag" ...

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
https://github.com/meteorhacks/meteor-down
https://github.com/meteorhacks/cluster

Hosting Meteor:
Galaxy ? (eu-west-1)

Hosting Database:
compose.io ? (eu-west-1)