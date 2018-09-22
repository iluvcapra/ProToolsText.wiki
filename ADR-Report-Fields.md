Certain tags in the export are translated into relevant fields in an .xadr XML output.
The FileMaker Pro XML export maps these into records that are applicable to ADR spotting.

| Tag in Text Export    | entity in .xpttext | entity in .xadr  | Field in FMPXMLRESULT |
|-----------------------|--------------------|------------------|-----------------------|
| (session name)        | session_name       | title            | Title                 |
| Supv                  | `userField[name = 'Supv']/value`| supervisor       | Supervisor            |
| Client                | `userField[name = 'Client']/value`| client           | Client                |
| Sc                    | `userField[name = 'Sc']/value`| scene            | Scene                 |
| PT.Clip.Start         | start              | start            | Start                 |
| PT.Clip.Finish        | finish             | finish           | Finish                |
| Ver                   | `userField[name = 'Ver']/value`| version          | Version               |
| QN                    | `userField[name = 'QN']/value`| cue-number       | Cue Number            |
| Char                  | `userField[name = 'Char']/value`| character-name   | Character Name        |
| Actor                 | `userField[name = 'Actor']/value`| actor-name       | Actor Name            |
| CN                    | `userField[name = 'CN']/value`| character-number | Character Number      |
| PT.Clip.Name          | name               | line             | Line                  |
| R                     | `userField[name = 'R']/value`| reason           | Reason                |
| Rq                    | `userField[name = 'Rq']/value`| requested-by     | Requested By          |
| Spot                  | `userField[name = 'Spot']/value`| spot             | Spot                  |
| Note                  | `userField[name = 'Note']/value`| note             | Note                  |
| Mins                  | `userField[name = 'Mins']/value`| time-budget      | Time Budget Mins      |