---
layout: post
title:  "AI Usage for Debugging"
date:   2026-12-17 15:20:00 -0600
categories: AI
---

## Using AI to debug broken links

Broken links are often easy to miss because a page can look complete while several of its links point to the wrong place. I use AI to search the repository for Markdown links, compare each URL with the post filenames and front matter, and identify mismatches. The AI is useful as a fast first pass, but I verify each proposed change because a link can look reasonable while still using the wrong date or filename.

When debugging this blog, I found navigation links that used the post title instead of the actual source filename, such as linking to `Database-Update.html` when the post file is named `Making-A-Databse.markdown`. I also found a UML implementation link with a date of December 11 even though the post's front matter uses November 11. I corrected those URLs in the "Now" and "Homelab" pages and corrected the startup post link so it matches the filename `Lessons-From-Starup.markdown`. Finally, I checked repository status to make sure only the intended files changed.

The result was not a blind search-and-replace. I compared the links against the relevant files, checked the Jekyll front matter, and applied only the URL corrections supported by the repository. I then ran `bundle exec jekyll build`; Jekyll generated the site successfully. It printed notices about optional Faraday retry middleware and missing GitHub API authentication, but neither prevented the build. A safe workflow is to let AI collect candidates, keep the change set small, review the diff, and build or preview the site before considering the issue fixed.

## Using AI to find issues

AI is also useful for finding issues that are not immediate build failures. I can ask it to inspect a page for inconsistent dates, duplicated links, typos in navigation text, missing sections, or instructions that contradict the repository. It can search many files quickly and explain its reasoning with exact file names and lines.

I used this approach to search the post and navigation files, compare internal links with available posts, and look for a few likely failure patterns. This kind of review is especially valuable before a commit because it catches small problems that are easy to overlook after repeated editing. It does not replace testing: I still run the smallest relevant build or link check, review any warnings, and confirm the output.

The most important rule is to give the AI a focused objective and verify the evidence. A prompt such as "find broken internal post links" is more useful than "make this blog better," and asking for affected filenames makes it easier to review the work. That combination keeps the AI useful for bug discovery while preserving human judgment for changes that affect the site's behavior.