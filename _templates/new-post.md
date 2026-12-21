---
# =====================================================================
# NEW POST TEMPLATE  (this folder is never published)
# Lines starting with "#" up here are notes. They never show on the site.
#
# 1. Copy this whole file. Create a new file in the _posts folder named:
#        YYYY-MM-DD-labname-walkthrough.md
#    e.g. 2026-12-21-induction-walkthrough.md
#    - all lowercase, dashes instead of spaces
#    - exactly one ".md" at the end (not ".md.md")
#    - the date in the file name is the post's date
# 2. Upload the screenshots to the folder:
#        assets/img/labname-walkthrough/
#    and put that same folder name in media_subpath below.
# 3. Replace every LABNAME and CAPITALS placeholder below.
# =====================================================================
title: LABNAME Walkthrough
# One sentence on the attack path. Keep the quotes.
# It is shown under the title, on the home page and in Google results.
description: "LABNAME lab walkthrough: ONE SENTENCE ON THE ATTACK PATH."
# One or two categories. Reuse the existing names exactly, or a second
# category page appears: Active Directory, Windows Hacking, Linux
# e.g. [Windows Hacking] or [Active Directory, Windows Hacking]
categories: [Windows Hacking]
# Any number of tags, separated by commas.
tags: [Windows, Privilege Escalation]
# Must match the screenshots folder exactly, with a slash at both ends.
media_subpath: /assets/img/labname-walkthrough/
# Leave this line as it is (it stops {{ }} in commands from breaking the page).
render_with_liquid: false
---

<!--
  Notes like this one, between the arrow brackets, never show on the site.

  Checklist items need a SPACE inside the brackets:
      * [ ] Not done yet        shows an empty circle
      * [x] Done                shows a ticked circle
      * [] Wrong                shows the brackets as text

  Indent sub-items with 4 spaces.
-->

## Machine Specific Summary

* [ ] Nmap the target
* [ ] Enumeration
    * [ ] HTTP
        * [ ] WHAT YOU FOUND ON THE WEBSITE.
    * [ ] SMB
        * [ ] WHAT YOU FOUND ON SMB.
* [ ] Initial Access
    * [ ] HOW YOU GOT THE FIRST SHELL.
* [ ] Privilege Escalation
    * [ ] HOW YOU GOT ADMINISTRATOR OR ROOT.

## Enumeration

### Nmap Output

```
PASTE THE NMAP OUTPUT HERE
```

### HTTP Enumeration

WRITE WHAT YOU FOUND.

<!--
  Screenshot: put the file name only (the folder comes from media_subpath),
  and replace "alt text" with a few words describing the screenshot:
      ![Login page of the web app](image-1.png)

  A link to a website has NO "!" in front:
      [Impacket](https://github.com/fortra/impacket)

  Commands go between two lines of three backticks:
      ```
      nxc smb 10.0.0.1 -u 'guest' -p '' --shares
      ```

  A line of three dashes (---) draws a divider. Leave an empty line above it,
  otherwise the text right above it turns into a big heading.
-->

## Initial Access

WRITE HOW YOU GOT IN.

## Privilege Escalation

WRITE HOW YOU GOT ADMINISTRATOR OR ROOT.
