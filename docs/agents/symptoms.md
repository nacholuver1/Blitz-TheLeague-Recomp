# Symptoms table (Blitz: The League)

Player-words symptom | usual cause, file, function | first cheap check. Fixed rows are marked.

| Symptom | Usual cause (file, function) | First cheap check |
|---|---|---|
| **Fixed 1.2.7.** Game "freezes" after the in-game menu (F1 / Guide) is closed with B, Esc or "Close menu": picture still moves, controller does nothing | The menu closed itself by returning false from `Draw()`; the SDK's ImGui host drops such a dialog without telling the overlay registry, so the input block taken for `WantsExclusiveInput()` was never released and every pad read stayed neutral. Fix: `blitz/src/blitz_menu.cpp` `BlitzMenu::Draw` posts `ShowOverlay(kMenuOverlayName, false)` instead. | Run with `--blitz.frame_diag=true`: frames keep counting after the "freeze" means input, not a hang. Closing with F1 instead works. |
| Game stuck at a black window during startup, one CPU core busy, GPU idle (seen once in ~14 boots with the game limited to 4 cores) | Not found; a guest thread loops while another keeps setting a kernel event (startup handshake) | Attach lldb (`thread backtrace all`), compare with `work\stacks_boot_hang_6x.txt` |
| Windows Defender quarantines blitz.exe (Trojan:Win32/Wacatac.B!ml), VirusTotal 1/68 Microsoft | Microsoft's machine-learning verdict on the unsigned exe; in 1.2.7 tipped by a VERSIONINFO resource (removed) | Scan the exact release exe (`vt_check.py`), clean-folder start; rebuild one change at a time |
