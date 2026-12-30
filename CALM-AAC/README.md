# One Sketch at a Time · The 1 AM Runner

Start with [the scheduled batch pattern](patterns/scheduled-batch-v1.json) from Article 2.1. It describes the rules a scheduled job must follow. The [completed architecture](architecture/nightly-csv.json) shows how one job meets them.

Download the whole repository to run the example. The pattern references other files.

## Follow the example

Use the [FINOS CALM CLI](https://github.com/finos/architecture-as-code) from the `CALM-AAC` folder (run `cd CALM-AAC` from the repository root). Tested with CLI 1.75.0 and CALM 1.3.

1. Check the reusable pattern.

```sh
calm validate --strict -u calm-url-mapping.json -p patterns/scheduled-batch-v1.json -f pretty
```

2. Generate a starting point. Keep your edits outside the build folder.

```sh
mkdir -p build
calm generate -u calm-url-mapping.json -p patterns/scheduled-batch-v1.json -o build/scaffold.json
```

3. Compare the scaffold with the finished example. Look for the schedule and time zone on the nightly scheduler. Then check the finished architecture against the pattern.

```sh
calm validate --strict -u calm-url-mapping.json -p patterns/scheduled-batch-v1.json -a architecture/nightly-csv.json -f pretty
```

## Where the rules live

- [Standards](standards/) define reusable constraints.
- [Controls](controls/) define what each control requires.
- [Control configurations](control-configs/common/) supply example values.
- [URL mapping](calm-url-mapping.json) resolves the example's batch-pilot.invalid identifiers to local files.

Validation checks the model. It cannot verify that a deployed job actually ran at 1 AM.
