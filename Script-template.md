Like these: https://github.com/calacademy-research/antcat/issues?utf8=%E2%9C%93&q=label%3Ascript+

```
- [ ] Run script

```ruby
# For activities and PaperTrail.
RequestStore.store[:current_request_uuid] = SecureRandom.uuid

jonkerz = User.find(60)
Activity.execute_script_activity jonkerz, "Edit summary here, see %github123"

# For PaperTrail
def antcat_bot
  @antcat_bot ||= User.find(62)
end
PaperTrail.request.whodunnit = antcat_bot.id

# Script here
# .create_activity :update, antcat_bot, edit_summary: "see %github999"
# ```
```