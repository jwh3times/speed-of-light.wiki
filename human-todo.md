# Human to-do

Actions only the maintainer can take, each with its issue. Pages keep their names for good, because issues link to them. A page stays here, marked done, after its issue closes.

| Page | Issue | Status |
| --- | --- | --- |
| [Service acceptance run](Service-Acceptance-Run-2026-11-26) | [#35](https://github.com/jwh3times/speed-of-light/issues/35) | Done 2026-11-27: every step passed |
| [Owner-only docs for the Windows service](Owner-Docs-Windows-Service-2026-11-26) | [#36](https://github.com/jwh3times/speed-of-light/issues/36) | Done 2026-11-27: PR #40, v0.2.1 |
| [Write self-test on the RTX 3080 Ti](Hardware-Selftest-RTX-3080-Ti-2026-11-27) | [#14](https://github.com/jwh3times/speed-of-light/issues/14) | Done 2026-12-11: power limit and clock offsets verified on 621.47 (PR #97, v0.10.7), fan control after the #95 fix (PR #101, v0.10.9); report #96 |
| [Recruit hardware testers](Recruit-Hardware-Testers-2026-11-27) | [#15](https://github.com/jwh3times/speed-of-light/issues/15) | To do (best after #14) |
| [Name and branding check](Name-And-Branding-Check-2026-11-27) | [#21](https://github.com/jwh3times/speed-of-light/issues/21) | To do (decision) |
| [GUI stack: Tauri or WinUI 3](GUI-Stack-Decision-2026-11-27) | [#22](https://github.com/jwh3times/speed-of-light/issues/22) | Done 2026-12-08: Tauri, ADR 0004 (v0.3.11) |
| [Who may send writing requests over the pipe](Pipe-Write-Access-Decision-2026-11-27) | [#34](https://github.com/jwh3times/speed-of-light/issues/34) | To do (decision) |
| [Owner-only docs for the service config](Owner-Docs-Service-Config-2026-11-27) | [#47](https://github.com/jwh3times/speed-of-light/issues/47) | Done 2026-11-27: PR #50, v0.3.1 |
| [Service config acceptance run](Service-Config-Acceptance-Run-2026-11-27) | [#48](https://github.com/jwh3times/speed-of-light/issues/48) | Done 2026-11-28: every step passed on v0.3.2 (v0.3.0 found [#51](https://github.com/jwh3times/speed-of-light/issues/51), fixed in v0.3.2) |
| [GUI smoke check](GUI-Smoke-Check-2026-12-08) | [#72](https://github.com/jwh3times/speed-of-light/issues/72) | Done 2026-12-11 on v0.10.13: 34 steps passed, optional 10 and 11 skipped; step 30 failed ([#106](https://github.com/jwh3times/speed-of-light/issues/106)) and step 36 failed ([#107](https://github.com/jwh3times/speed-of-light/issues/107), not reproducible: the step expected the wrong key, corrected 2026-12-12) |
| [Owner-only docs for the GUI skeleton](Owner-Docs-GUI-Skeleton-2026-12-08) | [#73](https://github.com/jwh3times/speed-of-light/issues/73) | Done 2026-12-12: PR #110, v0.10.15 (MON-6 and GUI-1 to GUI-4 done; GUI-5 in part until [#107](https://github.com/jwh3times/speed-of-light/issues/107), which didn't reproduce; see [#116](https://github.com/jwh3times/speed-of-light/issues/116)) |
| [Startup profile acceptance run](Startup-Profile-Acceptance-Run-2026-12-08) | [#78](https://github.com/jwh3times/speed-of-light/issues/78) | To do (use v0.11.0 or later, which has the [#106](https://github.com/jwh3times/speed-of-light/issues/106) fix, to include the next-start checks) |
| [Owner-only docs for set-startup-profile](Owner-Docs-Set-Startup-Profile-2026-12-08) | [#79](https://github.com/jwh3times/speed-of-light/issues/79) | To do (#63 merged in v0.7.0; can share a PR with #73) |
| [GUI startup profile re-check](GUI-Startup-Profile-Recheck-2026-12-12) | [#111](https://github.com/jwh3times/speed-of-light/issues/111) | To do (the [#106](https://github.com/jwh3times/speed-of-light/issues/106) fix is out in v0.11.0) |
| [Owner-only docs: PRD GUI-2 after #106](Owner-Docs-PRD-GUI-2-2026-12-12) | [#112](https://github.com/jwh3times/speed-of-light/issues/112) | To do (the [#106](https://github.com/jwh3times/speed-of-light/issues/106) fix merged in PR #113, v0.11.0; can share a PR with #79) |
| [Owner-only docs: PRD GUI-5 after #107](Owner-Docs-PRD-GUI-5-2026-12-12) | [#116](https://github.com/jwh3times/speed-of-light/issues/116) | To do (#107 not reproducible, closed 2026-12-12; can share a PR with #112 and #79) |
| [Server identity acceptance run](Server-Identity-Acceptance-Run-2026-12-13) | [#126](https://github.com/jwh3times/speed-of-light/issues/126) | To do ([#18](https://github.com/jwh3times/speed-of-light/issues/18) is out in v0.12.0; use it or later) |
| [Owner-only docs: server identity](Owner-Docs-Server-Identity-2026-12-13) | [#127](https://github.com/jwh3times/speed-of-light/issues/127) | To do ([#18](https://github.com/jwh3times/speed-of-light/issues/18) merged in PR #128, v0.12.0; can share a PR with #79, #112 and #116) |
| [App rules acceptance run](App-Rules-Acceptance-Run-2026-12-14) | [#132](https://github.com/jwh3times/speed-of-light/issues/132) | To do ([#19](https://github.com/jwh3times/speed-of-light/issues/19) is out in v0.13.0; use it or later) |
| [Owner-only docs: PRD PRO-4 after app rules](Owner-Docs-PRD-PRO-4-2026-12-14) | [#133](https://github.com/jwh3times/speed-of-light/issues/133) | To do ([#19](https://github.com/jwh3times/speed-of-light/issues/19) merged in PR #134, v0.13.0; can share a PR with #79, #112, #116 and #127) |
| [App icon scaling check](Icon-Scaling-Check-2026-12-18) | [#167](https://github.com/jwh3times/speed-of-light/issues/167) | To do ([#163](https://github.com/jwh3times/speed-of-light/issues/163) is out in v0.15.2; use it or later) |
| [sol record Ctrl+C check](Record-Ctrl-C-Check-2026-12-20) | [#179](https://github.com/jwh3times/speed-of-light/issues/179) | To do ([#151](https://github.com/jwh3times/speed-of-light/issues/151) is out in v0.20.0; use it or later) |
