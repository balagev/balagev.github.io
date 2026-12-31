---
title: "Custom sensitive info types as code: Hungarian and Austrian company IDs in Purview"
description: >-
  Purview has built-in SITs for Hungarian and Austrian personal IDs, but not for company IDs. I extended a CSV-to-rule-package script with regex,
  checksum validators and safe updates, then tested it with Test-DataClassification, DLP and auto-labeling.
date: 2027-02-18 09:00:00 +0100
categories: [Data Security, Microsoft Purview]
tags: [microsoft purview, sensitive information types, dlp, auto-labeling, powershell, information protection]
image:
  path: /assets/img/posts/purview-custom-sit-as-code/cover-custom-sits.webp
  alt: "A CSV becomes an XML rule package that recognizes a company tax number by its check digit"
---

Purview knows a Hungarian TAJ number. It doesn't know a Hungarian company tax number.

The built-in sensitive information types (SITs) cover personal IDs well: social security number, personal tax ID, passport, driver's license, for both Hungary and Austria. EU VAT numbers are there too. But contracts and invoices are full of *company* IDs: the Hungarian tax number (adószám), the company registration number (cégjegyzékszám), the Austrian Firmenbuchnummer. I didn't find a built-in SIT for those. (Some countries do have one, for example there is an "Australian Company Number".)

So I needed custom ones. And I wanted them in a file I can review, test and update, not as clicks in a portal.

> All IDs in this post are made up. They only have a valid check digit.
{: .prompt-tip }

## The starting point

Santosh Pargi published a nice script on the Microsoft Tech Community: [a CSV goes in, a rule package XML comes out](https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/automating-purview-custom-sensitive-information-type-creation-from-csv-with-powe/4584050), and it can upload it too. The CSV idea is great, because people who know the data can edit it without knowing the XML.

It's made for keywords, and the article says so clearly. For company IDs I needed more:

- **Regex and checksum.** A tax number is a pattern, not a word.
- **Updates.** The script creates new GUIDs on every run and stops if the SIT name already exists.
- **Shorter keywords.** It allows 100 characters per keyword. The Purview limit on Microsoft Learn is 50. I think I know where the 100 comes from, more on that below.

