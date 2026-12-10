---
layout: post
title: "SQLcl Project Academy Awards 2026 Nominations"
date: 2026-12-14
description: My annual review of SQLcl Project bugs, with a tribute to those fixed and award nominations for those still with us.
tags:
  - sqlcl
  - sqlcl-project
  - oracle-apex
  - apexlang
  - liquibase
---

<div class="event-note">
  <a class="event-note-logo" href="https://www.talan.com/americas/en/oracle-apex-week" target="_blank" rel="noopener noreferrer" aria-label="Talan APEX Week">
    <img src="/assets/images/2026-12-14/talan-logo.svg" alt="Talan" width="144" height="35">
  </a>
  <p><em>This article is part of <strong>Talan APEX Week</strong>, running from December 14 to 18, 2026. SQLcl Project remains a key tool for deploying Oracle APEX applications, and this article covers bugs that affect those deployments. For the full programme, visit the <a href="https://www.talan.com/americas/en/oracle-apex-week" target="_blank" rel="noopener noreferrer">Talan APEX Week page</a>.</em></p>
</div>

![Mister looking concerned beside a keyboard during our discussion about reader engagement](/assets/images/2026-12-14/mister-concerned.jpg)

This was supposed to be another article about my regression test results. But this time, all the results fit into the TL;DR, and who wants to read about testing during the holidays anyway? It is hard to get anyone's attention this time of year. Yes, I have my cats, but after an honest conversation, we agreed that even their charms could use a helping paw. Then I turned on the TV, and everybody was announcing Oscar and Golden Globe nominations. That gave me the idea: why not establish the SQLcl Project Academy and give out some awards of our own? So here we are.

> **Mister has concerns**
>
> This is Mister during our discussion about keeping readers engaged. As you can see, he is quite sceptical about my plan.
{: .callout .callout-question }

## TL;DR

