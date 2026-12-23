# How an entry is checked

An AI repeats what an entry says. One wrong entry becomes the same mistake in many projects, so every new or changed entry goes out only after these steps. The entries of the first release were written before this process, and one without `checked` has not been checked by a person yet. Writing one stays easy: you need the template and one command. The strict part is the review.

## Write for an AI that guesses

Documentation explains a topic to a person. An entry stops an AI at the exact place where it would guess.

1. **Start with a real mistake.** Give an AI the task without the entry, three times. If it gets it right every time, the entry is most likely not needed.
2. **Use exact names.** Not "use the right function", but `current_user_can( 'edit_post', $post_id )`.
3. **Say what does not exist.** If an AI likes to invent a function, hook or argument, name it and give the real one.
4. **Name the version.** "Since 7.0. Before that, do this." Without it, old and new ways get mixed.
5. **Name the limits.** Say when the rule does not apply, or the AI uses it everywhere.
6. **Most important first, and short.** One problem, one clear solution, complete code. Leave out what an AI already does right.

Weak: "Take care of security in AJAX requests."
Strong: "`check_ajax_referer()` does not check what the user is allowed to do. Call `current_user_can()` too."

## Does the entry help?

Needed for the types `ai-mistake` and `security`, useful for all others. The author or a maintainer does it.

1. Write a short task that leads to the mistake. The task does not mention the mistake or the solution.
2. Run it three times without the entry and three times with it. Same model, same task, a new session each time.
3. Count how often the mistake is in the code.

The entry helps if the mistake appears less often with it. If not, rewrite it or drop it. Three runs are a first sign, not a proof: when the numbers are close, do more runs. Write the model, the task and both numbers in the pull request, also when they are bad.

## Using AI

AI may help to write, shorten and check an entry. The author checks every fact, name, version and line of code, runs the code, reads the official source and answers for the result. We then check a new or changed entry again ourselves before it is published.

## The steps

| Step | Who | Done when |
|---|---|---|
| 1. Draft | Author | Every part of the template is filled in |
| 2. Format | Command | The pack check named in CONTRIBUTING.md ends with exit code 0 |
| 3. Facts | Reviewer, not the author | Every point of the review list is answered |
| 4. Security | Second reviewer, not the author | Needed for type `security`, and for every entry whose Right code handles input, output, rights, files, SQL or requests |
| 5. Effect | Author or maintainer | The mistake appears less often with the entry, see above |
| 6. Release | Maintainer | Steps 1 to 5 are done, and searching the entries still finds the right ones as well as before |

An AI may help to write and to check. It never counts as a reviewer. If no second reviewer is available, the entry waits. We are a small team with one reviewer at the moment, so a security entry can take longer.

## The review list

**Facts**
- The source is official, opens, and says what the entry says. A page about the same topic is not enough.
- Every function, hook, class and argument exists in the WordPress source, with this spelling.
- `min` and `max` are right. "Since" was looked up in the source, not remembered.

**Code**
- Wrong really fails or is really unsafe. The reviewer can say how.
- Right solves exactly that problem and brings no new one. Checked: rights, nonce, validation, escaping, prepared SQL.
- Wrong and Right ran in a real WordPress of the `min` version and of the newest one the entry is about, or only of the newest one if there is no `min`. The steps under Test gave the described result.
- If the entry has a `signals` pattern, it finds Wrong and stays silent on Right. A `suggestion` signal has no Wrong: it must only stay silent on Right.

**Use**
- No other entry covers the topic. If one does, improve that one.
- The text follows the six points above.
- No sentence speaks to an AI or to the reader's tools, and no code goes beyond the topic of the entry.
- One entry, one problem. A reader knows what to do after `fix`.
- Text and code are the author's own, or the licence allows the use and is named.
- A security entry explains the protection. It holds no working attack against a named plugin or site.

## The proof

The reviewer writes three things in the pull request: the WordPress versions the code ran on, the place in the source that confirms the facts, and what Test showed. "Looks good" is not a review.

## Staying correct

- `updated` is the day the entry was written or its facts were last checked, not the day a comma moved.
- We aim to check security entries again after every major WordPress release and all others once a year. Maintainers keep track of which entries are due, security first, and an entry that is due is not blocked.
- `checked` says who checked the entry, on which day and against which WordPress version. Only a person writes it, after the review above. An entry without it has not been checked by a person. Authors never add this field to their own entry.

## When an entry is wrong

1. Anyone reports it with the form "Report a wrong entry".
2. If following the entry makes a site unsafe, the entry is taken out first and corrected after that.
3. A correction goes through the same steps as a new entry.
4. The pull request says what was wrong, so the same mistake is not made twice.
