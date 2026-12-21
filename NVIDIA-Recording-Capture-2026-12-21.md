# Read-only NVIDIA recording

Record the outcome in [#188](https://github.com/jwh3times/speed-of-light/issues/188).
This follows [#156](https://github.com/jwh3times/speed-of-light/issues/156) and
[#20](https://github.com/jwh3times/speed-of-light/issues/20).

1. On Windows with an NVIDIA GPU and its driver, unpack the Windows x64 zip from
   [v0.24.0](https://github.com/jwh3times/speed-of-light/releases/tag/v0.24.0) or later
   into a fresh directory. Open an ordinary PowerShell there. Leave the service and GPU
   settings alone. These commands only read the device.
2. Record 30 seconds of normal activity. Check that each command exits successfully
   (`$LASTEXITCODE` is zero) before continuing.

   ```powershell
   .\sol.exe --version
   .\sol.exe record --duration 30 --interval-ms 1000 --out nvidia.json
   .\sol.exe recording validate nvidia.json
   .\sol.exe recording inspect nvidia.json
   ```

3. Look for hardware origin, the NVIDIA backend, expected model and driver, roughly 30
   polls and plausible readings. Note missing sensors and failed reads. If no GPU was
   sampled, report that result. If capture stopped unexpectedly, keep any partial file
   private and use a fresh directory for a retry.
4. Check that a five-second selection can stand alone.

   ```powershell
   .\sol.exe recording extract nvidia.json --from 5 --to 10 --out clip.json
   .\sol.exe recording validate clip.json
   .\sol.exe recording inspect clip.json
   ```

   Expect the selection [5, 10), the same recording ID and GPU pseudonyms, and only
   polls starting in that interval.
5. Review both JSON files locally for raw device IDs, serials, PCI addresses, paths,
   usernames, absolute timestamps and free-form driver messages. Keep both files private
   if anything looks identifying. Post only reviewed results in #188, including the
   build, model, driver and checks above. Keep the full capture local. Report a privacy
   concern through the project's private security reporting channel.
