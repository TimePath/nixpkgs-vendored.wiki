Mirror created via:
```
for hash in `git log --oneline --reverse refs/heads/$branch | awk 'NR % 100000
 == 0' | awk '{ print $1 }'`; do git push personal +$hash:refs/heads/master; done
```