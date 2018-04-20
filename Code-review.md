There are 4 ways to make code review for your code in codeisok:
1) Commitdiff review.
2) Branchdiff review.
3) Blob review.
4) Review for diffs between two commits in log.

# Commitdiff review
Every commit in the tool can be reviewed. To do so you have to find exact commit in log and press "Commitdiff" button.

![commitdiff button](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_commitdiff_button.png)

The tool will navigate you to "Commitdiff" page where you will see all files changed in commit with few options to make your code browsing and code review convenient.

## Unified mode
Code may be viewed in unified mode, side-by-side and plain text mode. Also there is "Treediff" option available for unified and side-by-side modes to display changed files as a tree.

![unified mode](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_commitdiff_page.png)

Unified mode is a default mode displaying code the same way as [git show](https://git-scm.com/docs/git-show) command does. 

To review line of code in this mode you need to click "+" button next to particular line of code you'd like to comment.

![comment line](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_commitdiff_comment_line.png)

Leave your message on opened popup, pay attention to bottom pane with review name. If your branch name or commit message contains mask of tickets in tracker (JIRA or Redmine) codeisok will complete "Review name" field automatically. If not, you'll have to specify review name manually. 

![comment message](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_commitdiff_comment_message.png)

Review name will automatically connect your code review to ticket in tracker (if ticket exists in the system of course). It will post comments in ticket and draw links to your tracker in code review pages and emails.

One can add as many comments as required, any comment may be amended or deleted. When code review is done it's necessary to finish it. Or discard all code review if you changed your mind.

Both options are available from the bottom panel in review.

![comment message](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_commitdiff_finish_review.png)

Multiple lines of code can be commented in codeisok. To do so you need to drag "+" button from start line to the end line of code block you'd like to comment.

![multiple lines comment](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_commitdiff_multiple_lines.png)

## Side-by-side mode
This mode shows two panels with old and new state for every file. Reviewer can add comments to both sides, for changed lines only.

Comments added in side-by-side mode are visible in unified mode and vice versa. 

![sbs comment](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_commitdiff_sbs_comments.png)

Saving and discarding logic for this mode is the same as for unified mode.


# Branchdiff review
Branchdiff mode works the same as commitdiff but based on difference between [branches in git](https://git-scm.com/book/en/v2/Git-Branching-Branches-in-a-Nutshell).

To view a branchdiff one should navigate to main project dashboard and press "Branchdiff" button in branch context menu.

![branchdiff](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_branchdiff.png)

All other things here working the same way as for [commitdiffs](https://github.com/badoo/codeisok/wiki/Code-review#commitdiff-review) described above.

# Blob review
This review mode allows reviewer to review full file contents for any file revision. Reviewer may find this mode by clicking:
1) To file name in commitdiff/branchdiff mode.
![file link](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_blob_file_link.png)

2) To "Blob" button in commit details in changed files list.
![commit details](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_blob_commit_files.png)

3) To "Blob" button in files/folders tree for any code version.
![files tree](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_blob_files_tree.png)

Review logic for blobs is similar to [unified](https://github.com/badoo/codeisok/wiki/Code-review#unified-mode) commitdiff review but obviously available for the one file only.
![blob comment](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_blob_comment.png)

# Review for diff between two commits
To see what was changed between two commits in the stream and to be able to comment such changes, reviewer has to:
1) Select first commit to diff
![select first commit](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_diff_between_commits.png)

2) Press "Diff with selected" button in context menu for another commit
![select second commit](https://raw.githubusercontent.com/wiki/badoo/codeisok/review_diff_between_commits_second.png)

All other things here working the same way as for [commitdiffs](https://github.com/badoo/codeisok/wiki/Code-review#commitdiff-review) described above.