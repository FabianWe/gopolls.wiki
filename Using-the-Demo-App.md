# The Demo App

The demo app is just for demonstration and playing around a bit, it is not
intended to be used in production anywhere.

## Installation
There are compiled binary releases on the [releases page](https://github.com/FabianWe/gopolls/releases).
If you need another os / architecture compile the file [poll.go](https://github.com/FabianWe/gopolls/blob/master/cmd/poll/poll.go)
yourself.

## Starting the App
To start the app just execute the binary `poll` (`poll.exe` on Windows).
This expects that certain files are in the same directory as the executable.
These files are html templates and static files. If you can't start the app because the files were not found try 
to specify the directory containing both the templates and static files with `--assets <DIRECTORY>`.

The app also accepts a parameter `--comma` which must be the separator for csv files.
For historical reasons this defaults to `';'` and not `','`. To change this set the value like:

```bash
./polls --comma ","
``` 

Then just visit `http://localhost:8080/home` in your browser.
There are more options available, run:

```bash
./polls --help
``` 

to display them.

## Evaluating Polls
### Uploading a Voter File
On the Voters page you can upload a voter file. This file must have the following form:

```
* Name A: 42
* Group B: 21
* Group C
```

This specifies the name of the voter (before the colon) and the weight of the voter, the weight defines how much
a vote of that voter counts. If there is no weight string it will default to 1.

So this would create the following voters:

| Name    | Weight |
|---------|--------|
| Name A  | 42     |
| Group B | 21     |
| Group C | 1      |

### Uploading a Poll Skeletons File
On the Polls page you can upload a poll file.
Before we go into the details let's have a look at a small example file:

```markdown
# Meeting of Very Important Organization on April 26, 2020

## Very Important Matters

### Schulze Poll With Four Options
* Option One
* Option Two
* Option Three
* No

### Normal Poll (Yes / No)
* Yes
* No

## Finances
### Money for a Very Important Reception
- 420,21 €
```

Now let's go through the aspects of that file.

First each file must have a heading, that is everything after the `#` in the first line.
The polls are organized into *groups*. Each group has a name, that is everything after the `##`.

In each group all polls are then listed, a poll has to always start with `###`.
What type the poll has depends on the following lines:

1. A median poll is created by using the syntax `- VALUE`. The value can be any number, it is also
allowed to have decimal places. The unit is optional but will always be displayed as € (again, just a demo here).
2. If you have a fixed list of options in your poll you define each option with the syntax `* <OPTION>`.
In thise case it is important that a No option is always the last one in the list!
If you specify exactly two options it will be used as a "normal" poll, i.e. you're for it or against it.
If you specify more than two options the poll is evaluated with the Schulze method.

### Filling in Votes
Once you have uploaded a voter file and a poll file you can upload a result csv.
Go to the Evaluate page. There you'll find an export button to generate a csv template which can then be edited.
In our example the template looks like this:

```csv
voter;Schulze Poll With Four Options;Normal Poll (Yes / No);Money for a Very Important Reception
Name A;;;
Group B;;;
Group C;;;
```

In general the CSV file has the following form:

| Voter   | Poll 1 | ... | Poll n |
|---------|--------|-----|--------|
| Voter 1 |        |     |        |
| ...     |        |     |        |
| Voter m |        |     |        |

Depending on the poll type you can now insert the votes into this "matrix".
It is recommended to use a software like [LibreOffice](https://www.libreoffice.org/) to edit the csv file
and not to edit it by hand. This software should take care that the output is a valid encoded csv file.
Also make sure to set the separator to the correct value, remember that the default is `';`:

![Take care of correct libre office setings](images/csv_import_libre_office.png)

#### Median Vote
In the field in the matrix simply write the value in cents. For our median example the value in question is
420,21 €. This means you can insert values between 0 and 42021 (value in cents) here.

#### Basic Vote
A vote for a poll with the answers Yes and No can be filled with the following strings:
* `Yes` / `Ja` / `+`: Vote for Yes
* `No` / `Nein` / `-`: Vote for No
* `Abstention` / `Enthaltung` / `/`: Abstention from voting

#### Schulze Vote
A Schulze vote *ranks* each option. To do this each voter gives a position for each option in question.
In our example we have for options, so we must specify four ranking positions. The lower the ranking position
the higher the option was ranked.
Let's say a voter wants to say "for all three options with the same weight". This would be represented by
the string `0/0/0/1`, saying: The first three options with the same weight before "No".

If a voter wants to say: Against all options with the same weight the string would be `1/1/1/0`.

If the voter wants to vote "Abstention" the string would be `0/0/0/0` (note that it could also be `42/42/42/42`,
it's only about the relation of these numbers).

Of course a voter could also say something like this: `1/2/1/3`, putting all options before "No",
given the first and third the same (best) weight and the second option another weight, but still before "No".

#### Empty Votes
A field can also be empty, in this case the vote is ignored.
In this case it isn't included in the poll at all.
The only difference between Abstention and an empty vote is then that the abstention votes are still
taken into consideration (for example computing how many votes are required) but are display separately.

#### Example
Here is a full example csv file created with LibreOffice.

![](images/csv_filled_libre_office.png)

Then you can upload the csv file on the Evaluation page and see the results.

The raw files can be found here:
* [voters.txt](examples/voters.txt)
* [polls.txt](examples/polls.txt)
* [votes.csv](examples/votes.csv)
