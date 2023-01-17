gitui:
 - undo_last_commit()
 - get_head
 - get_head_refname

stash
 - stash list -> human readable <-> sha
   ```
   stash@{0}: On master: bbb
   ```

changes list
 - rename / copied 표시

diff
 - new file은 +, - 없이 원본으로
 - load full file

Done
----

- diff - scroll
- commit files - scroll : class fit or style height
- octstatusicon - status and color
- Reference - repo.refname_to_id("HEAD")
