# RaceIQ fixtures

Recordings and large source assets used by [RaceIQ](https://github.com/SpeedHQ/RaceIQ).
Paths mirror the RaceIQ repository. RaceIQ pins one commit of this repository and
downloads only the files it needs.

## Add a fixture

1. Open a pull request that adds the file at the path RaceIQ expects.
2. For a recording, add a provenance note next to it: game, version, track, car, and how it was captured.
3. Split files larger than 100 MB into `.part1`, `.part2`, and so on.
4. After the merge, update the pinned commit in your RaceIQ pull request.

Never force-push `main`: older RaceIQ commits pin older commits here.
