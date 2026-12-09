---
title: "Upgrading to APEX 26.2 with SQLcl Project 26.3"
date: 2026-11-27
description: Notes from upgrading a production SQLcl Project from APEX 26.1 and SQLcl 26.1.2 to APEX 26.2 and SQLcl 26.3.1, and the SQLcl Project workarounds it took.
tags:
  - sqlcl
  - sqlcl-project
  - oracle-apex
  - apexlang
  - liquibase
---

![A tortoiseshell cat stretched out on the floor, resting after play](/assets/images/2026-11-27/tired-frisbee.jpg)

Three weeks ago, after running my regression suite against SQLcl 26.3.1, I wrote that I was staying on 26.1. Then my client needed APEX 26.2, and that settled it.

> **Tired after play**
>
> This is Frisbee, resting after a good play session. That is roughly how I felt after this upgrade.
{: .callout .callout-question }

## TL;DR

> **Update, 7 December 2026: stage checksum fixed in SQLcl 26.3.2**
>
> A few days after I published this post, SQLcl 26.3.2 arrived with a fix for the APEX staging checksum bug. Great news! My <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t024" target="_blank" rel="noopener noreferrer">regression test 024</a> now passes against APEX 26.2: changing the application changes the checksum in the staged XML. The checksum repair script described below is no longer needed on 26.3.2. The original upgrade story below describes 26.3.1; this fix addresses the checksum issue, and the other findings need to be considered separately.
{: .callout .callout-question }

My client needed APEX 26.2 as soon as possible. APEX 26.2 requires SQLcl 26.3 or later, and without it I can't validate or compile the APEXlang that APEX 26.2 exports. So I upgraded, even though my regression tests told me to wait.

