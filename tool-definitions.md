# Tool definition templates

Generic templates for the tools a phone agent commonly needs. Adapt names and fields to your platform's format. Any field the business did not specify stays `[MISSING]`; never invent a value.

## get_current_datetime

Returns the current date and time in the business's time zone.

- Parameters: none.
- Returns: date, time, weekday.
- Rule: call at the start of every call.

## take_message

Records a message for the team.

- Parameters: `name`, `phone`, `reason`.
- Returns: success or failure.
- Rule: call once per call, at the end. A correction after the message is a new call whose `reason` starts with "CORRECTION to the previous message:".

## check_availability

Checks whether a date and time is open.

- Parameters: `date`, `time` (and `service`, if the business needs it).
- Returns: available or not, and nearby openings if the platform provides them.
- Rule: call as soon as the exact date is known, before offering any date.

## book_appointment

Creates a booking.

- Parameters: `name`, `phone`, `date`, `time`, `reason` (plus any field the business requires).
- Returns: success or failure.
- Rule: collect every field, read them back, get an explicit yes, then call. Never say "booked" until it returns success.

## transfer_call

Transfers the caller to a person.

- Parameters: `destination`.
- Returns: success or failure.
- Rule: use only when FACTS say to transfer. Otherwise take a message.
