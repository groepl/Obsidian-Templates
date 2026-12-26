---
tags:
  - type/project
  - type/post
  - theme/xyz
  - target/linkedin
  - target/forumobsidian
  - target/forumzettelkasten
  - target/reddit
visual: "![[image.jpg]]"
lead: +++ Lead paragraph goes here +++
published:
views: 0
feedbacks: 0
created: {{DATE:YYYY-MM-DD, HH:mm}}
modified: {{DATE:YYYY-MM-DD, HH:mm}}
template_type: Comment
template_version: "1.37"
---

# Comment - {{Title}}
<!--  Clear and descriptive title -->

<!-- My sketchnote if available -->
```dataviewjs 
dv.paragraph(dv.current().visual);
```
<small>_Edit: [[]]_</small>

<!-- Main content of this story -->
### Post


### Reply


**Feedback**
<!-- Any critique, ideas or questions from social media or other audience? --> 
- 

**Tasks**
<!-- What remains to be done do get the final version? --> 
- 

**Questions**
<!-- What remains for you to consider in the draft version? --> 
- 

---
**Latest Posts**
<!-- Links to chapters from e-book -->

```dataview
TABLE 
	file.cday AS "Date"
FROM #target/linkedin 
SORT file.cday DESC
LIMIT 10
```


---
# Back Matter

**_Sources_**
<!-- always keep a link to the [[source]] --> 
- based_on::

**_References_**
<!-- see: [[permanent note]] because <reason> -->
- see:: 

**_Context_**
<!-- the scene at capture — see Subjective Context Principle. Optional but preferred. -->
- scene:: 

**_Terms_**
<!-- optional link to [[literature note]] with term & definition. -->
- term::

**_Targets_**
<!-- optional link to [[project note]] or published content. -->
- used_by::

**_Template Help_**
<!-- link to external help pages on GitHub. -->
- [GitHub - Obsidian-Templates for Zettelkasten.](https://github.com/groepl/Obsidian-Templates)

<!--  © 2022-2026 by Edmund Gröpl under CC BY-NC-SA 4.0 -->