**Who this is for:** this post is about using **SQLcl Project** on SQLcl 26.3, the Liquibase-based release and deployment feature of SQLcl. All the struggles with export, stage and aliases below only affect you if you use SQLcl Project. If you use SQLcl, but not SQLcl Project or Liquibase, most of this post is not for you. Two parts may still be useful: [why APEX 26.2 needs SQLcl 26.3](#why-i-upgraded-anyway) if you work with APEXlang, and [the Vista theme subscription](#import-the-vista-style-subscription) that breaks the import into APEX 26.2.

**The good news:** it is doable. With a few workarounds, I now have a fully working environment on APEX 26.2 and SQLcl 26.3.1. The process is the same as for 26.1, with one addition I now consider essential: finish by re-importing every APEX application into production. And changeset splitting is now documented and works as described.

**The bad news:** two of the most basic SQLcl Project functions, export and stage, needed workarounds. `project export` puts APEXlang in a folder that neither the Oracle SQL Developer extension for VS Code nor `apex validate` can use. `project stage` no longer updates the APEX changeset checksum, so a changed application is silently not deployed, and once you fix the checksum by hand, stage refuses to run. On top of that, old Windows paths in `DATABASECHANGELOG` redeploy every application on every deployment, and an obsolete Vista theme subscription breaks the import. I got through it with more aliases and scripts, but that is not sustainable. I can't keep inventing new aliases for basic functions with every release. This way, SQLcl Project is very hard to keep up with and very high maintenance.

## Table of Contents

- [TL;DR](#tldr)
- [Table of Contents](#table-of-contents)
- [Why I upgraded anyway](#why-i-upgraded-anyway)
- [A note on my configuration](#a-note-on-my-configuration)
- [Same process, one lesson learned](#same-process-one-lesson-learned)
- [Export: straight to APEXlang](#export-straight-to-apexlang)
- [Stage: the checksum that does not check anything](#stage-the-checksum-that-does-not-check-anything)
  - [The workaround: `prj_apex_stage`](#the-workaround-prj_apex_stage)
  - [Windows backslashes in `DATABASECHANGELOG`](#windows-backslashes-in-databasechangelog)
  - [A new regression test for the checksum problem](#a-new-regression-test-for-the-checksum-problem)
- [Import: the Vista style subscription](#import-the-vista-style-subscription)
- [Good news: changeset splitting](#good-news-changeset-splitting)
- [Conclusion](#conclusion)
- [Sources](#sources)

> **Yes, there will be aliases**
>
> My regular readers know that, besides a cat in every post, there is one other constant on this blog: my SQLcl aliases. This post is no exception. Whenever you see a command starting with `prj_`, such as `prj_sync`, `prj_exp_app` or `prj_apex_stage`, it is one of my aliases, not a built-in SQLcl command. They are all in <a href="https://github.com/akluev/realSQLclProject/blob/main/scripts/xml/sqlcl-project-aliases.xml" target="_blank" rel="noopener noreferrer">sqlcl-project-aliases.xml</a> in my repository, also listed in Sources. Feel free to use them, change them for your own project, or just read them to see what they do. My <a href="https://alexonapex.com/blog/2026/08/13/sqlcl-project-aliases/" target="_blank" rel="noopener noreferrer">SQLcl Project aliases</a> post explains how they work.
{: .callout .callout-question }

## Why I upgraded anyway

In my <a href="https://alexonapex.com/blog/2026/11/06/sqlcl-project-regression-testing/" target="_blank" rel="noopener noreferrer">regression testing post</a> I wrote that I was staying on SQLcl 26.1, where all my existing workarounds still worked. I meant it. Then my client asked for APEX 26.2, and they wanted it as soon as possible.

Officially, the answer to "do I need a new SQLcl?" is short. The SQLcl Requirements section of the <a href="https://docs.oracle.com/en/database/oracle/apex/26.2/htmig/apex-installation-requirements.html#GUID-C260EB09-7BA4-455B-9151-D3D9A8EC6A46" target="_blank" rel="noopener noreferrer">APEX 26.2 installation guide</a> says: "Oracle APEX requires SQLcl 26.3.0 or later."

The guide doesn't say why. Steve Muench, Senior Architect on the APEX team, explains it in <a href="https://blogs.oracle.com/apex/upgrading-apexlang-for-a-new-apex-release" target="_blank" rel="noopener noreferrer">Upgrading APEXlang for a New APEX Release</a>: every APEX release can change the APEXlang format, and the SQLcl, ORDS and VS Code extension releases that come with it are the ones that understand the new format. So his advice is to upgrade all of them together with APEX. If you keep APEXlang in Git, read his post before you upgrade. It explains why you should re-export every application right after the upgrade, keep those structural changes in a commit of their own, and what to expect in the diff.

But I'm a curious person, and I wanted to know where exactly it would break. So I connected SQLcl 26.1 to APEX 26.2 and tried the full APEXlang cycle.

The export worked perfectly. It produced APEXlang in the 26.2 format, which is easy to spot with Steve's post at hand: lists of values, lists, breadcrumbs and several other shared components moved from single files such as `lovs.apx` into their own folders, one file per component. And the hidden `.apex/apexlang.json` file shows the new version:

```json
{
  "mmdVersion" : "26.2.0+3479"
}
```

That is to be expected, because the export doesn't really happen in SQLcl. SQLcl asks the server for it through <a href="https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/GET_APPLICATION_Function.html#GUID-66E02C73-6BA2-4F8A-8AF7-15F00A261E80" target="_blank" rel="noopener noreferrer">`APEX_EXPORT.GET_APPLICATION`</a>, so an APEX 26.2 server returns APEXlang in the 26.2 format, whichever SQLcl version asked for it. No problem so far.

The trouble starts on the way back. The APEXlang compiler lives in SQLcl, and the one in SQLcl 26.1 doesn't know the 26.2 format. Validating the freshly exported application fails, and importing it fails the same way:

```text
SQL> prj_validate 100

Validating APEXlang app 100 from src/database/cla_apex/apex_apps/f100/opus -ws CLA_INTERNAL ...
APEXLang Compile Errors:
File:
Line: 0
Column: 0
Type: INVALID_VERSION
SQL> : This APEXlang export was created with an APEX version which isn't supported by your current version. Please use a newer version of this tool and then try importing the App again.
```

So with SQLcl 26.1, I can export an application from APEX 26.2, but I can't validate, compile or import it from SQLcl. The full cycle needs SQLcl 26.3 at least. If you use APEXlang in your daily work, an APEX upgrade means a SQLcl upgrade too.

Oracle has promised fixes in the next SQLcl release, but waiting for it was not an option. So I upgraded to SQLcl 26.3.1, the latest release, knowing from my own test results that it would not be a smooth ride.

## A note on my configuration

Before the details, one thing about my setup, because it explains a lot of what follows. I use APEXlang as the source format: agents and I work on the applications in APEXlang, from the command line or in VS Code. But I don't deploy APEXlang. SQLcl Project has a setting for that, `apex.apexlang = true`, and I leave it off. My deployments still install the SQL export of each application.

The reasons come straight from my regression suite.

> **Why I don't deploy APEXlang**
>
> 1. When the application schema is assigned to more than one APEX workspace, the generated APEXlang install doesn't pass the workspace and fails with "Multiple workspaces available". Worse, the failure never reaches Liquibase, so the `INSTALL` changeset is recorded as run anyway. A failed deployment that looks successful is the worst kind (<a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t023" target="_blank" rel="noopener noreferrer">test 023</a>).
> 2. In APEXlang mode, `project export` refuses to export over a folder with uncommitted Git changes. It reports "APEXlang export target has tracked or untracked Git changes", exports nothing and keeps the old source (<a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t021" target="_blank" rel="noopener noreferrer">test 021</a>).
> 3. In APEXlang mode, `project stage` leaves the legacy SQL controller entries in `apex.changelog.xml`, and brings them back after the deployment is regenerated (<a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t010" target="_blank" rel="noopener noreferrer">test 010</a>, <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t022" target="_blank" rel="noopener noreferrer">test 022</a>).
>
> APEXlang mode makes deployment, and even export, harder than it should be. So my deployment architecture still relies on SQL.
{: .callout .callout-issue }

Keep that in mind for the rest of the post: everything below is about APEXlang as source, and SQL as the deployment vehicle.

## Same process, one lesson learned

I won't repeat the process here. It is the same as in my <a href="https://alexonapex.com/blog/2026/08/27/upgrading-oracle-apex-sqlcl-26-1-busy-development-environment/" target="_blank" rel="noopener noreferrer">26.1 upgrade post</a>: a worktree, a cloned database, a baseline export from production, validation and cut-over. The <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/18.-APEX-26.2-and-SQLcl-26.3-Upgrade-Notes.md" target="_blank" rel="noopener noreferrer">upgrade notes in my repository</a> cover only what is different this time.

One thing did change, and I'd call it the main lesson of this upgrade.

Every upgrade starts with a baseline taken from production. At cut-over, production is not deployed but synchronised (`prj_sync`, which runs `lb changelog-sync`). The baseline applications are recorded as deployed, but they are not installed. So after the 26.1 upgrade, production kept its applications exactly as they had been imported before, with all the issues the upgrade had fixed in the source. Other environments installed the corrected applications through normal deployments. In production, only the applications that changed later were ever redeployed.

Three months later, I rebased the 26.2 upgrade branch on production, and there they were again: the old export issues I had already fixed once, plus the new checks that APEX 26.2 runs on import.

So the upgrade now ends with re-importing every APEX application into production. I do it after the final `prj_sync` and after all outstanding changes have been deployed. First, `prj_force_apex` removes the Liquibase records of all APEX application installs:

```text
SQL> prj_force_apex
This will FORCE re-deployment or synching of APEX application even if no changes detected. Press ENTER to continue or Ctrl-C to cancel...

Done. Run 'prj_install' to re-install APEX applications or 'prj_sync' to update the catalog now.
```

Then `prj_install` redeploys every application, because Liquibase now treats every `INSTALL_<app_id>` changeset as never run. The heart of the alias is a delete from `DATABASECHANGELOG` (and the same from `DATABASECHANGELOG_ACTIONS`):

```sql
delete from databasechangelog
where id like 'INSTALL\_%' escape '\'
and author = 'SQLCL-Generated'
and filename like 'releases_apex_f%_f%.xml'
and description like 'runApexScript%';
```

The unescaped `_` in the filename pattern matches any single character, so it finds rows recorded with forward slashes and with backslashes. That will matter in a moment.

Only production needs this step, because it is the only environment that is synchronised instead of deployed. Next time I rebase on production, the applications there will be the ones I fixed, not the ones I fixed three months ago and then forgot about.

> **Unsupported: use at your own risk**
>
> Deleting rows from the Liquibase tracking tables by hand is 100% unsupported by Liquibase, and so is touching SQLcl's `DATABASECHANGELOG_ACTIONS`. It works for me, but use `prj_force_apex` at your own risk. The same goes for the one-off `update` in the [Windows backslashes](#windows-backslashes-in-databasechangelog) section.
>
> Also check your setup first. The alias assumes the default table names in the connected schema. Liquibase lets you rename the tracking table (<a href="https://docs.liquibase.com/parameters/database-changelog-table-name.html" target="_blank" rel="noopener noreferrer">`database-changelog-table-name`</a>) and keep the tracking tables in another schema (<a href="https://docs.liquibase.com/parameters/liquibase-schema-name.html" target="_blank" rel="noopener noreferrer">`liquibase-schema-name`</a>) or catalog (<a href="https://docs.liquibase.com/parameters/liquibase-catalog-name.html" target="_blank" rel="noopener noreferrer">`liquibase-catalog-name`</a>). If you use any of these, change the table names in the alias to match.
{: .callout .callout-question }

## Export: straight to APEXlang

I have written plenty of posts, forum threads and LinkedIn comments about the APEXlang source structure in SQLcl Project, most recently about <a href="https://alexonapex.com/blog/2026/09/11/sqlcl-project-26-2-2-two-apexlang-directory-structures-one-migration-blocker/" target="_blank" rel="noopener noreferrer">two APEXlang directory structures in 26.2.2</a>. This time, I stopped arguing with it and cut to the chase.

On 26.1, I still kept `READABLE_YAML` in the project configuration. With 26.3, `project export` writes the APEXlang into a folder called `readable`. And replacing `READABLE_YAML` with `APEXLANG` in the configuration doesn't help: the output still goes into the same `readable` folder. Both the Oracle SQL Developer extension for VS Code, where many developers compile an APEX application with a couple of clicks, and `apex validate` expect the application folder to be named after the application alias. A folder called `readable` means nothing to either of them.

So I removed `READABLE_YAML` from `.dbtools/project.config.json`:

```diff
     "apex" : {
-      "exptype" : [ "READABLE_YAML", "APPLICATION_SOURCE" ],
+      "exptype" : [ "APPLICATION_SOURCE" ],
```

Now `project export` gives me only the SQL export, and APEXlang comes straight from `apex export`, through my `prj_exp_app` alias. The alias already re-exported APEXlang this way to work around the lowercased file names in 26.1.2. I extended it to every later release, and it is now the only way APEXlang gets into my repository.

> **What I leave behind**
>
> Not asking `project export` for APEXlang at all also leaves its other export bugs behind. With 26.3.1, it still lowercases file and folder names (<a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t001" target="_blank" rel="noopener noreferrer">test 001</a>), keeps the files of components you deleted in APEX (<a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t003" target="_blank" rel="noopener noreferrer">test 003</a>), writes APEXlang that fails `apex validate` (<a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t005" target="_blank" rel="noopener noreferrer">test 005</a>), and doesn't use the documented folder (<a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t006" target="_blank" rel="noopener noreferrer">test 006</a>). Instead of working around each of them, I run one clean `apex export -f` and get APEXlang in the proper, documented location.
{: .callout .callout-issue }

For one application, the alias runs these two commands:

```text
project export -o APEX.<app_id>
apex export -applicationid <app_id> -exptype APEXLANG -dir src/database/<schema>/apex_apps/f<app_id> -f
```

The `-f` (`-force`) flag removes files that are no longer part of the export, which is also exactly what Steve's post recommends for the first export after an APEX upgrade. The application lands exactly where I want it, in a folder named after its alias. An agent can work on the APEXlang there, the VS Code extension can compile it, and `prj_validate <app_id>` checks it with `apex validate` before I stage anything. Whatever the project configuration would like to do with APEXlang, I simply don't ask it.

## Stage: the checksum that does not check anything

> **Fixed in SQLcl 26.3.2**
>
> Update, 7 December 2026: <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/results/apex26.2/README.md" target="_blank" rel="noopener noreferrer">my regression results against APEX 26.2</a> confirm that test 024 passes on 26.3.2 after failing on 26.3.0 and 26.3.1. The staged XML checksum now changes when the application changes. The checksum problem and repair script below apply to the older releases tested here.
{: .callout .callout-question }

Now the part I feel most strongly about.

Staging an APEX application is one of the key features of SQLcl Project, and Liquibase does all the heavy lifting. SQLcl only has to produce two files: `f<app_id>.sql` with the application export, and `f<app_id>.xml`, a changeset that runs it. The XML has a `-- sqlcl_checksum` line, and its only job is to change when the application changes, so that Liquibase sees a different changeset and reruns `INSTALL_<app_id>`.

Up to SQLcl 26.1, the value was a timestamp in epoch milliseconds. It changed on every stage, so even an unchanged application was redeployed. Not ideal, but nothing got lost. Since 26.2, it is a SHA-1 hash. Not of the SQL file, which already ends with its own correct hash in the `-- sqlcl_snapshot` trailer, but of the XML file itself, without the checksum line. The XML does not change when the application changes, so neither does the checksum. Liquibase sees nothing new, and **the changed application is silently not deployed.**

Simon_P reported this on the <a href="https://forums.oracle.com/ords/apexds/post/sqlcl-26-3-projects-not-updating-the-apex-xml-sqlcl-checksu-8305" target="_blank" rel="noopener noreferrer">Oracle forum</a> in October, and Arthur Fachinetto worked out what the checksum is actually calculated from. Credit to both of them: that saved me a lot of digging.

The obvious fix is to change the value by hand, and the application deploys. But the next time you stage, this happens:

```text
SQL> project stage

Stage is Comparing:
Old Branch      refs/heads/main
New Branch      refs/heads/apex-26.2-app-fix

ERROR: An error has occurred processing your request:
The generated APEX install file dist\releases\apex\f407\f407.xml has been edited and stage will not overwrite it automatically.
Restore the generated file, remove it, or merge your edits manually before running stage again.
```

So stage calculates a checksum that does not reflect the change, and when you correct it, stage decides you have tampered with a generated file and refuses to continue. Why does stage care what was in the file before? Its job is to write the right file. Tracking what changed is Liquibase's job, and that is the whole point of a changeset.

> **Right on the surface**
>
> This is not an obscure vulnerability that takes a security researcher weeks to find and reproduce. It is right on the surface: change an application, stage it, deploy it, and check whether the change arrived. That is the most basic APEX workflow in SQLcl Project, and it has been broken for three releases: 26.2.2, 26.3.0 and 26.3.1. What kind of testing lets that through? What was the idea behind a checksum of a file that, by design, never changes? And who benefits from stage refusing to regenerate a file it generated itself?
{: .callout .callout-issue }

To be fair, Jeff Smith answered in the forum thread that the developers have confirmed the problem and that the fix is coming in the next release. That is good news, even if I couldn't wait for it. But there is no word yet on stage refusing to regenerate a file it considers edited, and that is a problem you can easily run into during a migration.

### The workaround: `prj_apex_stage`

On SQLcl 26.3.1, when APEX applications change, I run the `prj_apex_stage` alias instead of `project stage`. The checksum repair step is no longer needed on 26.3.2. The alias does three things:

```text
prompt Deleting dist/releases/apex/f* directories...
!bash -c "cd $(git rev-parse --show-toplevel) && rm -fr dist/releases/apex/f*"
prompt Running project stage ....
project stage
prompt APEX 26.2 checksum fix
!bash -c "$(git rev-parse --show-toplevel)/scripts/bash/fix-apex-checksums.sh"
```

1. It deletes the generated `dist/releases/apex/f*` folders, so stage has no "edited" file to complain about.
2. It runs `project stage`, which regenerates every application's SQL and XML.
3. It runs `fix-apex-checksums.sh`, which copies the hash from the `-- sqlcl_snapshot` trailer of each `f<app_id>.sql` into the `-- sqlcl_checksum` line of the matching `f<app_id>.xml`.

The hash in the trailer is already there, and it follows the application content. So the checksum changes when the application changes, and stays the same when I restage an unchanged application. That is actually better than the old timestamp. Here is a run, with the stage output and most of the `FIXED` lines skipped:

```text
SQL> prj_apex_stage
Deleting dist/releases/apex/f* directories...

Running project stage ....

Stage is Comparing:
Old Branch      refs/heads/main
New Branch      refs/heads/apex-26.2-upgrade

<... skipped project stage output>

FIXED  f100: ac85f045d8ddb8079163d2004518f6fbd9e023d7 -> 9f190cd6b44dda48f3fc518031c76c4d5df3f589
FIXED  f102: 5cd28da7f0602c5e8e7bb0101a5ec5ef1f11f91e -> 242d32912a3abf60b67c53c33e78e0b54195c8f1
<... 15 more FIXED lines skipped>
FIXED  f666: fea13c04006f40dadaf9e6330310860e731a0cb8 -> 5f2d0b5502a85c3bd46a7ed72d512187c2faf8d9
-----------------------------------------------------------------
ok=0  fixed=18  errors=0
```

Expect `FIXED` for every application, not only the ones you changed. Every regenerated XML comes back with the stale checksum, and the script corrects all of them. The only number to worry about is `errors` above 0. Review `git diff` as usual before committing.

The <a href="https://github.com/akluev/realSQLclProject/blob/main/scripts/xml/sqlcl-project-aliases.xml" target="_blank" rel="noopener noreferrer">alias</a> and the <a href="https://github.com/akluev/realSQLclProject/blob/main/scripts/bash/fix-apex-checksums.sh" target="_blank" rel="noopener noreferrer">script</a> are in my repository. The script needs bash, which means Git Bash on Windows, and `--dry-run` shows what it would change. If you are new to the `prj_*` aliases, my <a href="https://alexonapex.com/blog/2026/08/13/sqlcl-project-aliases/" target="_blank" rel="noopener noreferrer">SQLcl Project aliases</a> post explains how to load them.

### Windows backslashes in `DATABASECHANGELOG`

With all of the above in place, I was checking that the changeset checksums now came out right, and I had another unpleasant surprise. `prj_status` (`lb status`) listed every APEX `INSTALL_<app_id>` changeset as pending, including applications I had deployed recently. Deploying did not help: straight after a deployment, they were all pending again. That was the next riddle to solve, and this one was new to me.

Up to SQLcl 26.1, the generated APEX changeset had no `logicalFilePath`:

```xml
<changeSet id="INSTALL_102" author="SQLCL-Generated"  failOnError="true"   runOnChange="true" >
```

So Liquibase recorded the physical path in `DATABASECHANGELOG.FILENAME`, with the path separator of whichever operating system ran the deployment. From Windows, that is `releases\apex\f102\f102.xml`. Since 26.2, the changeset sets a logical path that always uses forward slashes:

```xml
<changeSet id="INSTALL_102" author="SQLCL-Generated" logicalFilePath="releases/apex/f102/f102.xml"  failOnError="true"   runOnChange="true" >
```

That is a real fix for teams that mix Windows and macOS or Linux, and I'm glad to see it. But the rows written from Windows before the upgrade still have backslashes, and Liquibase does not repair them. When it reruns the changeset, its update matches the filename exactly and never finds the backslash row, so the stored checksum stays old. **This is not a one-time redeploy.** Every deployment installs every affected application again, for as long as those rows stay as they are. I have seen the same mechanism before: it is why SQLcl 25.4.1 redeployed APEX applications every time on Windows (<a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t017" target="_blank" rel="noopener noreferrer">regression test 017</a>).

The fix is to normalise the old rows once, with a custom changeset (`project stage add-custom -file-name update_apex-changelogs.sql`) that runs before the APEX changesets:

```sql
prompt 'Updating APEX apps databasechangelog filenames to use forward slashes'

update databasechangelog
set filename = replace(filename,'\','/')
where author = 'SQLCL-Generated'
and id like 'INSTALL%'
and filename != replace(filename,'\','/')
;
```

It is idempotent. In environments deployed only from macOS or Linux, it updates nothing, and once it has run everywhere, it has nothing left to do.

> **Unsupported, again**
>
> As I said [above](#same-process-one-lesson-learned), changing the Liquibase tracking tables by hand is not supported by Liquibase. This update works for me, but use it at your own risk, and adjust the table name if you changed the Liquibase defaults.
{: .callout .callout-question }

### A new regression test for the checksum problem

I'd rather help than only complain. In my last post I shared a <a href="https://alexonapex.com/blog/2026/11/06/sqlcl-project-regression-testing/" target="_blank" rel="noopener noreferrer">regression testing suite for SQLcl Project</a>, which I built with Claude's help. For this bug, I added <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t024" target="_blank" rel="noopener noreferrer">test 024</a>. It passes on 26.1.2 and fails on all three later releases I tested: 26.2.2, 26.3.0 and 26.3.1. I sincerely hope it helps catch this kind of regression before a release next time.

**Update, 7 December 2026:** test 024 now passes on SQLcl 26.3.2 against APEX 26.2. Thank you to the SQLcl team for fixing it!

> **The bigger problem**
>
> The bigger problem is not this one bug. Updating an APEX export and its changeset is one of the main reasons to use SQLcl Project at all. When something that fundamental stays broken for three releases, every upgrade means testing the basics again and working out which workarounds I still need. That makes SQLcl Project a high-maintenance tool, and I worry that even teams who see its value will eventually decide the upkeep is too much. From where I sit, the most valuable next release would be one devoted to fixing outstanding regressions, with the core workflows covered by regression tests before every release.
{: .callout .callout-issue }

## Import: the Vista style subscription

As I said [at the start](#a-note-on-my-configuration), I still deploy the SQL export, not APEXlang. That matters for this last surprise. With APEXlang deployment, this might be handled differently, and it might even pass. I didn't test that, because for the reasons above, SQL is still my deployment vehicle.

The surprise came when deploying to APEX 26.2. Some applications failed to import:

```text
SQL> prj_install
<... skipped deployment output>
ERROR at line 1:
ORA-20987: APEX - Component with Static ID "4007676303523989775" can not be found in the application . Please ensure a component with the same Static ID exists in the master application and try again.
Alternatively, you can set the "Subscription Mode" as "Ignore Errors", to ignore invalid master component references.
ORA-06512: at "APEX_260200.WWV_FLOW_ERROR", line 1186
<... remaining ORA-06512 lines skipped>
```

The cause is a theme style **subscribed** to a Universal Theme master component that APEX 26.2 no longer ships. In my case, it was the old **Vista** style. Do not search by the style name, though. Many applications have a Vista style without that subscription, and they import fine. Search by the Static ID from the error message instead:

```text
$ grep -l "p_name=>'Vista'" dist/releases/apex/f*/f*.sql | wc -l
12

$ grep -l "4007676303523989775" dist/releases/apex/f*/f*.sql
dist/releases/apex/f102/f102.sql
dist/releases/apex/f165/f165.sql
dist/releases/apex/f300/f300.sql
dist/releases/apex/f401/f401.sql
```

Twelve applications have a Vista style, but only four reference the missing master component.

The error message suggests setting the subscription mode to "Ignore Errors". I tried, and none of these helped:

1. `apex_application_install.set_subscription_mode`: it cannot be called, because SQLcl generates the install changeset.
2. `"expSubscriptions" : false` in `project.config.json`: subscriptions are exported anyway.
3. The instance parameter `IMP_DEFAULT_SUBSCRIPTION_MODE` (<a href="https://docs.oracle.com/en/database/oracle/apex/26.1/aeapi/APEX_APPLICATION_INSTALL.SET_SUBSCRIPTION_MODE-Procedure.html" target="_blank" rel="noopener noreferrer">documented here</a>): I tested every value, including ignore errors, remove and legacy, and the import still failed every time.

The only fix that worked was removing the style: in App Builder, **Shared Components → Themes → Universal Theme → Styles**, delete **Vista** and save. Editing the APEXlang should work too. Then `prj_exp_app`, `prj_validate` and `prj_apex_stage` as usual. If your applications have been around since much older Universal Theme versions, check their other subscriptions too, and refresh or remove the ones that point at components APEX no longer ships.

This is also one more reason for the re-import at the end of the upgrade. I want every application in the main line to be importable, not just the ones somebody happened to touch.

## Good news: changeset splitting

To finish on a positive note: `stage.change.changeStyle` is now documented, and it works as described. With `multiple`, each statement in a generated file becomes its own changeset, so Liquibase can track and rerun them independently. With `single`, they all go into one. I now set it explicitly in `.dbtools/project.config.json`:

```json
  "stage" : {
    "excludeObjects" : [ "ALL.user" ],
    "generatedFormat" : "liquibase",
    "softObjectIsolation" : "change",
    "change" : {
      "changeStyle" : "multiple"
    }
  }
```

`project config -list -name stage -verbose` lists it with a description, so it is no longer a hidden setting. So far, I have not found a single bug in it.

I used to have a whole post-stage splitting step in my <a href="https://github.com/akluev/realSQLclProject/tree/main/.github/skills" target="_blank" rel="noopener noreferrer">published SQLcl Project agent skill</a>, where the agent rewrote generated files one by one. Now I can drop it. I'm very happy about that: no more tokens spent on something the tool should do anyway.

## Conclusion

**Update, 7 December 2026:** SQLcl 26.3.2 fixes the staging checksum bug described here, confirmed by regression test 024 against APEX 26.2. If you are following this upgrade today, that is one important workaround you can retire: the checksum repair script.

Yes, I made it work. With the workarounds in this post, export, stage and deployment all work, and my environment on APEX 26.2 and SQLcl 26.3.1 is fully usable. If you need APEX 26.2 with APEXlang now, you don't have to wait for the next SQLcl release.

If you deploy the SQL export rather than APEXlang, finish the upgrade by re-importing every APEX application into production. It clears out the skeletons in the closet, such as obsolete Universal Theme styles and their subscriptions, and the next baseline you take from production will be the one you fixed.

If you are on Windows, check `DATABASECHANGELOG.FILENAME` before your first deployment with SQLcl 26.2 or later.

Credit where it is due: changeset splitting is a feature I really like, and in 26.3 it is documented and works exactly as described. It shows that SQLcl Project can get things right.

But export and stage are the two main functions of SQLcl Project, and both needed workarounds in this release. Oracle has promised to fix the checksum in the next release, and that is welcome. Still, this way of working is not sustainable. I can't keep inventing new aliases for basic functions with every release. I don't build regression tests for much more complex products I rely on, like Oracle Database or APEX itself. SQLcl Project is not the most complex software in the world, and these are not hard issues to catch with regression tests. If Oracle wants teams to adopt SQLcl Project and stay with it, its basics need to be reliable from one release to the next. I want SQLcl Project to succeed, and I'll keep running my regression tests against every release. I hope the next upgrade post can be a short one.

## Sources

- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/results/apex26.2/README.md" target="_blank" rel="noopener noreferrer">realSQLclProject: regression results against APEX 26.2, including SQLcl 26.3.2</a>
- <a href="https://forums.oracle.com/ords/apexds/post/sqlcl-26-3-projects-not-updating-the-apex-xml-sqlcl-checksu-8305" target="_blank" rel="noopener noreferrer">Oracle Forums: SQLcl 26.3 Projects not updating the APEX xml sqlcl_checksum after stage command</a>
- <a href="https://docs.oracle.com/en/database/oracle/apex/26.2/htmig/apex-installation-requirements.html#GUID-C260EB09-7BA4-455B-9151-D3D9A8EC6A46" target="_blank" rel="noopener noreferrer">Oracle APEX 26.2 Installation Guide: Oracle APEX Installation Requirements</a>
- <a href="https://blogs.oracle.com/apex/upgrading-apexlang-for-a-new-apex-release" target="_blank" rel="noopener noreferrer">Steve Muench: Upgrading APEXlang for a New APEX Release</a>
- <a href="https://docs.oracle.com/en/database/oracle/apex/26.2/aeapi/GET_APPLICATION_Function.html#GUID-66E02C73-6BA2-4F8A-8AF7-15F00A261E80" target="_blank" rel="noopener noreferrer">Oracle APEX API Reference: APEX_EXPORT.GET_APPLICATION</a>
- <a href="https://docs.liquibase.com/parameters/database-changelog-table-name.html" target="_blank" rel="noopener noreferrer">Liquibase documentation: database-changelog-table-name</a>
- <a href="https://docs.liquibase.com/parameters/liquibase-schema-name.html" target="_blank" rel="noopener noreferrer">Liquibase documentation: liquibase-schema-name</a>
- <a href="https://docs.liquibase.com/parameters/liquibase-catalog-name.html" target="_blank" rel="noopener noreferrer">Liquibase documentation: liquibase-catalog-name</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/18.-APEX-26.2-and-SQLcl-26.3-Upgrade-Notes.md" target="_blank" rel="noopener noreferrer">realSQLclProject: APEX 26.2 and SQLcl 26.3 Upgrade Notes</a>
- <a href="https://alexonapex.com/blog/2026/08/27/upgrading-oracle-apex-sqlcl-26-1-busy-development-environment/" target="_blank" rel="noopener noreferrer">Upgrading Oracle APEX and SQLcl to 26.1 in a Busy Development Environment</a>
- <a href="https://alexonapex.com/blog/2026/11/06/sqlcl-project-regression-testing/" target="_blank" rel="noopener noreferrer">Keeping Up with SQLcl Project: A Regression Testing Tool and the 26.3 Results</a>
- <a href="https://alexonapex.com/blog/2026/09/11/sqlcl-project-26-2-2-two-apexlang-directory-structures-one-migration-blocker/" target="_blank" rel="noopener noreferrer">SQLcl Project 26.2.2: Two APEXlang Directory Structures, One Migration Blocker</a>
- <a href="https://alexonapex.com/blog/2026/08/13/sqlcl-project-aliases/" target="_blank" rel="noopener noreferrer">SQLcl Project aliases</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t024" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 024</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t017" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 017</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t023" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 023: APEXlang deployment with the schema in two workspaces</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t021" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 021: second project export fails in APEXlang mode</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t010" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 010: APEXlang mode leaves the legacy SQL controller</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t022" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 022: project stage brings back legacy entries</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t001" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 001: project export lowercases APEXlang names</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t003" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 003: project export keeps files of deleted components</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t005" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 005: project export output fails apex validate</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t006" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 006: project export does not use the documented folder</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/scripts/xml/sqlcl-project-aliases.xml" target="_blank" rel="noopener noreferrer">realSQLclProject: sqlcl-project-aliases.xml</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/scripts/bash/fix-apex-checksums.sh" target="_blank" rel="noopener noreferrer">realSQLclProject: fix-apex-checksums.sh</a>
- <a href="https://github.com/akluev/realSQLclProject/tree/main/.github/skills" target="_blank" rel="noopener noreferrer">realSQLclProject: published agent skills</a>
- <a href="https://docs.oracle.com/en/database/oracle/apex/26.1/aeapi/APEX_APPLICATION_INSTALL.SET_SUBSCRIPTION_MODE-Procedure.html" target="_blank" rel="noopener noreferrer">Oracle APEX API Reference: APEX_APPLICATION_INSTALL.SET_SUBSCRIPTION_MODE</a>
