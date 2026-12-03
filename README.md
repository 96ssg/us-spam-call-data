# US spam call complaints: daily counts by area code, state and subject

Daily counts of unwanted-call complaints that consumers filed with the US Federal Trade Commission (FTC) Do Not Call
registry, aggregated by the caller's area code, the reporter's state and the call subject. The files are plain CSV,
updated on FTC posting days.

Interactive pages built from this data (area code lookup, number history, monthly reports):
**[Area Code Watch](https://blog.96ssg.com/)**. For example, [area code 833](https://blog.96ssg.com/area-code/833/) or
[all area codes](https://blog.96ssg.com/area-codes/).

## Files

| File | One row per | Columns |
|---|---|---|
| `data/daily_by_area_code.csv` | day × area code of the number reported | `date, area_code, complaints, robocall_yes, robocall_no` |
| `data/daily_by_state.csv` | day × state of the person who reported | `date, state, complaints, robocall_yes` |
| `data/daily_by_subject.csv` | day × call subject as chosen by the reporter | `date, subject, complaints` |

- `date` is the day the complaint was created in the FTC system (YYYY-MM-DD).
- `robocall_yes` / `robocall_no` count complaints where the reporter answered whether the call was a robocall or
  recorded message. Rows where the reporter left it blank count toward `complaints` but neither of these.
- Individual phone numbers are not included. The FTC publishes them; this dataset only counts.

## Source

[FTC Do Not Call reported calls data](https://www.ftc.gov/policy-notices/open-government/data-sets/do-not-call-data),
pulled from the FTC API (api.ftc.gov).

## Things to know before using it

- These are unverified consumer complaints. A complaint does not prove that a call was illegal or that the number's
  owner made it. Scammers often fake (spoof) caller ID.
- The FTC posts data on weekdays with a 1–2 business day lag, and posts nothing for weekends and federal
  holidays. Missing dates are posting gaps, not zero-complaint days.
- History starts on 2026-10-13. Older days are not included.

## Updates

Updated automatically on FTC posting days. A day the FTC posts late is replaced with the newer, complete pull.

## License

The FTC source data is a US government work. This aggregation is released under
[CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Please credit
"Area Code Watch (blog.96ssg.com), from FTC Do Not Call data".

## Related open data

- [class-action-settlements-data](https://github.com/96ssg/class-action-settlements-data): open US class action settlements and claim deadlines, from [Claimday](https://claimday.96ssg.com/).
