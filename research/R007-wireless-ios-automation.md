# Wireless iOS Automation: Tunnel Recovery, Command Failure and Appium Session Survival

**Author:** Ievgen K.  
**Affiliation:** Independent researcher  
**Research profile:** [AutomationResearcher](https://github.com/AutomationResearcher)  
**License:** [Creative Commons Attribution 4.0 International](https://creativecommons.org/licenses/by/4.0/)  
**Experiment date:** December 9, 2026  
**Status:** Preliminary experimental technical report; independent replication pending.

## Abstract

Wireless automation of a physical iOS device requires more than a discoverable device or a registered RemoteXPC tunnel. This report separates device discovery, remote service availability, registry consistency, individual WebDriver command completion and Appium session continuity. In five diagnostic experiments, a targeted Bonjour-based tunnel was established despite an empty native usbmuxd inventory, a tunnel recovered after an extended Wi-Fi interruption without a daemon restart, and an independently updated tunnel registry enabled subsequent application tests. Two active-session experiments demonstrated successful UI source retrieval using the original Appium session after recovery. In one of these experiments, a read-only command submitted during the interruption failed after 5.015 seconds with HTTP 500 and a socket hang-up error, yet subsequent commands succeeded on the same session. A separate multilingual batch passed all 12 application tests across four locale configurations but failed its production-tunnel restoration check. These results support cautious use of wireless transport and explicit readiness verification; they do not establish uninterrupted command execution or production-grade reliability.

## 1. Scope and prior work

Bonjour-based device discovery, remote service tunneling and Appium's tunnel registry are existing capabilities. The pymobiledevice3 documentation describes discovery over `mobdev2`, and Appium describes its RemoteXPC transport and real-device tunnel integration. Earlier reports also document socket errors after changing an iOS device's Wi-Fi or airplane-mode state. The contribution here is a set of measured integration observations, not a claim to have invented wireless iOS automation, dynamic registries or automatic reconnection.

The research question was whether an isolated wireless test setup could prepare a physical device, execute UI tests, recover from connectivity loss and resume use of an existing Appium session. The study also examined why a successful test run is not sufficient evidence of reliable infrastructure cleanup.

## 2. Environment and method

The experiments used one physical iPhone running iOS 26.5, an Intel Mac, Appium 4.0.2 and XCUITest driver 13.8.5. The diagnostic logs identify pymobiledevice3 11.72.0 in the experiment environment. The phone was previously paired with the host and connected to a local Wi-Fi network. The experimental setup used a separate Bonjour-based tunnel daemon and an isolated Appium registry; the production tunnel service was isolated during the tests. The target application is deliberately unnamed and no application-specific automation code is included.

The five experiment archives include structured results, timestamps, tunnel logs, registry logs, Appium logs and, where applicable, JUnit XML reports. Measurements in this article were checked against the supplied archives. The original archives are retained privately because they include identifying metadata and application-specific information.

Tests distinguished the following states:

- Native usbmuxd inventory visibility versus targeted wireless discovery.
- Presence of a daemon endpoint versus successful Remote Service Discovery (RSD).
- Current registry endpoint versus obsolete endpoint.
- Existence of a WebDriver session versus successful execution of commands on that session.
- Application test success versus successful restoration of the original infrastructure.

Wi-Fi interruptions were introduced manually through the device's Settings UI. Operator confirmation and polling affect the reported timing boundaries. The report does not claim that the physical link was restored at an exactly measured instant.

## 3. Multilingual application testing

The isolated multilingual batch produced the following independently checked JUnit results. Durations are elapsed batch measurements, including orchestration and configuration overhead, rather than measurements of wireless transport speed.

| System locale | Tests passed | Failures | Errors | Skipped | Elapsed (s) |
|---|---:|---:|---:|---:|---:|
| English (Canada) | 1 | 0 | 0 | 0 | 32.654 |
| Polish (Poland) | 5 | 0 | 0 | 0 | 170.552 |
| Arabic (Saudi Arabia) | 5 | 0 | 0 | 0 | 174.794 |
| English (United States) | 1 | 0 | 0 | 0 | 105.449 |
| Total | 12 | 0 | 0 | 0 | 483.449 |

The initial US English configuration was restored. During each of three primary-language transitions, the first two recorded attempts to reconnect using classic Bonjour device discovery failed with a device-not-found message; subsequent locale verification succeeded. This indicates a temporary discovery or connection interruption in the tested sequence, but the logs alone do not locate its root cause or prove that every other communication channel remained continuously available.

**Negative result:** although all application tests passed, the experiment failed its production-tunnel restoration check. Service registration and registry restoration were reported successful, but the production device tunnel was not ready at the final check. The overall experiment exit code was 1. The application test result and infrastructure cleanup result must therefore be reported separately.

## 4. Targeted tunnel recovery

A targeted Bonjour-based daemon discovered the paired device despite an empty native usbmuxd inventory. RSD verification returned 74 services, including the remote testmanager service. The original tunnel remained registered during an initial stability observation.

Following manual Wi-Fi disablement, a roughly 150-second timed interruption window was monitored. The endpoint was not removed immediately; the recorded loss-detection time was 59.078 seconds. This is a measured observation from the monitoring procedure, not a universal timeout or a precise physical link-loss measurement.

After Wi-Fi was re-enabled and reconnection confirmed, the experiment reported verified recovery in 1.713 seconds. The replacement tunnel had a different address and port, and RSD verification again found 74 services including the remote testmanager service. The same daemon process remained in use; it was not restarted to recover the tunnel.

The initial production service was already not running and its tunnel was not ready. Cleanup restored the production service registration, with its tunnel still not ready. That experiment established native diagnostic tunnel recovery, not successful recovery of an initially running production tunnel.

## 5. Dynamic registry integration

A separate experiment assessed whether a registry could reflect changes in a wireless daemon's endpoint while the diagnostic Appium process remained running. The old entry disappeared during interruption; a replacement endpoint and service catalog were published after reconnection.

A single application smoke test passed before interruption and a separate single smoke test passed after recovery. Both recorded zero failures, errors and skips. The daemon, registry and Appium processes were unchanged. This demonstrates the feasibility of new test sessions using a recovered endpoint in the tested integration. It does not, by itself, prove that a previously established session survived.

The experimental registry integration is described at the level of externally observable state changes only. Its implementation is not distributed here.

## 6. Active session survival without an in-flight command

An Appium session was created and its UI source retrieved successfully. Wi-Fi was then disabled manually. The tunnel and its registry entry were removed, but Appium's session inventory continued to include the original session.

After reconnection, a replacement tunnel was published. A fresh UI source request on the original session succeeded, and the same session was subsequently closed normally. The infrastructure processes remained unchanged.

This observation distinguishes session survival from mere session inventory presence: the session was actually used after recovery. It does not establish that all device-side processes or all transport connections remained unchanged during the outage.

## 7. Active session survival after a failed command

A further experiment intentionally submitted one read-only UI source command while the original tunnel was absent. The command was pending before the operator was prompted to reconnect. It failed with HTTP 500; the Appium error reported `socket hang up` while proxying the command.

| Measurement | Result |
|---|---:|
| UI source retrieval before interruption | 0.286 s |
| Read-only command during interruption | Failed after 5.015 s |
| UI source retrieval after recovery, original session | 1.654 s |
| Target application UI source after returning to it | 0.420 s |

The command completed unsuccessfully before the operator confirmed reconnection. The registry log also records an intermediate replacement endpoint that was subsequently removed before the final stable replacement appeared. Thus, the evidence does not support claiming that a command pending during an outage automatically resumes if Wi-Fi returns before its timeout. It supports the narrower finding that a failed command need not destroy the session.

After the final replacement endpoint was available, a UI source request succeeded on the original session while Settings was foregrounded. The target application was then brought back to the foreground, and its UI source was successfully retrieved with that same session. No new Appium session or infrastructure restart was required for this observed recovery.

The experiment verified read-only source retrieval and return to the target application, not successful replay of a failed mutating command. Automatically retrying a non-idempotent operation can create unintended duplicate actions and was not evaluated here.

## 8. Practical implications

- Treat device discovery, live service reachability, registry state and WebDriver command success as separate readiness signals.
- A registered endpoint can be stale. Verify actual service availability and account for endpoint replacement.
- A failed WebDriver command does not necessarily imply that the entire session is irrecoverable. Check the current session with a suitable read-only command before deciding to recreate it.
- Separate test outcomes from infrastructure teardown and restoration outcomes. A successful test suite does not excuse failed cleanup.
- Do not assume that a working wireless prototype has the same operational reliability as an established USB workflow.

USB remained the preferred production transport for this project. The results establish the feasibility of specific wireless workflows, not a requirement to replace USB.

## 9. Reproduction outline

An independent replication can use a dedicated, authorized test device, publicly available pymobiledevice3 and Appium tooling, and a simple test application. Check the installed versions' CLI help and documentation before selecting the Bonjour discovery and tunneling options. Avoid concurrent production sessions and use an isolated registry and diagnostic Appium process.

Establish the initial device and application state; record native inventory, targeted discovery, RSD verification, registry endpoint and a successful UI source request. In separate trials, interrupt Wi-Fi manually, observe endpoint removal and replacement, and test (a) a new session after recovery, (b) the original idle session after recovery, and (c) the original session after a failed read-only command. Record elapsed time using a monotonic clock, distinguish operator confirmation from physical link timing, and restore the initial device and host state. The complete independent reproducer is not yet published or independently validated.

## 10. Limitations

The study involved one device, one local network and a limited number of interruption trials. There was no matched USB versus Wi-Fi performance comparison. The measured timings should not be generalized to other devices, network conditions or software releases. The exact path used by every WebDriverAgent request was not independently traced; neither a wireless registry entry nor an empty usbmuxd inventory proves that all automation traffic used that same RemoteXPC tunnel. These results are not evidence of seamless recovery of in-flight commands, permanent session survival or production reliability. General-discovery failures versus targeted discovery, mentioned during earlier investigation, are not quantified here because these five archives do not establish a matched comparison. Independent reproduction with public tooling remains pending.

## References

1. [pymobiledevice3 — Bonjour command reference](https://doronz88.github.io/pymobiledevice3/latest/cli/bonjour/).
2. [pymobiledevice3 — CLI overview and connection options](https://doronz88.github.io/pymobiledevice3/latest/cli/).
3. [Appium XCUITest Driver — Remote XPC tunnels](https://github.com/appium/appium-xcuitest-driver/blob/master/docs/guides/remotexpc-tunnels-real-devices.md).
4. [Appium — appium-ios-remotexpc](https://github.com/appium/appium-ios-remotexpc).
5. [Appium issue #16197 — WebDriverAgent failure after Wi-Fi or airplane-mode changes](https://github.com/appium/appium/issues/16197) (prior example of a socket hang-up following a radio-state change; not the same experiment).
6. [Appium XCUITest Driver — troubleshooting](https://appium.github.io/appium-xcuitest-driver/latest/guides/troubleshooting/).

Public references reviewed December 9, 2026. The linked documentation can change; it should not be taken as a guarantee of behavior in the installed versions.

## AI assistance

ChatGPT assisted with technical research, experimental design, diagnostic analysis and manuscript preparation. Empirical findings are based on physical-device experiments. No private automation library, derivative code, raw diagnostic logs, personal identifiers or application-specific implementation details are distributed in this report.
