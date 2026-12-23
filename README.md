# hollim

Clock page CLK2612222255C, published 2026-12-22 22:55 UTC.

hollim is a tool for hobby beekeepers who want to keep a clean record of each hive inspection. It stores the date, the brood pattern, the honey stores, the queen sightings, and any treatment applied, then warns when a colony is overdue for a check or shows a pattern that often precedes swarming.

## Purpose

Beekeeping rewards patience and punishes forgetfulness. A hive that was healthy three weeks ago can be crowded and queenless by the time you return, and a memory of the last visit rarely holds the details that matter. hollim keeps the details in one place for each colony, so the next inspection starts from the last one instead of from a blank page.

## Recording an inspection

The inspect command takes a hive name and then asks a short sequence of questions. Each question has a fixed set of answers, which keeps the records comparable across seasons. Brood is recorded as one of four states, from solid to sparse, and honey stores as a rough fraction of the frames. Queen sightings are a yes or no with an optional note about the frame where she was seen.

Treatments are logged with the product name, the dose, and the date. hollim will not let you record a treatment without a withdrawal period, and it prints the earliest date on which honey from that hive can be harvested. This is a small feature with large consequences, and the tool treats it as non negotiable.

## Swarm watch

hollim keeps a running score of signs that suggest a colony may swarm. The inputs are the number of queen cells recorded, the brood fraction, and the time since the last split. A high score does not mean a swarm will happen, but it tells the keeper to check the hive sooner rather than later. The score is shown on the hive summary with a short explanation of which inputs drove it.

## Summaries

The hives command prints one row per colony with its last inspection date, its brood state, and its swarm score. Colonies that have not been inspected within the configured interval are marked in a separate column. The apiary command rolls the hives up into a single view that a keeper can read from the truck.

## Honey records

When a harvest is recorded, hollim links the weight to the hive and the withdrawal date. Over a season, the honey report shows yields per colony, which many keepers use to decide which queens to keep. Weights are stored in kilograms by default and can be converted for display.

## Limits

hollim cannot see inside the hive. It only knows what the keeper has typed in, so the quality of the records depends on the quality of the inspections. It does not identify diseases from photographs and does not replace the advice of a local bee inspector or veterinarian. Treatment rules vary by country and by product, and the tool includes only a short reminder list, not a full regulatory reference.

## Settings

The settings file sets the inspection interval, the units for weight, and the treatment list. Keepers can add their own products to the list, but each new product must include a withdrawal period. Without that number, the tool refuses to record a treatment with it.

## Data format

Each hive has its own file, named with its identifier and a year. Files are plain text with one inspection per line, separated by vertical bars. This format is easy to read, easy to diff, and easy to convert into a spreadsheet when a keeper wants to make a chart of the season.

## Migration from paper

The import command reads a folder of paper style notes if they follow a simple template. Entries that do not fit the template are kept as free text in the inspection notes, so nothing is discarded. Check the first few imported records by hand before trusting the rest.

## Development notes

The swarm score is a deliberately simple weighted sum. Changes to its weights should be discussed with keepers who have run the tool for at least one full season, because a formula that looks sensible on paper often behaves differently in a real apiary.
