# SE_HW_FAT dependency patch

This branch includes upstream NPOI master at
3e325204a5be93f04cf13b324ce80774a2567a40 and carries temporary dependency patches
pending an official update in https://github.com/nissl-lab/npoi.

The SE_HW_FAT repository pins a commit from this fork so local and CI restores use
identical dependency declarations. Keep NuGet auditing and warnings-as-errors
enabled. Reassess these patches when upstream ships equivalent dependency updates.

Changes relative to upstream master:

- Update System.Security.Cryptography.Xml from 10.0.13 to 10.0.16. Its transitive
  Microsoft.Bcl.Cryptography dependency is affected up to 10.0.15 by the
  high-severity advisory GHSA-jhxf-6qff-p2jg, which fails the restore.
- Update the centrally pinned System.Security.Cryptography.Pkcs dependency from
  10.0.13 to 10.0.16 for the same reason.
- Update System.Formats.Asn1 from 10.0.13 to 10.0.16 to use the same servicing level.
- Update BouncyCastle.Cryptography from 2.6.2 to 2.7.0.
- Update ExtendedNumerics.BigDecimal from 2025.1001.2.129 to 3003.2.0.161 and
  follow its rename of `SignifigantDigits` to `SignificantDigits` in
  `main/SS/Util/DoublePrecisionHelper.cs`.
- Update SkiaSharp and SkiaSharp.NativeAssets.Linux.NoDependencies from 3.119.4 to
  4.153.1 and measure text through `SKFont` in `XSSFClientAnchor` and `XSSFSheet`.

Validation commands (from the fork root, using .NET SDK 10):

```powershell
dotnet restore ooxml/NPOI.OOXML.Core.csproj --source https://api.nuget.org/v3/index.json --force --no-http-cache -p:NuGetAuditMode=all
dotnet build ooxml/NPOI.OOXML.Core.csproj -f net10.0 --no-restore --verbosity minimal
```
