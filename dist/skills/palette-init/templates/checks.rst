Checks — <Project>
==================

:Status: Maintained
:Date: <YYYY-MM-DD>

Families
--------

:<family>: <project path>

<Where each family placed at a project path lives, as layout.rst places it,
one field per family named by its key; a checkout without _palette/ reads
exactly these places and walks nothing else. Internal families and the checks
document itself are not listed. With none, state None.>

Settings
--------

:Edit check: both | base | sentences | off
:Link check: all | documents

<How rule P021 checks a changeset's replace and delete edits: base reports an
edit whose target changed after it was written, sentences reports the
sentences of its target that a replace edit drops, both applies base to edits
that recorded a base and sentences to the rest, off checks nothing. Without
the field the mode is both. Which missing link targets rule P004 reports: all,
or documents, only those inside the places the document families occupy, for
a check over a copy that holds only the documents; without the field the mode
is all, and a project whose build checks the documents alone passes
--link-check documents there instead. With no setting, state None.>

Rules
-----

<ID> <Rule name>
~~~~~~~~~~~~~~~~

:Severity: error | warning
:Families: <family>; <family>
:Forbid: <regular expression>
:Require: <field name>
:Values: <value>; <value>
:Message: <what is wrong and how to fix it>

<One subsection per declarative rule; its id does not begin with P. A rule
has Forbid, a pattern no block of prose of a document of those families may
match, read with its lines joined by single spaces, or Require, a header
field every such document carries, with Values optionally limiting its
value; never both. With no rule, state None.>

Modules
-------

<name>
~~~~~~

:Program: <project-relative path>
:Source: <project-relative path>; <project-relative path>
:Rules: <rule id or prefix>; <rule id or prefix>
:Timeout: <seconds> s
:Missing: <what to do when the program is not there>

<One subsection per executable module. Source names the files and folders the
program is built from, or the program itself when it is a committed script;
the user's consent covers the declaration and those files. Rules lists the
ids, or prefixes of the ids, the module may report. Timeout defaults to 30 s.
With no module, state None.>

License
-------

:Expression: <SPDX license expression>
:Families: <family>; <family>
:Indexes: no | yes

<The SPDX license expression every document of the listed families begins
with, as the comment ``.. SPDX-License-Identifier: <expression>`` and a blank
line. Families defaults to every family placed at a project path; staging
documents carry the header of the documents they mirror, and the generated
indexes carry it only with Indexes yes. Without Expression no header is
written or checked. With no license, state None.>
