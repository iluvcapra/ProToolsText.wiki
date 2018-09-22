Certain tags in the export are translated into relevant fields in an .xadr XML output.
The FileMaker Pro XML export maps these into records that are applicable to ADR spotting.

| Tag in Text Export     | entity in .xadr  | Field in FMPXMLRESULT |
|------------------------|------------------|-----------------------|
| (session name)         | title            | Title                 |
| Supv                   | supervisor       | Supervisor            |
| Client                 | client           | Client                |
| Sc                     | scene            | Scene                 |
| PT.Clip.Start          | start            | Start                 |
| PT.Clip.Finish         | finish           | Finish                |
| Ver                    | version          | Version               |
| QN                     | cue-number       | Cue Number            |
| Char                   | character-name   | Character Name        |
| Actor                  | actor-name       | Actor Name            |
| CN                     | character-number | Character Number      |
| PT.Clip.Name           | line             | Line                  |
| R                      | reason           | Reason                |
| Rq                     | requested-by     | Requested By          |
| Spot                   | spot             | Spot                  |
| Note                   | note             | Note                  |
| Mins                   | time-budget      | Time Budget Mins      |