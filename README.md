# Kuwait: court rulings and advisory opinions

Part of [lexifina/global-law](https://github.com/lexifina/global-law), one git history for every country's law: this is Kuwait's case law, which global-law reads at `kuwait/national/caselaw/`.

Rulings of Kuwait's courts (Court of Cassation محكمة التمييز, Constitutional Court المحكمة الدستورية, Court of Appeal and Court of First Instance) and advisory opinions of the Fatwa and Legislation Department, one file and one commit per decision, dated at noon Asia/Kuwait on the day of the ruling or opinion. Layout: `<court>/<year>/[<chamber>/]<number>.md`, each with YAML front matter (court, case, date, url, source).

Currently: 1,460 decisions from 1975-04-30 to 2015-07-13 (14.6% of an estimated 10,000 published decisions of the superior courts; no official total is published). 1,416 Court of Cassation principles files; 44 law.gov.kw archive copies (full rulings and opinions). By court: محكمة التمييز 1,453, فتاوى إدارة الفتوى والتشريع 7. 387 held back as protected matters (personal status, juveniles, sexual offences, health, asylum: family 324, sexual offence 18, minor 42, health 2, asylum 1).

Sources, named in every commit (`Source:`) with their status:
- Internet Archive copies of the former law.gov.kw database of the Fatwa and Legislation Department (host no longer resolves): full Court of Cassation rulings and Fatwa opinions.
- mohamah.net (محاماة نت), an Arab legal-information site that reproduces Kuwaiti Court of Cassation principles with their citations (`(الطعن 98/2001 عمالي جلسة 4/2/2002)`) and some full rulings. A principles file holds the principles of one judgment as reproduced there, not the full judgment, and says so in its front matter (`content:`) and commit (`Content:`). Secondary copy; verification against the official text pending.
- The Constitutional Court's own published volumes (www.cck.moj.gov.kw/ar/IssueCCK, Internet Archive copies), where the PDF has a text layer.

Lexifina's work is CC0. The texts are official publications; the sources' terms are listed in LICENSE.