I kept the idea and wrote my own generator around it. The scripts, tests and samples are on GitHub: [purview-custom-sits-as-code](https://github.com/balagev/purview-custom-sits-as-code).

## The CSV

I added four columns. The original six-column format still works, those rows are simply treated as keywords.

```
SITName,Description,PrimaryType,PrimaryElement,ValidatorType,ValidatorParams,SupportingElement,Proximity,ConfidenceLevel,EntityGuid
```

This is the tax number (one row, wrapped here):

```
HU Company Tax Number, ..., Regex,
\b(\d{8}-[1-5]-\d{2}|\d{8}[1-5]\d{2})\b,
Checksum, "Weights=1,3,7,9,1,3,7,0,0,0,0;Mod=10;CheckDigit=8",
adószám|adószáma|cég adószáma|tax number|Steuernummer|company tax ID, 300, High, ba3a1f58-...
```

Two rows with the same name become two patterns of one SIT. I use this for the company registration number: with the `Cg.` prefix it's high confidence, without the prefix it needs a keyword nearby and it's only medium.

One small trap: my first list had `FN` as a supporting keyword for the Firmenbuchnummer. But the regex already starts with `FN`, so that "extra evidence" would always be there. A supporting keyword has to be something the pattern doesn't contain.

## Regex rules Purview enforces

A pattern that works in a regex tester can still be rejected at upload. These are the rules that mattered to me:

- Exactly **one capturing group**. Everything else is `(?:...)`.
- No `.*` or `.+` **inside a group**.
- No `{0,m}` or `{1,m}` repeaters **inside a group**.

I also keep `^`, `$` and lookarounds out, to stay on the safe side.

The third rule caught me. My first Firmenbuchnummer pattern was:

```
FN\s?(\d{1,6}\s?[a-z])
```

It looks harmless, but `\d{1,6}` is in the group. So now the lengths are listed one by one: `\d{6}[a-z]|\d{6}\s[a-z]|\d{5}[a-z]|...`. Ugly, but it follows the rule. The generator checks all this before it writes any XML.

## The checksum trick

The eighth digit of a Hungarian tax number is a check digit. You multiply the first seven digits by 9, 7, 3, 1, 9, 7, 3, add them up, and then:

```
check digit = (10 - sum % 10) % 10
```

Purview has a checksum validator, but it compares the check digit with plain `sum % mod`. There is no "10 minus" step in the basic formula.

The fix is in the weights. Replace each weight with 10 minus itself: 9 → 1, 7 → 3, 3 → 7, 1 → 9. Then `sum % 10` gives the right digit directly:

```
Weights = 1,3,7,9,1,3,7,0,0,0,0
Mod = 10
CheckDigit = 8
```

The zeros are for the check digit itself and for the VAT and county codes. Hyphens don't matter, the validator counts only digits.

In the rule package it looks like this. The regex points to the validator by its ID (I shortened the IDs here):

```xml
<Validators id="Validator_HU_Tax">
  <Validator type="Checksum">
    <Param name="Weights">1,3,7,9,1,3,7,0,0,0,0</Param>
    <Param name="Mod">10</Param>
    <Param name="CheckDigit">8</Param>
  </Validator>
</Validators>
<Regex id="Regex_HU_Tax" validators="Validator_HU_Tax">\b(\d{8}-[1-5]-\d{2}|\d{8}[1-5]\d{2})\b</Regex>
```

Locally I compared this with the original formula on 300 random numbers. It accepted exactly one check digit each time, the right one. It also caught every single-digit typo I tried.

And in the tenant? It works there too. Purview found all three tax numbers with a valid check digit, with high confidence, and ignored the one where the digit was off by one. I didn't need the `ModCoefficient` parameter.

## The schema on Learn can't validate a checksum

I wanted to validate the XML before upload. Microsoft Learn has the XSD at the end of the article, so I copied it. Three surprises:

1. **It doesn't load.** The schema namespace is `https://www.w3.org/2001/XMLSchema`. The real one starts with `http://`. It's a name, not a link, so one letter breaks it.
2. **It doesn't know validators.** There is no `Validators` element and no `validators` attribute in it. Any package with a checksum fails, even one built like the samples in the same article.
3. **It allows 100 characters per keyword.** The text of the article says 50. That's probably where the 100 in the original script comes from.

I keep two files in the project: the published schema, and a patched one with every change marked.

And one more: in the checksum sample on that page, the validator is called `EmployeeIDChecksumValidator`, but the regex points to `ChecksumValidator`. If you copy it, the reference goes nowhere. My generator checks that every reference has a target.

## Stable GUIDs and versions

Policies point to a SIT by its GUID. If every run creates a new one, your update is not an update. It's a new SIT, and your policies still look at the old one.

So I calculate the GUID from the SIT name (a version 5 UUID): same name, same GUID, on any machine.

```powershell
$namespace = [guid]'6f0b7a52-3c1e-4f0e-9d57-2b8f3f6f1a10'   # any fixed GUID, but never change it
$name      = 'sit:' + 'HU Company Tax Number'.ToLowerInvariant()

$bytes = [Convert]::FromHexString($namespace.ToString('N')) + [Text.Encoding]::UTF8.GetBytes($name)
$hash  = [Security.Cryptography.SHA1]::HashData([byte[]]$bytes)[0..15]
$hash[6] = ($hash[6] -band 0x0F) -bor 0x50   # version 5
$hash[8] = ($hash[8] -band 0x3F) -bor 0x80   # variant
[guid][Convert]::ToHexString([byte[]]$hash)  # ba3a1f58-e3d3-557f-9bf6-17378d5562e7
```

The script also writes it back to the CSV, so I can rename the SIT later and keep the GUID.

The version number matters too. Learn says that if you upload a changed package without a new version, Microsoft 365 won't deploy it. So my publish script reads the version in the tenant first and stops if mine isn't higher. This is the core of it (`Read-SitPackage` is my small helper that loads the XML):

```powershell
$local  = Read-SitPackage ./out/custom-sits.xml
$tenant = Get-DlpSensitiveInformationTypeRulePackage |
    ForEach-Object { Read-SitPackage $_.SerializedClassificationRuleCollection } |
    Where-Object Id -eq $local.Id

if ($tenant -and $local.Version -le $tenant.Version) {
    throw "The tenant has $($tenant.Version), the file is $($local.Version). Raise the version first."
}
```

It also stops if a SIT would disappear, because `Set-DlpSensitiveInformationTypeRulePackage` takes the whole package, not a single SIT.

I tried it with a small change. I added `company tax ID` as a keyword, raised the version from 1.0.0.0 to 1.0.1.0 and ran the update. Before it, "Company tax ID: ..." with a valid number gave no match. Right after the upload, the same text was a high-confidence match. The GUIDs were the same, and both policies still pointed to the right SITs. I didn't have to touch them.

Then I broke the rule on purpose: one more keyword, same version number. I expected an error, or an update that does nothing. I got neither. There was no error and no warning, and the new keyword worked, in `Test-DataClassification` and also in DLP, on a new file in SharePoint.

So in my lab the version number didn't matter. I still wouldn't rely on that. It was one small test in one tenant, and Learn says to raise it. There is a practical reason too: without a new version, you can't tell which content is in the tenant. That's why my script still stops.

## `-WhatIf` doesn't work here

I nearly relied on `-WhatIf` for the dry run. Then I read the parameter description of the policy cmdlets, for example `New-DlpCompliancePolicy`:

> The WhatIf switch doesn't work in Security & Compliance PowerShell.
{: .prompt-warning }

So the scripts do it themselves. `-CheckOnly` signs in, reads, prints the plan and stops before the first write command. The tests replace the write cmdlets with dummies and check that none of them is called.

## Test before you build a policy

There are 20 small text files: 9 that should match and 11 that shouldn't. The second group is the more useful one:

| Sample | Why it must not match |
|---|---|
| Tax number with a wrong check digit | off by one |
| Tax number with VAT code 9 | only 1–5 are allowed in the pattern |
| Valid tax number, no keyword nearby | not enough evidence |
| 12 digits next to "adószám" | too long |
| `Cg. 99-09-...` | court codes go from 01 to 20 |
| "Press FN ... x to continue" | looks like a Firmenbuchnummer, but isn't |

Locally all 20 behave as expected. But my local test uses .NET regex, and Purview uses Boost.RegEx. The real answer comes from `Test-DataClassification`, which runs the text through Microsoft's own engine:

```powershell
$r = Test-DataClassification -TextToClassify $text -ClassificationNames $sitIds
$r.ClassificationResults
```

The result: **20 out of 20**, the same as in my local test. The matches from the report:

| Sample | SIT | Confidence |
|---|---|---|
| Tax number with hyphens | HU Company Tax Number | 85 |
| Tax number without hyphens | HU Company Tax Number | 85 |
| Tax number, German keyword | HU Company Tax Number | 85 |
| `Cg.` prefix | HU Company Registration Number | 85 |
| No prefix, keyword nearby | HU Company Registration Number | 75 |
| `FN` with six digits | AT Firmenbuchnummer | 85 |
| `FN` with two digits | AT Firmenbuchnummer | 85 |
| Project code | Internal project code | 85 |
| Project codename | Project codenames | 75 |

The 11 negative samples returned nothing.

One thing about the output, because it broke my first run: the results are hashtables, not normal objects, and there is one row per confidence level. A single high confidence match came back three times, with 65, 75 and 85. If you just count the rows, you count too much. My script keeps the highest level per SIT.

The Test button in the portal shows the same thing. One tax number, three results:

{% include screenshot.html src="/assets/img/posts/purview-custom-sit-as-code/sit-test.webp" alt="Match results of the SIT test in the Purview portal: the same tax number is listed with low, medium and high confidence, with the keyword Adószám as supporting element" caption="One match, listed three times: low, medium and high" %}

And this is how the new SITs look in the portal. The publisher column makes them easy to find:

{% include screenshot.html src="/assets/img/posts/purview-custom-sit-as-code/sit-list.webp" alt="Sensitive info types page in Purview with three custom SITs published by Custom SITs as code and one built-in SIT from Microsoft" caption="My SITs next to a built-in one" %}

## DLP and auto-labeling, in simulation

The last script creates a DLP policy and an auto-labeling policy, both in simulation mode, both with high confidence, and both only for the site I name. There is no "all locations" default.

If you script auto-labeling, read my earlier post first: [6 things that broke my Purview auto-labeling script](/posts/purview-auto-labeling-powershell-gotchas/). I use the same patterns here.

Two small things went wrong on my first run:

- **`-GenerateAlert SiteAdmin` was rejected**, although Learn lists `SiteAdmin` as a valid value. The service wanted a real email address.
- **The script didn't stop.** The DLP policy was there, but it had no rule, and everything after it ran as if nothing had happened, even with `$ErrorActionPreference = 'Stop'`. So now the script reads the rule back after creating it, and stops if it's missing.

There is also one new trap with custom SITs. **Files that were already in SharePoint before the SIT existed haven't been checked for it.** Auto-labeling simulation works with the classification results that are already there, and restarting it doesn't reclassify anything. You have two ways out:

- Upload or edit the files after the SIT is in place. Good enough for a lab.
- Run an on-demand classification scan. Check the cost estimate first, it can be pay-as-you-go. Also check your *active* policies: fresh results can trigger them, even if the policy you're testing is only in simulation.

I took the first way. The SITs were already in the tenant when I uploaded eight Word files: five with company IDs, three negative samples. About 20 minutes later I started the auto-labeling simulation, and it finished in 52 seconds. That's a tiny site, so don't expect the same in production.

It found **four matches: three tax numbers and one registration number**. That's what I expected. The fifth file with an ID has a registration number without the `Cg.` prefix, so it's only medium confidence, and the policy asks for high. None of the three negative samples is in the list.

{% include screenshot.html src="/assets/img/posts/purview-custom-sit-as-code/autolabel-overview.webp" alt="Simulation overview of the auto-labeling policy: simulation complete, 52 seconds, 4 matched items, 3 for HU Company Tax Number and 1 for HU Company Registration Number" caption="Simulation complete: four matches in SharePoint" %}

{% include screenshot.html src="/assets/img/posts/purview-custom-sit-as-code/autolabel-items.webp" alt="Items to review tab with four Word files: tax-german-keyword, tax-hyphens, tax-plain and cg-prefix" caption="The four files I expected, and nothing else" %}

The DLP simulation was a different story. Same site, same files, same condition, but after 17 hours it still had zero matches. No error, no warning. I ran `Set-DlpCompliancePolicy -StartSimulation $true`, waited two more hours, and still nothing. Learn says a DLP simulation evaluates [existing SharePoint files too, and that it can run for up to 15 days](https://learn.microsoft.com/purview/dlp-simulation-mode-learn). So maybe I was just impatient. But on a site with eight files, I expected something sooner.

So I uploaded one new Word file with a valid tax number. DLP found it in 35 seconds. The SIT and the rule were fine, then. The old files just weren't being scanned, and the portal gave a hint: the status for SharePoint was "Real-time".

{% include screenshot.html src="/assets/img/posts/purview-custom-sit-as-code/dlp-realtime.webp" alt="DLP simulation overview in progress: 2 matches found, scanning status for SharePoint is Real-time" caption="Before: SharePoint is only scanned in real time. The two matches are the same new file, listed twice" %}

Then I clicked **Restart the simulation** in the portal. When I checked an hour later, the status was "Completed", with **five matches**: the same four files as in auto-labeling, plus the new one. Again, none of the negative samples.

{% include screenshot.html src="/assets/img/posts/purview-custom-sit-as-code/dlp-items.webp" alt="Completed DLP simulation, Items for review tab with five Word files: tax-german-keyword, tax-hyphens, cg-prefix, tax-plain and tax-new-file" caption="After the restart in the portal: all five files" %}

I saw this once, in one tenant, so I can't say that the PowerShell parameter never works. But if your DLP simulation finds nothing, look at the status under "Scanning per location" before you start changing your SIT. If it says "Real-time", try the restart button in the portal.

## Limits, and what I'd do differently

- **The check letter of the Firmenbuchnummer isn't validated.** I didn't find a source for the algorithm that I trust, so the SIT needs a keyword nearby instead.
- **10 rule packages per tenant, 50 SITs per package.** One package for all your custom SITs is better than one per project.
- **Package size:** Learn gives 150 KB on one page and suggests 770 KB on another. I check for the smaller one. My five SITs are at 12 KB.
- **Start with the negative samples.** I wrote the patterns first. Next time I'd collect the numbers that must *not* match first.

A small bonus from the docs: the keyword list of the built-in TAJ SIT also has VAT terms in it, like "áfa" and "közösségi adószám". So a nine-digit number that happens to pass the TAJ checksum next to the word "áfa" can be a high-confidence match. If you see strange TAJ hits on invoices, look there first.

## Sources

- [Automating Purview Custom SIT Creation from CSV with PowerShell (Santosh Pargi)](https://techcommunity.microsoft.com/blog/coreinfrastructureandsecurityblog/automating-purview-custom-sensitive-information-type-creation-from-csv-with-powe/4584050)
- [Create a custom SIT using PowerShell](https://learn.microsoft.com/purview/sit-create-a-custom-sensitive-information-type-in-scc-powershell)
- [Regex validators and additional checks](https://learn.microsoft.com/purview/sit-regex-validators-additional-checks)
- [Modify a custom SIT in PowerShell](https://learn.microsoft.com/purview/sit-modify-a-custom-sensitive-information-type-in-powershell)
- [Sensitive information type limits](https://learn.microsoft.com/purview/sit-limits)
- [Test-DataClassification](https://learn.microsoft.com/powershell/module/exchangepowershell/test-dataclassification)
- [New-DlpCompliancePolicy](https://learn.microsoft.com/powershell/module/exchangepowershell/new-dlpcompliancepolicy)
- [Hungarian Social Security Number (TAJ) SIT](https://learn.microsoft.com/purview/sit-defn-hungary-social-security-number)
- [Auto-labeling classification and simulation concepts](https://learn.microsoft.com/purview/auto-label-classification-simulation)
- [On-demand classification](https://learn.microsoft.com/purview/on-demand-classification)
