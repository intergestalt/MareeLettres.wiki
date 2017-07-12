# Mongo Database Design Sketch

## Ideas
- Try to make it fast from the beginning
- Save derived values too and update them at write 
- Make use of the $inc operator
- Where to store the associations? Maybe on both sides? Or maybe the User model is a good place to cluster relevant data?
- Do regular calculations in background instead of recalculating at write? -> centralize calculations, so this could be switched later
- User (cleaner, more modular) or phone ids (less queries)?

## Model
- Questions
    - text
    - end_time (time)

- Proposals
    - question_id
    - question_origin (phone id)
    - banned (bool)
    - score
    - [number_of_votes]

- Votes
    - proposal_id
    - question_id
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