For those who came for the boring testing results, read [Before the ceremony](#before-the-ceremony-the-latest-test-results). SQLcl 26.3.2 fixed just one bug in my regression suite, but it was an important one, and I can work around the others that affect my setup. So I have moved my production work with APEX 26.2 and APEXlang to SQLcl 26.3.2.

> <img src="/assets/images/2026-12-14/sqlcl-project-trophy-gold-clean.png" alt="A golden software bug holding a terminal on a SQLcl Project award pedestal" class="award-bug" width="220" height="220">
>
> **Welcome to the SQLcl Project Academy**
>
> Our Academy nominates bugs and other shortcomings in SQLcl Project that we ran into this year. SQLcl Project took a good share of my year, and quite a lot of that time went into its bugs. Some of them deserve an award.
>
> I have nominated them in several categories, and here is the good news: if you are reading this and use SQLcl Project, you are now a member of the Academy too. Read the nominations, vote for the bugs that affected you most, and suggest any I have missed. We will choose the winners in February 2027.
>
> The SQLcl team can participate too. Fixing a nominee takes it out of the competition.
{: .callout .callout-award }

## Table of contents

- [Before the ceremony: the latest test results](#before-the-ceremony-the-latest-test-results)
- [How the Academy works](#how-the-academy-works)
- [In Memoriam](#in-memoriam)
- [Nominations](#nominations)
  - [Lifetime Achievement](#lifetime-achievement)
  - [Best Everyday Annoyance](#best-everyday-annoyance)
  - [Best Supported Issue](#best-supported-issue)
  - [Best Improvisation](#best-improvisation)
  - [Best SQL Deployment Guardian](#best-sql-deployment-guardian)
  - [Best Non-Project Bug](#best-non-project-bug)
  - [Best Production Impact](#best-production-impact)
- [Summary of nominees](#summary-of-nominees)
- [Cast your votes](#cast-your-votes)
- [Conclusion](#conclusion)
- [Sources](#sources)

## Before the ceremony: the latest test results

SQLcl 26.3.2 gives us a good place to close this year's testing. Against the APEX 26.2 and ORDS 26.3 configuration, it fixes <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#30-project-stage-does-not-update-the-apex-sqlcl_checksum" target="_blank" rel="noopener noreferrer">Bug #30</a> and passes <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t024" target="_blank" rel="noopener noreferrer">test case 024</a>: changing an APEX application now changes the checksum in its staged XML. Liquibase can see the change again. I have updated my <a href="https://alexonapex.com/blog/2026/11/27/upgrading-apex-26-2-sqlcl-26-3/" target="_blank" rel="noopener noreferrer">November upgrade article</a> with that good news.

The <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/results/apex26.2/README.md" target="_blank" rel="noopener noreferrer">results for APEX 26.2</a> show one fix and no new regressions compared with 26.3.1 in that configuration.

### A release number now needs some company

This was my first round of testing against APEX 26.2 and ORDS 26.3. Moving the test environment made something clear: a result labelled only "SQLcl 26.3.1" no longer tells the whole story. APEX supplies the exported application, SQLcl processes it, and ORDS has its own part in the project.

The suite now keeps results under named configurations. Each records ranges of APEX, ORDS and database versions, its own test-project baseline, and the SQLcl releases tested against it. The <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/results/README.md" target="_blank" rel="noopener noreferrer">configuration index</a> currently has two:

| Configuration | APEX | ORDS | Oracle Database | SQLcl releases tested |
|---|---|---|---|---|
| `apex26.1`, archived | 26.1 | 26.1.1 to 26.2 | 23.26.1 to 23.26.4 | 26.1.2, 26.2.2, 26.3.0, 26.3.1 |
| `apex26.2`, active | 26.2 | 26.3 | 23.26.1 to 23.26.4 | 26.3.0, 26.3.1, 26.3.2 |

These are the configuration ranges, not a claim that every possible combination was tested. The individual <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/results/apex26.2/26.3.2/results.md" target="_blank" rel="noopener noreferrer">26.3.2 report</a> records APEX 26.2.1, ORDS 26.3.1 and database 23.26.1.0.0. SQLcl outcomes compare with the previous SQLcl release **within the same configuration**. The <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/README.md" target="_blank" rel="noopener noreferrer">suite README</a> explains the mechanics.

A quick reminder: tests that involve APEX application export and staging run in two modes, set in the project configuration. **Readable mode** means `apex.apexlang` is not set; **APEXlang mode** means `apex.apexlang=true`. A fix in one mode does not automatically fix the other, and that has supplied rather a lot of material for this ceremony.

## How the Academy works

And now, finally, with the test results taken care of, we can fully engage in our Academy Awards. The nominations come from bugs that affected my work, recorded in my <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md" target="_blank" rel="noopener noreferrer">SQLcl Project Bugs register</a>. If you have a reproducible case of a bug that affects you, send it to me. Until the end of December 2026, I can add a test case and include your bug in the nominations.

These are my personal awards, unaffiliated with Oracle. My definition of a bug may differ from the SQLcl team's: something they consider a feature can still earn a nomination here.

You can vote through **Discuss this post** below, under my LinkedIn post sharing this article, or by tagging me in one of my SQLcl forum threads linked in this article.

We will return to the nominations in February 2027 to see who is still in the race and choose the winners.

## In Memoriam

> <img src="/assets/images/2026-12-14/sqlcl-project-tribute-rounded-legs.png" alt="A golden software bug lying on its back with six short, rounded legs raised on a SQLcl Project tribute pedestal" class="award-bug" width="220" height="220">
>
> **With thanks to the SQLcl team**
>
> These are the bugs that affected me and were fixed in 2026. Thank you, SQLcl team, for fixing them.
>
> These bugs, and the time spent working through them with the SQLcl team, will stay in my memory. I am sure we could all have found better uses for that time 🙂, but I am glad this chapter is over.
>
> Most now have an honourable place in my regression testing kit, so we can catch them if they try to come back as zombies. Rest in peace.
{: .callout .callout-award }

| # | Bug | Was with us |
|---|---|---|
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#1-multiple-issues-with-srcdatabasesys-for-multi-schema-applications" target="_blank" rel="noopener noreferrer">1</a> | Wrong privileges exported or overwritten between schemas | 25.x - 26.1 |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#6-stage-command-always-regenerates-ords-changesets-even-when-ords_schema-export-type-is-disabled" target="_blank" rel="noopener noreferrer">6</a> | Unchanged ORDS definitions generating more changesets | 25.x - 26.1.2 |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#7-overcontrolling-lb-update-command" target="_blank" rel="noopener noreferrer">7</a> | Stage rejecting a customised `lb update` command | 25.x - 26.1 |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#8--o-option-of-project-export-does-not-export-synonyms" target="_blank" rel="noopener noreferrer">8</a> | Synonyms missing from `project export -o` | 26.1 - 26.3.0 |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#11-sqlcl-project-commands-fail-via-sqlcl-mcp" target="_blank" rel="noopener noreferrer">11</a> | SQLcl Project commands failing through MCP | 25.4.1 - 26.1.2 |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#12-project-export-adds-extra-semicolon-when-view-ends-with-line-comment" target="_blank" rel="noopener noreferrer">12</a> | Extra semicolon after a view's trailing line comment | 25.3.2 - 25.4.0 |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#13-project-stage-fails-inside-a-git-worktree" target="_blank" rel="noopener noreferrer">13</a> | Stage failing inside a Git worktree | 25.x - 26.1 |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#14-apex-changesets-redeployed-every-time-on-windows" target="_blank" rel="noopener noreferrer">14</a> | APEX applications redeployed every time on Windows | 25.4.1 - 26.1 |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#15-project-export-collapses-leading-comment-lines-in-package-specs-and-bodies" target="_blank" rel="noopener noreferrer">15</a> | Leading package comments collapsed on export | 25.x - 26.1 |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#16-project-stage-fails-with-hash-errors-on-apex-supporting-object-scripts" target="_blank" rel="noopener noreferrer">16</a> | Hash errors when staging APEX supporting object scripts | 26.1 - 26.2 |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#17-project-export-corrupts-binary-apex-static-files" target="_blank" rel="noopener noreferrer">17</a> | Binary APEX static files corrupted on export | 26.1.2 - 26.2.2 (readable)<br>26.2.2 - 26.3.1 (APEXlang) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#30-project-stage-does-not-update-the-apex-sqlcl_checksum" target="_blank" rel="noopener noreferrer">30</a> | Changed APEX applications not redeployed because of the checksum | 26.2.2 - 26.3.2 |

## Nominations

### Lifetime Achievement

> <img src="/assets/images/2026-12-14/sqlcl-project-trophy-gold-clean.png" alt="SQLcl Project Academy trophy" class="award-bug" width="220" height="220">
>
> **What earns this award**
>
> An issue must have been acknowledged by Oracle at least three months before the nominations and remain unresolved. Age alone is not enough. We are recognising persistence after the team has acknowledged the problem.
{: .callout .callout-award }

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#20-project-export-exports-ords-of-the-connected-user-instead-of-the-project-schemas" target="_blank" rel="noopener noreferrer">Bug #20</a>: ORDS exported for the connected user instead of the project schemas

Known since the early SQLcl Project releases in 2025, officially reported in September 2026 and acknowledged by the SQLcl team, this bug has happily survived several releases. It still forces people using a shared deployment account to export ORDS separately as each project schema. <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t011" target="_blank" rel="noopener noreferrer">Test case 011</a> captures it. Amazing resilience, and plenty of manual work to remember it by.

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#10-apexlang-apex-import-fails-via-sqlcl-mcp-with-ora-17274" target="_blank" rel="noopener noreferrer">Bug #10</a>: `apex import` fails via SQLcl MCP with `ORA-17274`

"Now import my APEXlang application into my development database." A reasonable request for an MCP agent, but this bug prevents it. First recorded in SQLcl 26.1.2 and <a href="https://forums.oracle.com/ords/apexds/post/apexlang-import-fails-via-sqlcl-mcp-with-error-ora-17274-co-5766" target="_blank" rel="noopener noreferrer">acknowledged by Oracle in June 2026</a>, it is still with us. Credit where it is due: by making us run the import manually, this bug prevents us from delegating too much to AI agents. Meaningful hands-on involvement for the developer, release after release.

### Best Everyday Annoyance

> <img src="/assets/images/2026-12-14/sqlcl-project-trophy-gold-clean.png" alt="SQLcl Project Academy trophy" class="award-bug" width="220" height="220">
>
> **What earns this award**
>
> Small interruptions with a talent for turning up every day. Extra files, stale files and cleanup that should never have been necessary.
{: .callout .callout-award }

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#9-project-stage-does-not-generate-drop-index-statements" target="_blank" rel="noopener noreferrer">Bug #9</a>: `project stage` does not generate `DROP INDEX`

Drop an index and `project stage` makes you write a custom changeset for the `DROP INDEX` yourself. I still cannot understand why routine index maintenance needs this extra ceremony.

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#22-project-export-lowercases-apexlang-file-and-folder-names" target="_blank" rel="noopener noreferrer">Bug #22</a>: APEXlang file and folder names lowercased (readable mode)

Readable-mode exports still lowercase APEXlang file and folder names, breaking references and validation. <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t001" target="_blank" rel="noopener noreferrer">Test case 001</a> and <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t005" target="_blank" rel="noopener noreferrer">test case 005</a> capture it. This was fixed in APEXlang mode in 26.3.1; the readable-mode version still keeps us busy.

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#23-project-export-exports-table-dml-and-users-that-were-not-requested" target="_blank" rel="noopener noreferrer">Bug #23</a>: Table DML and users exported without being requested

Ask for one application and get user definitions and table data too. <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t007" target="_blank" rel="noopener noreferrer">Test case 007</a> captures this generous interpretation of an export request. Adding filters for `TABLES_DML` and `ALL_USERS` stops it, once you know you need them.

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#28-apexlang-mode-a-second-export-of-an-unchanged-application-fails" target="_blank" rel="noopener noreferrer">Bug #28</a>: APEXlang mode: second export of an unchanged application fails

Export the application, make some changes in APEX Builder, export again, and in APEXlang mode `project export` stops with: "APEXlang export target has tracked or untracked Git changes [...] Commit, stash, or remove those changes before re-exporting." I get it, you want to protect my work. But this is a normal workflow, and it works in every other configuration. Give me a force option. Look at `rm`: if it did not have `-rf`, we would still be sitting at a Unix machine deleting files one by one. <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t021" target="_blank" rel="noopener noreferrer">Test case 021</a> captures it.

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#33-project-export-keeps-files-of-apex-components-deleted-in-apex" target="_blank" rel="noopener noreferrer">Bug #33</a>: Files of APEX components deleted in APEX are kept

Delete a page in APEX, export again, and its source file stays with you. <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t003" target="_blank" rel="noopener noreferrer">Test case 003</a> still catches this in readable mode. Deleting something once should really be enough, but this bug likes a personal follow-up in the source folder.

### Best Supported Issue

> <img src="/assets/images/2026-12-14/sqlcl-project-trophy-gold-clean.png" alt="SQLcl Project Academy trophy" class="award-bug" width="220" height="220">
>
> **What earns this award**
>
> For behaviours that SQLcl itself tells you are intended, or that the SQLcl team has confirmed are intended: "That's not a bug, it's a feature." These are my nominations for intentional decisions that, in my view, make development harder.
{: .callout .callout-award }

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#9-project-stage-does-not-generate-drop-index-statements" target="_blank" rel="noopener noreferrer">Bug #9</a>: `project stage` does not generate `DROP INDEX`

Drop an index and keep the table, and `project stage` explains:

> WARN: EMP_DEPTNO_FK_I (INDEX) will not be dropped explicitly; it will be removed automatically when EMP (TABLE) is dropped.

But what if I do not want to drop the table? Am I doing something wrong? Should I always drop the table when I drop an index? 🙂 Until someone tells me, ordinary index maintenance needs a custom changeset.

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#24-project-export-does-not-use-the-documented-apexlang-folder-layout" target="_blank" rel="noopener noreferrer">Bug #24</a>: Documented APEXlang folder layout not used

You would never guess from SQLcl's behaviour that this one is intended, but the SQLcl team has confirmed that the APEXlang-mode layout is. That qualifies it here too. Its main performances are in [Best Improvisation](#best-improvisation) and [Best Production Impact](#best-production-impact).

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#25-project-stage-refuses-the-apex-controller-generated-by-an-earlier-sqlcl-version" target="_blank" rel="noopener noreferrer">Bug #25</a>: `project stage` refuses the APEX controller of an earlier version

Upgrade SQLcl, run `project stage`, and you get this thoughtful message:

> The generated APEX install file dist\releases\apex\f106\f106.xml has been edited and stage will not overwrite it automatically. Restore the generated file, remove it, or merge your edits manually before running stage again

Nobody edited it. SQLcl Project itself changed the format between versions. If developer safety is really the main concern, give us a force option to override it, and make it configurable so we can use force by default.

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#26-apexlang-mode-keeps-the-legacy-sql-controller-in-apexchangelogxml" target="_blank" rel="noopener noreferrer">Bug #26</a>: APEXlang mode keeps the legacy SQL controller

Switch to APEXlang deployment, and `project export` and `project stage` greet you with another thoughtful message:

> WARN: apex.apexlang=true, but legacy APEX SQL source or stage content remains. Remove legacy src/database/&lt;schema&gt;/apex_apps/f&lt;app_id&gt; directories, remove legacy dist/releases/apex/f&lt;app_id&gt; directories, then run project export and project stage again. Found: dist\releases\apex\f106\f106.sql

You get it even when the legacy folders are gone from your branch but still exist in the branch you compare with, such as `main`. Incredible. And it is only a warning: stage carries on, and `apex.changelog.xml` ends up including the legacy `f106.xml` and `f106.sql` next to the new APEXlang controller, presumably for you to remove two of the three. <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t010" target="_blank" rel="noopener noreferrer">Test case 010</a> captures it. All of this could be replaced by one simple rule: "I have selected APEXlang mode. Whatever I had before, can I just get an APEXlang controller, please?"

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#28-apexlang-mode-a-second-export-of-an-unchanged-application-fails" target="_blank" rel="noopener noreferrer">Bug #28</a>: APEXlang mode: second export of an unchanged application fails

In APEXlang mode, SQLcl refuses to overwrite a working copy with uncommitted changes, even when those changes are its own previous export. A thoughtful safety net, but one without a force option, so every export needs a commit or stash first. <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t021" target="_blank" rel="noopener noreferrer">Test case 021</a> captures it.

### Best Improvisation

> <img src="/assets/images/2026-12-14/sqlcl-project-trophy-gold-clean.png" alt="SQLcl Project Academy trophy" class="award-bug" width="220" height="220">
>
> **What earns this award**
>
> Behaviour accepted or defended by the SQLcl team that contradicts SQLcl's own documentation and makes developers' lives harder.
{: .callout .callout-award }

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#24-project-export-does-not-use-the-documented-apexlang-folder-layout" target="_blank" rel="noopener noreferrer">Bug #24</a>: Documented APEXlang folder layout not used

The <a href="https://docs.oracle.com/en/database/oracle/sql-developer-command-line/26.3/sqcug/apexlang-project-structure-apexlang.html#GUID-101A04E5-6154-4BD9-8DDE-8E9CBF4882DF" target="_blank" rel="noopener noreferrer">documentation</a> gives us one APEXlang source structure: `f<app_id>/<app-alias>/`. SQLcl Project supplies two alternatives depending on the deployment mode, neither matching that structure. The SQLcl team has defended the APEXlang-mode layout as intentional. Two undocumented structures instead of one structure and one process that could serve both modes. Best Improvisation has a strong contender.

### Best SQL Deployment Guardian

> <img src="/assets/images/2026-12-14/sqlcl-project-trophy-gold-clean.png" alt="SQLcl Project Academy trophy" class="award-bug" width="220" height="220">
>
> **What earns this award**
>
> For behaviour, designed or accidental, that makes adopting APEXlang deployment harder than it should be. A strong candidate gives developers another reason to stay with SQL deployment.
{: .callout .callout-award }

- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#18-project-export-does-not-remove-stale-apex-alias-folders" target="_blank" rel="noopener noreferrer">Bug #18</a>: Stale APEX alias folders not removed. Change an application alias and the old source folder is left for you to remove.
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#24-project-export-does-not-use-the-documented-apexlang-folder-layout" target="_blank" rel="noopener noreferrer">Bug #24</a>: Documented APEXlang folder layout not used. Choosing a deployment format also changes the source layout. More on this finalist in [Best Production Impact](#best-production-impact).
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#26-apexlang-mode-keeps-the-legacy-sql-controller-in-apexchangelogxml" target="_blank" rel="noopener noreferrer">Bug #26</a>: APEXlang mode keeps the legacy SQL controller. The switch requires cleanup in both the current branch and `main`.
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#27-apexlang-mode-legacy-entries-come-back-when-the-deployment-is-regenerated" target="_blank" rel="noopener noreferrer">Bug #27</a>: APEXlang mode: legacy entries come back after regeneration. Clean everything up and regenerate the deployment, and the legacy entries return. Captured by <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t022" target="_blank" rel="noopener noreferrer">test case 022</a>.
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#28-apexlang-mode-a-second-export-of-an-unchanged-application-fails" target="_blank" rel="noopener noreferrer">Bug #28</a>: APEXlang mode: second export of an unchanged application fails. Exporting the next application change can demand a commit or stash first.
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#29-apexlang-mode-deployment-passes-no-workspace-when-the-schema-is-in-several-workspaces" target="_blank" rel="noopener noreferrer">Bug #29</a>: APEXlang mode: deployment passes no workspace. Multiple workspaces require an extra property before APEXlang deployment can work.
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#32-a-changeset-whose-apex-import-fails-is-recorded-as-run" target="_blank" rel="noopener noreferrer">Bug #32</a>: Changeset with a failed `apex import` recorded as run. An import can fail while deployment reports success. A particularly effective reason to postpone migration.

### Best Non-Project Bug

> <img src="/assets/images/2026-12-14/sqlcl-project-trophy-gold-clean.png" alt="SQLcl Project Academy trophy" class="award-bug" width="220" height="220">
>
> **What earns this award**
>
> For problems around SQLcl commands outside the `project` command family that get in the way of SQLcl Project or APEXlang work.
{: .callout .callout-award }

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#10-apexlang-apex-import-fails-via-sqlcl-mcp-with-ora-17274" target="_blank" rel="noopener noreferrer">Bug #10</a>: `apex import` fails via SQLcl MCP with `ORA-17274`

Our Lifetime Achievement nominee returns for preventing an MCP agent from importing an APEXlang application. The failing command is `apex import`, so the inconvenience reaches beyond SQLcl Project.

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#32-a-changeset-whose-apex-import-fails-is-recorded-as-run" target="_blank" rel="noopener noreferrer">Bug #32</a>: Changeset with a failed `apex import` recorded as run

Another nomination for `apex import`, this time for the error that never reaches the deployment result. Its full performance closes the ceremony below.

### Best Production Impact

> <img src="/assets/images/2026-12-14/sqlcl-project-trophy-gold-clean.png" alt="SQLcl Project Academy trophy" class="award-bug" width="220" height="220">
>
> **What earns this award**
>
> **And finally, our most important category.**
>
> A nominee needs a good chance of breaking a production deployment, hiding a failure until it reaches production, or making deployment work seriously difficult.
{: .callout .callout-award }

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#32-a-changeset-whose-apex-import-fails-is-recorded-as-run" target="_blank" rel="noopener noreferrer">Bug #32</a>: Changeset with a failed `apex import` recorded as run

Captured by <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t025" target="_blank" rel="noopener noreferrer">test case 025</a>: when `apex import` fails, the error is not passed back to Liquibase, and the changeset is recorded as completed. A perfect opportunity to break a production deployment without the developer noticing. This affects the APEXlang deployment path, which I cannot recommend while failure can look like success. Impressive work, bug #32!

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#29-apexlang-mode-deployment-passes-no-workspace-when-the-schema-is-in-several-workspaces" target="_blank" rel="noopener noreferrer">Bug #29</a>: APEXlang mode: deployment passes no workspace

This hits any deployment where the import can see more than one workspace: typically an account with elevated credentials that runs deployments for several workspaces, or an application schema that belongs to more than one. With no workspace property set, the import reports "Multiple workspaces available" and installs nothing. But that is just a message. This is where bug #32 kicks in: the changeset is recorded as run, the deployment reports success, and the poor developer only finds out that nothing was deployed when it is too late. A true team effort, with #32 providing the cover-up. <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t026" target="_blank" rel="noopener noreferrer">Test case 026</a> captures the multi-workspace schema case. To work around it, set `apex.<alias>.workspace` in a properties file or deploy in SQL mode. Amazing negative impact for anyone trying to migrate from SQL to APEXlang deployment.

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#24-project-export-does-not-use-the-documented-apexlang-folder-layout" target="_blank" rel="noopener noreferrer">Bug #24</a>: Documented APEXlang folder layout not used

<a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t006" target="_blank" rel="noopener noreferrer">Test case 006</a> captures the split: choosing between SQL and APEXlang deployment also changes where the APEXlang source lives. Instead of one source layout serving both deployment formats, we get two, and room for a whole family of export problems. Few nominees have generated as much follow-up work! Thanks to this bug, there are now two streams of work, for the SQLcl team to maintain and for us to check, where honestly one would do. My <a href="https://alexonapex.com/blog/2026/09/11/sqlcl-project-26-2-2-two-apexlang-directory-structures-one-migration-blocker/" target="_blank" rel="noopener noreferrer">September article</a> has the details.

#### <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#20-project-export-exports-ords-of-the-connected-user-instead-of-the-project-schemas" target="_blank" rel="noopener noreferrer">Bug #20</a>: ORDS exported for the connected user instead of the project schemas

If you are busy modifying ORDS objects, this bug can seriously get in the way of using SQLcl Project. Instead of the project schemas' definitions, it exports those of the connected user. To work around it, you either export separately as each schema, or call `ORDS_EXPORT_ADMIN` yourself, save the result in a custom changeset, and repeat that dance every time you add an ORDS component or move to a new ORDS version. An impressive impact on anyone working through a shared deployment account.

## Summary of nominees

For your convenience, here are all the bugs nominated this year, ordered by bug number. You can see which ones are making an impact in more than one way.

| Bug # | Bug | Nominations |
|---|---|---|
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#9-project-stage-does-not-generate-drop-index-statements" target="_blank" rel="noopener noreferrer">9</a> | `project stage` does not generate `DROP INDEX` | [Best Everyday Annoyance](#best-everyday-annoyance)<br>[Best Supported Issue](#best-supported-issue) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#10-apexlang-apex-import-fails-via-sqlcl-mcp-with-ora-17274" target="_blank" rel="noopener noreferrer">10</a> | `apex import` fails via SQLcl MCP with `ORA-17274` | [Lifetime Achievement](#lifetime-achievement)<br>[Best Non-Project Bug](#best-non-project-bug) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#18-project-export-does-not-remove-stale-apex-alias-folders" target="_blank" rel="noopener noreferrer">18</a> | Stale APEX alias folders not removed | [Best SQL Deployment Guardian](#best-sql-deployment-guardian) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#20-project-export-exports-ords-of-the-connected-user-instead-of-the-project-schemas" target="_blank" rel="noopener noreferrer">20</a> | ORDS exported for the connected user instead of the project schemas | [Lifetime Achievement](#lifetime-achievement)<br>[Best Production Impact](#best-production-impact) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#22-project-export-lowercases-apexlang-file-and-folder-names" target="_blank" rel="noopener noreferrer">22</a> | APEXlang file and folder names lowercased (readable mode) | [Best Everyday Annoyance](#best-everyday-annoyance) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#23-project-export-exports-table-dml-and-users-that-were-not-requested" target="_blank" rel="noopener noreferrer">23</a> | Table DML and users exported without being requested | [Best Everyday Annoyance](#best-everyday-annoyance) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#24-project-export-does-not-use-the-documented-apexlang-folder-layout" target="_blank" rel="noopener noreferrer">24</a> | Documented APEXlang folder layout not used | [Best Supported Issue](#best-supported-issue)<br>[Best Improvisation](#best-improvisation)<br>[Best SQL Deployment Guardian](#best-sql-deployment-guardian)<br>[Best Production Impact](#best-production-impact) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#25-project-stage-refuses-the-apex-controller-generated-by-an-earlier-sqlcl-version" target="_blank" rel="noopener noreferrer">25</a> | `project stage` refuses the APEX controller of an earlier version | [Best Supported Issue](#best-supported-issue) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#26-apexlang-mode-keeps-the-legacy-sql-controller-in-apexchangelogxml" target="_blank" rel="noopener noreferrer">26</a> | APEXlang mode keeps the legacy SQL controller | [Best Supported Issue](#best-supported-issue)<br>[Best SQL Deployment Guardian](#best-sql-deployment-guardian) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#27-apexlang-mode-legacy-entries-come-back-when-the-deployment-is-regenerated" target="_blank" rel="noopener noreferrer">27</a> | APEXlang mode: legacy entries come back after regeneration | [Best SQL Deployment Guardian](#best-sql-deployment-guardian) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#28-apexlang-mode-a-second-export-of-an-unchanged-application-fails" target="_blank" rel="noopener noreferrer">28</a> | APEXlang mode: second export of an unchanged application fails | [Best Everyday Annoyance](#best-everyday-annoyance)<br>[Best Supported Issue](#best-supported-issue)<br>[Best SQL Deployment Guardian](#best-sql-deployment-guardian) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#29-apexlang-mode-deployment-passes-no-workspace-when-the-schema-is-in-several-workspaces" target="_blank" rel="noopener noreferrer">29</a> | APEXlang mode: deployment passes no workspace | [Best SQL Deployment Guardian](#best-sql-deployment-guardian)<br>[Best Production Impact](#best-production-impact) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#32-a-changeset-whose-apex-import-fails-is-recorded-as-run" target="_blank" rel="noopener noreferrer">32</a> | Changeset with a failed `apex import` recorded as run | [Best SQL Deployment Guardian](#best-sql-deployment-guardian)<br>[Best Non-Project Bug](#best-non-project-bug)<br>[Best Production Impact](#best-production-impact) |
| <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#33-project-export-keeps-files-of-apex-components-deleted-in-apex" target="_blank" rel="noopener noreferrer">33</a> | Files of APEX components deleted in APEX are kept | [Best Everyday Annoyance](#best-everyday-annoyance) |

## Cast your votes

You do not need to reproduce every nominee to participate. Tell me which one affects your work and why. A short account of the impact is more useful than a vote with no context.

Use **Discuss this post** at the bottom of the article, comment on the LinkedIn post sharing it, or tag me in one of my SQLcl forum threads linked here. A simple ballot is enough:

> **Category:** Best Production Impact  
> **Nominee:** Bug #32 (test 025)  
> **Why:** I need the deployment result to tell me whether the application was actually imported.

Please include your SQLcl version and, where relevant, your APEX, ORDS and database versions and export mode. You can nominate another issue, propose a category or tell me a workaround has stopped working. If you have evidence that something is fixed, that is particularly welcome.

I will keep the nominations updated as I verify changes. In February 2027, we will check which nominees are still in the race and choose the winners from the surviving entries. A fix in the meantime gets a thank-you and a withdrawal. No acceptance speech required.

## Conclusion

The SQLcl Project Academy Awards are my festive way of taking stock of 2026 and asking for your experience alongside my tests. There has been useful progress, and the tribute at the start matters. The checksum fix in 26.3.2 is exactly the kind of change that lets me retire a workaround with pleasure.

There is still a ballot's worth of work to do. Read the evidence, vote for the issues that matter to you, and help make the next report more useful. The SQLcl team is invited to join us, including by removing nominees before February. I would be very happy if Mister and I had to find something else to talk about.

## Sources

- <a href="https://www.talan.com/americas/en/oracle-apex-week" target="_blank" rel="noopener noreferrer">Talan Oracle APEX Week, December 14 to 18, 2026</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#30-project-stage-does-not-update-the-apex-sqlcl_checksum" target="_blank" rel="noopener noreferrer">realSQLclProject bug #30</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t024" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 024</a>
- <a href="https://alexonapex.com/blog/2026/11/27/upgrading-apex-26-2-sqlcl-26-3/" target="_blank" rel="noopener noreferrer">Alex on APEX: Upgrading to APEX 26.2 with SQLcl Project 26.3</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/results/apex26.2/README.md" target="_blank" rel="noopener noreferrer">realSQLclProject: APEX 26.2 regression results</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/results/README.md" target="_blank" rel="noopener noreferrer">realSQLclProject: configuration index</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/results/apex26.2/26.3.2/results.md" target="_blank" rel="noopener noreferrer">realSQLclProject: SQLcl 26.3.2 results in the APEX 26.2 configuration</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/README.md" target="_blank" rel="noopener noreferrer">realSQLclProject: regression suite README</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md" target="_blank" rel="noopener noreferrer">realSQLclProject: SQLcl Project bugs document</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#1-multiple-issues-with-srcdatabasesys-for-multi-schema-applications" target="_blank" rel="noopener noreferrer">realSQLclProject bug #1</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#6-stage-command-always-regenerates-ords-changesets-even-when-ords_schema-export-type-is-disabled" target="_blank" rel="noopener noreferrer">realSQLclProject bug #6</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#7-overcontrolling-lb-update-command" target="_blank" rel="noopener noreferrer">realSQLclProject bug #7</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#8--o-option-of-project-export-does-not-export-synonyms" target="_blank" rel="noopener noreferrer">realSQLclProject bug #8</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#11-sqlcl-project-commands-fail-via-sqlcl-mcp" target="_blank" rel="noopener noreferrer">realSQLclProject bug #11</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#12-project-export-adds-extra-semicolon-when-view-ends-with-line-comment" target="_blank" rel="noopener noreferrer">realSQLclProject bug #12</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#13-project-stage-fails-inside-a-git-worktree" target="_blank" rel="noopener noreferrer">realSQLclProject bug #13</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#14-apex-changesets-redeployed-every-time-on-windows" target="_blank" rel="noopener noreferrer">realSQLclProject bug #14</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#15-project-export-collapses-leading-comment-lines-in-package-specs-and-bodies" target="_blank" rel="noopener noreferrer">realSQLclProject bug #15</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#16-project-stage-fails-with-hash-errors-on-apex-supporting-object-scripts" target="_blank" rel="noopener noreferrer">realSQLclProject bug #16</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#17-project-export-corrupts-binary-apex-static-files" target="_blank" rel="noopener noreferrer">realSQLclProject bug #17</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#20-project-export-exports-ords-of-the-connected-user-instead-of-the-project-schemas" target="_blank" rel="noopener noreferrer">realSQLclProject bug #20</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t011" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 011</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#10-apexlang-apex-import-fails-via-sqlcl-mcp-with-ora-17274" target="_blank" rel="noopener noreferrer">realSQLclProject bug #10</a>
- <a href="https://forums.oracle.com/ords/apexds/post/apexlang-import-fails-via-sqlcl-mcp-with-error-ora-17274-co-5766" target="_blank" rel="noopener noreferrer">Oracle Forums: APEXlang IMPORT fails via SQLcl MCP with ORA-17274</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#23-project-export-exports-table-dml-and-users-that-were-not-requested" target="_blank" rel="noopener noreferrer">realSQLclProject bug #23</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t007" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 007</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#33-project-export-keeps-files-of-apex-components-deleted-in-apex" target="_blank" rel="noopener noreferrer">realSQLclProject bug #33</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t003" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 003</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#9-project-stage-does-not-generate-drop-index-statements" target="_blank" rel="noopener noreferrer">realSQLclProject bug #9</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#25-project-stage-refuses-the-apex-controller-generated-by-an-earlier-sqlcl-version" target="_blank" rel="noopener noreferrer">realSQLclProject bug #25</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#26-apexlang-mode-keeps-the-legacy-sql-controller-in-apexchangelogxml" target="_blank" rel="noopener noreferrer">realSQLclProject bug #26</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t010" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 010</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#28-apexlang-mode-a-second-export-of-an-unchanged-application-fails" target="_blank" rel="noopener noreferrer">realSQLclProject bug #28</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t021" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 021</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#18-project-export-does-not-remove-stale-apex-alias-folders" target="_blank" rel="noopener noreferrer">realSQLclProject bug #18</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#22-project-export-lowercases-apexlang-file-and-folder-names" target="_blank" rel="noopener noreferrer">realSQLclProject bug #22</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t001" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 001</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t005" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 005</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#24-project-export-does-not-use-the-documented-apexlang-folder-layout" target="_blank" rel="noopener noreferrer">realSQLclProject bug #24</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#27-apexlang-mode-legacy-entries-come-back-when-the-deployment-is-regenerated" target="_blank" rel="noopener noreferrer">realSQLclProject bug #27</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t022" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 022</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#29-apexlang-mode-deployment-passes-no-workspace-when-the-schema-is-in-several-workspaces" target="_blank" rel="noopener noreferrer">realSQLclProject bug #29</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/docs/10.1-sqlcl_project_bugs.md#32-a-changeset-whose-apex-import-fails-is-recorded-as-run" target="_blank" rel="noopener noreferrer">realSQLclProject bug #32</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t025" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 025</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t026" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 026</a>
- <a href="https://github.com/akluev/realSQLclProject/blob/main/regression/tests.md#t006" target="_blank" rel="noopener noreferrer">realSQLclProject regression test 006</a>
- <a href="https://alexonapex.com/blog/2026/09/11/sqlcl-project-26-2-2-two-apexlang-directory-structures-one-migration-blocker/" target="_blank" rel="noopener noreferrer">Alex on APEX: SQLcl Project 26.2.2 - Two APEXlang Directory Structures, One Migration Blocker</a>
- <a href="https://docs.oracle.com/en/database/oracle/sql-developer-command-line/26.3/sqcug/apexlang-project-structure-apexlang.html#GUID-101A04E5-6154-4BD9-8DDE-8E9CBF4882DF" target="_blank" rel="noopener noreferrer">Oracle SQLcl 26.3 documentation: APEXlang project structure</a>
