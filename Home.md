# FicFlairBot

**FicFlairBot** manages a subreddit's auto-assigned user flair.

## Prerequisites

 * Python 3.5+
 * PRAW 6.5+
 * prawutils 1.0.0
 * Reddit account with mod privileges on the target subreddit(s)

## Summary

FicFlairBot was intended to be used with the [Ficiverse](https://old.reddit.com/r/Ficiverse/wiki/welcome) network of subreddits, and it is currently hardcoded for [/r/IAmAFiction](https://old.reddit.com/r/IAmAFiction/).

Specifically, it is currently hard-coded to manage a single user flair: "Avid Commenter". FicFlairBot automatically assigns this flair to any user who has made 10 or more comments on posts other than their own within the current month. It also notifies them in a reply that it has assigned the flair. FicFlairBot will not remove any existing custom flair text, but will instead modify it to append the "Avid Commenter" flair.

FicFlairBot automatically removes the flair from any user not meeting the qualifications. This is to clean up flair assignments from the previous month and also remove the flair from anyone who has dropped below the threshold due to comment deletions.

A *praw.ini* file with necessary configuration for "[bot2]" should be placed in the directory from which the script will be called. For more information, see the PRAW documentation for [praw.ini files](https://praw.readthedocs.io/en/latest/getting_started/configuration/prawini.html).

This manual assumes you have access to the FicFlairBot app configuration and reddit account, or that you know how to configure your own. If you do not know how to set this up, consult reddit's [API Access wiki](https://www.reddit.com/wiki/api#wiki_read_the_full_api_terms_and_sign_up_for_usage.).