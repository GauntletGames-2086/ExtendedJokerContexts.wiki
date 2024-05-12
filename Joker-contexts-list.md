Joker Retrigger - Retriggers jokers at select points
- `joker_repetition` = How to check that this is the context for jokers retriggering
	- `end_scoring` = To check if it's during final scoring
	- `payout` = To check if it's during payout screen
- `cardarea` = G.jokers
- `full_hand` = Cards in play
- `scoring_hand` = Scoring cards
- `scoring_name` = Poker hand text
- `poker_hands` = Poker hands
- `other_card` = Joker being retriggered
- `card_effects` = Card effects applied (e.g. if you want to check if a joker had scored like how Mime does)

Destroying Unscored Cards - Equivalent call to context.destroying_card, checks through unscored cards to destroy
- `destroying_unscored_card` = The check for this context. Also had the card info. 
- `full_hand` = All cards in play. 

Destroying Cards In Hand - Equivalent call to context.destroying_card, checks through cards in hand to destroy
- `destroying_in_hand_card` = The check for this context. Also had the card info. 
- `full_hand` = All cards in hand

Drawing Card - Checks cards being drawn from the hand to the deck 
- `drawn_card` = The check for this context. Also had the card info. 
- `full_hand` = All cards in hand
NOTE: As of writing, will only trigger during a blind
NOTE: This context as of writing doesn't pause the card for messages like how it does on discard. Planned fix later. 

Debuffed Individual - Equivalent call to context.individual, checks through debuffed cards
- `debuffed_individual` = To check for this context
- `cardarea` = G.play
- `full_hand` = Cards in play
- `scoring_hand` = Scoring cards
- `scoring_name` = Poker hand text
- `poker_hands` = Poker hands
- `other_card` = Debuffed card being checked