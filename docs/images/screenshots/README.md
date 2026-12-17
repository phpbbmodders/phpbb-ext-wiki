# phpBB Modders Wiki screenshots

Screenshots of the phpBB Modders Wiki 1.1.0-a2-dev on phpBB 3.3.20 with the prosilver style. Click an image for the full size.

## Overview

The wiki's front page: search, a box for creating an article, the articles waiting for approval, and lists of important, popular, latest and all articles.

<a href="wiki-overview.png"><img src="wiki-overview.png" alt="The wiki overview page with the search box, pending articles and the article lists" width="640" height="722"></a>

## An article

An article with its buttons for editing, version history, protection and watching, and its What links here list.

<a href="wiki-article-view.png"><img src="wiki-article-view.png" alt="The Getting Started article with links to other articles and its What links here list" width="640" height="450"></a>

## Editing

The edit form, with the article's title, description, text, sources and options.

<a href="wiki-edit.png"><img src="wiki-edit.png" alt="The edit form for Getting Started, with the BBCode toolbar, smilies, sources and options" width="640" height="574"></a>

## Pending review

Edits waiting for approval are listed on the overview page, with Approve and Disapprove links.

<a href="wiki-pending-articles.png"><img src="wiki-pending-articles.png" alt="The Pending articles list with Formatting Guide and its Approve and Disapprove links" width="640" height="37"></a>

## Comparing versions

Comparing the live version with a pending edit shows, in the readable view, what the edit changes, with buttons to approve or disapprove it. **Source** shows the BBCode diff instead.

<a href="wiki-compare.png"><img src="wiki-compare.png" alt="The readable compare of versions 9 and 10, with added text in green and Approve version 10 and Disapprove version 10 buttons" width="640" height="450"></a>

## Moderator controls

The version history page has a **Restore** link for each older version, and a **Moderator controls** menu for taking an article offline, moving it, protecting it, or deleting it.

<a href="wiki-moderator-controls.png"><img src="wiki-moderator-controls.png" alt="The version history of Formatting Guide with Restore links and the Moderator controls menu open" width="640" height="450"></a>

## Moving an article

**Move article** gives an article a new name. Every version, its uploaded files and its watchers move with it, and a redirect can be left at the old name.

<a href="wiki-move.png"><img src="wiki-move.png" alt="The Move article form for Requirements with the new name, title and Leave a redirect at the old name" width="640" height="450"></a>

## Two people editing one article

With **Notice** (the default), the edit form names whoever else has the article open, and since when.

<a href="wiki-edit-notice.png"><img src="wiki-edit-notice.png" alt="The edit form with a notice that Jane Editor has the article open for editing" width="640" height="327"></a>

## An article locked by another editor

With **Lock**, a second editor is told who holds the article and until when; moderators also get **Break the lock**.

<a href="wiki-edit-locked.png"><img src="wiki-edit-locked.png" alt="The page saying Jane Editor is editing the article and holds it, with Break the lock and Back to article links" width="640" height="450"></a>

## Settings

ACP » Extensions » Wiki » Settings has the header link icon, watching, what happens when two people edit one article and for how long, the template nesting depth, the Recent changes feed and the discussion forum.

<a href="wiki-acp-settings.png"><img src="wiki-acp-settings.png" alt="The wiki settings page in the ACP" width="640" height="450"></a>

## Protecting an article

**Protect article**, under Moderator controls, names the groups whose members may edit an article.

<a href="wiki-protect.png"><img src="wiki-protect.png" alt="The Protect article page for Configuration with Global moderators ticked" width="640" height="450"></a>

## A protected article

A protected article says who may edit it, below the article; the padlock button among its buttons turns red while the article is protected.

<a href="wiki-protected-article.png"><img src="wiki-protected-article.png" alt="The Configuration article with a red padlock button and the note Only members of Global moderators can edit this article" width="640" height="450"></a>

## Protected articles in the lists

In the wiki's lists, a lock beside the title marks a protected article; hovering it names the groups.

<a href="wiki-protected-list.png"><img src="wiki-protected-list.png" alt="Recent changes with a lock beside the Configuration article" width="640" height="177"></a>

## Templates

The templates page lists every template, with a **How to use templates** box, and under each template a preview and how to write it.

<a href="wiki-templates.png"><img src="wiki-templates.png" alt="The templates page with its help box and the Infobox template's preview open" width="640" height="454"></a>

## Starting from a template

A new article can start from a template. A template that takes values asks for them, and they are written into the new article's text; a box left empty is left out.

<a href="wiki-start-values.png"><img src="wiki-start-values.png" alt="The new article form with Start from set to Release and boxes for the template's version and date values" width="640" height="552"></a>

## Infobox, navbox and centred text

An article with an infobox at the right, a centred line and a navbox: a box of links the reader can close. The starter templates `{{Infobox}}` and `{{Navbox}}` draw them.

<a href="wiki-infobox-navbox.png"><img src="wiki-infobox-navbox.png" alt="The Wiki extension article with an infobox, a centred line and a Wiki help navbox" width="640" height="454"></a>

## Starter templates

ACP » Extensions » Wiki » Starter templates gets the templates of [phpbbmodders/wiki-templates](https://github.com/phpbbmodders/wiki-templates) and installs the ones ticked. A template the board already has, and one whose page was edited on the board, are listed but not ticked.

<a href="wiki-acp-starter-templates.png"><img src="wiki-acp-starter-templates.png" alt="The Starter templates page in the ACP with its download, update check and install sections" width="640" height="494"></a>

## BBCodes only for the wiki

ACP » Extensions » Wiki » BBCodes lists the board's custom BBCodes. A ticked one works only in wiki articles, and its button shows only in the wiki editor.

<a href="wiki-acp-bbcodes.png"><img src="wiki-acp-bbcodes.png" alt="The wiki BBCodes page in the ACP with the note BBCode ticked" width="640" height="450"></a>

## Categories

The categories page lists every category with its description, with a **How to use categories** box, and under each category its articles and how to add one.

<a href="wiki-categories.png"><img src="wiki-categories.png" alt="The categories page with its help box and the Guides category's articles open" width="640" height="454"></a>

## Linking between articles

Links written as `[[Article name]]`. Links to articles that don't exist yet are red.

<a href="wiki-article-links.png"><img src="wiki-article-links.png" alt="Article text with links to Requirements and Configuration, and red links to Upgrading and troubleshooting tips" width="640" height="40"></a>

## What links here

Below each article, **What links here** lists the other articles that link to it.

<a href="wiki-what-links-here.png"><img src="wiki-what-links-here.png" alt="The Requirements article with its What links here list" width="640" height="450"></a>

## The Wiki link button

The **Wiki link** button in the editor toolbar (outlined) inserts the brackets.

<a href="wiki-link-button.png"><img src="wiki-link-button.png" alt="The editor toolbar with the Wiki link button outlined" width="640" height="15"></a>
