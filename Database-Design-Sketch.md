# Mongo Database Design Sketch

## ideas
- Try to make it fast from the beginning
- Save derived values too and update them at write 
- 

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
    - position