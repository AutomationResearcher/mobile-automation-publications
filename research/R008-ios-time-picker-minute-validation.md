# Systematic Numeric Time-Entry Failures in the iOS 24-Hour Time Picker: Evidence of Premature Minute Validation

**Author:** Ievgen K.  
**Affiliation:** Independent researcher  
**Research profile:** [AutomationResearcher](https://github.com/AutomationResearcher)  
**License:** [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)  
**Experiment date:** December 6, 2026  
**Status:** Preliminary experimental technical report; independent replication pending.

## Abstract

Numeric entry in the system date-and-time picker on a physical iPhone running iOS 26.5 exhibited a systematic, hour-dependent failure pattern in 24-hour format. Manual observations identified affected hours 06–09 and 16–19, in contrast to the observed unaffected ranges 00–05, 10–15 and 20–23. A subsequent controlled boundary experiment tested 15 numeric input sequences using individual IOHID keyboard events and independent native clock readback after every digit. All 49 input commands returned successfully; 11 sequences applied the intended time and four applied incorrect times. The failures occurred at selected boundaries of the predicted affected ranges and persisted when leading zeroes were omitted. The intermediate readings support the hypothesis that minute-range validation occurs before numeric entry of the intended hour and minute is complete. This is a behavioral inference, not a verified description of Apple's internal implementation. The report distinguishes successful input delivery from correct interpretation and recommends verifying the applied clock value.

## 1. Background and scope

Apple describes keyboard entry as a supported interaction for date pickers, including wheels-style pickers. Its design guidance describes the conventional minute range of 0–59 [1]. Earlier public reports describe other numeric-entry problems, including premature keyboard dismissal in iOS 18 [3, 4]. Those reports are related but describe a different observable failure. A targeted search did not locate a report documenting the same hour-dependent pattern; this is not a claim of first discovery.

The subject here is the native system time picker in **Settings > General > Date & Time**, with Set Automatically disabled and 24-Hour Time enabled. It is not the Clock app's alarm editor. The behavior of third-party UIDatePicker instances, other iOS releases, other locales and 12-hour formats is outside the verified scope of this experiment.

## 2. Observed hour-range pattern

The researcher's preceding manual observations identified the following pattern:

| Intended hour | Manual observation |
|---|---|
| 00–05 | Correct numeric entry |
| 06–09 | Affected by incorrect numeric entry |
| 10–15 | Correct numeric entry |
| 16–19 | Affected by incorrect numeric entry |
| 20–23 | Correct numeric entry |

The affected hours share a units digit of 6, 7, 8 or 9. If the pattern holds for every minute of those hours, it predicts 8 × 60 = 480 affected time values out of 1,440 possible minute-level times in a day. That is a **predicted scope, not an exhaustive measured failure rate**. The manual observations are historical researcher observations; the controlled automated measurements below come from the original diagnostic archive.

## 3. Controlled boundary experiment

The experiment used one physical iPhone running iOS 26.5 and the Appium XCUITest driver. Individual numeric keyboard events were sent using the driver's documented `mobile: performIoHidEvent` interface [2]. Native clock values were read independently of the keyboard interaction after every digit and after keyboard dismissal. Each sequence used an isolated session and began with a verified automatic-time baseline. The test enabled manual time entry, opened the time picker's numeric keyboard, entered the specified sequence, captured the intermediate clock values, dismissed the keyboard, and verified the applied time against the target with an elapsed-time allowance. The original 24-hour format and automatic time were restored between cases and verified at the end.

The diagnostic run used a 60-second WDA request timeout, zero idle and animation synchronization timeouts, and a 5-millisecond HID press duration. The purpose of the batch was to check behavior at hour boundaries and compare full-width and shortened entry, not to benchmark typing throughput. The diagnostic reads and UI operations contribute to overall case duration.

## 4. Complete results

The readings below omit seconds for clarity. The final clock was independently checked after dismissal. A mismatch is a value-verification failure, not an input-command failure.

| Digits | Target | Native hour:minute after each digit | Final | Result |
|---|---|---|---|---|
| 0000 | 00:00 | 00:00 → 00:00 → 00:00 → 00:00 | 00:00 | Correct |
| 0 | 00:00 | 00:00 | 00:00 | Correct |
| 4 | 00:04 | 00:04 | 00:04 | Correct |
| 0037 | 00:37 | 00:00 → 00:00 → 00:03 → 00:37 | 00:37 | Correct |
| 37 | 00:37 | 00:03 → 00:37 | 00:37 | Correct |
| 0105 | 01:05 | 00:00 → 00:01 → 00:10 → 01:05 | 01:05 | Correct |
| 105 | 01:05 | 00:01 → 00:10 → 01:05 | 01:05 | Correct |
| 0559 | 05:59 | 00:00 → 00:05 → 00:55 → 05:59 | 05:59 | Correct |
| 559 | 05:59 | 00:05 → 00:55 → 05:59 | 05:59 | Correct |
| 0600 | 06:00 | 00:00 → 00:06 → 00:06 → 00:06 | 00:06 | Incorrect |
| 600 | 06:00 | 00:06 → 00:06 → 00:06 | 00:06 | Incorrect |
| 1559 | 15:59 | 00:01 → 00:15 → 01:55 → 15:59 | 15:59 | Correct |
| 1600 | 16:00 | 00:01 → 00:16 → 01:16 → 11:16 | 11:16 | Incorrect |
| 1959 | 19:59 | 00:01 → 00:19 → 01:19 → 11:09 | 11:09 | Incorrect |
| 2000 | 20:00 | 00:02 → 00:20 → 02:00 → 20:00 | 20:00 | Correct |

All 15 cases executed. All 49 individual IOHID digit commands returned, with observed command durations of 219–244 ms. The original report records 11 verified valid cases, four unverified intended values (confirmed mismatches), zero command-level case failures and zero unattempted cases. The batch lasted 606 seconds including restoration and recovery overhead. Its overall exit code was 1 because four intended values were not verified; final clock restoration was verified. This is not a claim that all tests passed.

## 5. Interpretation: intermediate minutes exceed 59

The successful sequences show a rolling interpretation of the entered digits. For example, `0559` progresses from 00:00 to 00:05, 00:55 and finally 05:59. At the corresponding boundary, `0600` reaches 00:06 but does not progress to an intermediate 00:60 or the intended 06:00. Similarly, `1559` progresses through 01:55 to 15:59, while `1600` reaches 01:16 rather than an intermediate 01:60, then ends at 11:16. `1959` exhibits a comparable divergence when the next intermediate minutes would be 95. The return to correct behavior at `2000` is consistent with the same pattern.

The observed behavior supports the explanation that the picker rejects or resets an intermediate minute component greater than 59 before the full numeric sequence has been interpreted. This disrupts subsequent digit handling even though the intended final HH:MM value is valid. The native readings do not establish exactly which internal buffer, validation routine, or UI component performs the rejection, nor do they establish a single reset algorithm for every sequence. In particular, the observable result is not always a reset of the entire clock to zero. The clock can retain earlier digits or produce an unexpected hour.

The comparison of `0600` and `600` demonstrates that omitting the leading zero does not resolve the affected boundary. For selected unaffected values, shorter representations (`0`, `4`, `37`, `105`, `559`) worked. These results do not establish a general guarantee for every shortened representation.

## 6. Manual reproduction and practical implications

The preceding investigation included manual numeric entry of 09:37 that produced 00:07. That researcher observation is useful corroboration that automation is not necessary for the failure; it is not a substitute for the boundary experiment and no independent manual recording was supplied with this archive.

To reproduce manually on a dedicated test device, record the original clock configuration, enable 24-Hour Time and temporarily disable Set Automatically. Open the time picker's numeric keyboard by tapping its time wheel. Starting with a fresh entry, compare 05:59 and 06:00, 15:59 and 16:00, and 19:59 and 20:00. Note the displayed progression and actual clock after dismissal. Restore automatic time and the original format afterward. Changing the system time may affect authentication, applications, scheduled events and logs; do not perform this experiment on a production or otherwise critical device.

For automation, a successful input command is not sufficient evidence that the requested time was set. Verify the actual native clock independently, accounting for elapsed seconds. Where numeric input fails, wheel-based entry is a practical alternative to investigate and verify. Subsequent project research selected and calibrated an alternative picker-wheel approach and completed an eight-case clock and calendar regression with eight passes in 220.166 seconds, including final automatic-time and original-format restoration and session cleanup. These follow-up results are recorded in the consolidated research history, rather than the original hour-boundary diagnostic archive. The combined clock/calendar regression is not an exhaustive test of all affected time values or all locales, and its private implementation is not distributed. Calendar-only adjustment also exhibited seconds reset and 45.621 seconds of elapsed-time loss in a separate recorded observation; a correct date alone is therefore not proof of clock preservation. Increasing typing speed or changing input APIs is not, by itself, a demonstrated solution to this picker behavior.

## 7. Evidence and limitations

The original hour-boundary diagnostic ZIP was reviewed, its ZIP CRC checks passed, and its SHA-256 was recalculated. The report contains per-digit native clock readings, command durations, final verification windows and restoration outcomes for all 15 cases. The archive also contains before-and-after keyboard accessibility snapshots. The table in Section 4 is a sanitized transcription of measurements, not synthetic data. Raw archives and proprietary automation code are not distributed.

The evidence covers one physical device, one iOS version, one clock format, and a deliberately selected set of test values. The manual hour-range pattern has not been independently replicated across all values, devices or versions. The test is not evidence of a regression from any specific earlier iOS release. The implementation-level explanation is a hypothesis supported by observed state transitions; confirmation would require additional evidence from Apple or independent investigation. Input timeouts observed in separate experiments are outside this report's scope and should not be conflated with the numeric validation behavior.

## References

1. Apple, [Human Interface Guidelines — Pickers](https://developer.apple.com/design/human-interface-guidelines/pickers). Describes keyboard entry and the conventional minute range.
2. Appium, [XCUITest Driver — Execute Methods](https://appium.github.io/appium-xcuitest-driver/latest/reference/execute-methods/). Documents `mobile: performIoHidEvent`.
3. MacRumors Forums, [iOS 18 Beta 6 — Bug Fixes, Changes, and Improvements, page 12](https://forums.macrumors.com/threads/ios-18-beta-6-bug-fixes-changes-and-improvements.2433469/page-12), August 2024. Community reports of premature keyboard dismissal; not the same failure pattern.
4. Reddit, [Can't enter a time by typing anymore, must scroll?](https://www.reddit.com/r/iPhone15Pro/comments/1ga68s8/), October 2024. Related community observation, not independent verification of this report.

## AI assistance

ChatGPT assisted with technical research, experimental design, evidence analysis and manuscript preparation. Empirical findings are based on physical-device experiments. No proprietary automation library or derivative implementation is included.
