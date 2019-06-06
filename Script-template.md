Like these: https://github.com/calacademy-research/antcat/issues?utf8=%E2%9C%93&q=label%3Ascript+

```
- [ ] Run script

```ruby
jonkerz = User.find 60
Activity.execute_script_activity jonkerz, "Edit summary here, see %github123"

# For PaperTrail
antcat_bot = User.find 62
PaperTrail.whodunnit = antcat_bot.id

# For the activity feed
User.current = antcat_bot

# Script here
# ```
```