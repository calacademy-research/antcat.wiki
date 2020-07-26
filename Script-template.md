Like these: https://github.com/calacademy-research/antcat/issues?utf8=%E2%9C%93&q=label%3Ascript+

```

- [ ] Run script

<details><summary>Batch </summary>
<p>

```ruby




```

</p>
</details>





-------



- [ ] Run script

<details><summary>Script</summary>
<p>

```ruby
EDIT_SUMMARY = 'Description here, see %github999'
ANTCATBOT = User.find_by!(name: 'AntCatBot')

# For activities and PaperTrail.
RequestStore.store[:current_request_uuid] = SecureRandom.uuid
PaperTrail.request.whodunnit = ANTCATBOT.id

# Script here
# .create_activity :update, ANTCATBOT, edit_summary: EDIT_SUMMARY

Activity.execute_script_activity User.find_by!(name: 'Fredrik Palmkron'), EDIT_SUMMARY
```

</p>
</details>

---

<details><summary>Output</summary>
<p>


```ruby


```

</p>
</details>


- [ ] Run script

<details><summary>Script</summary>
<p>


```ruby


```

</p>
</details>


---



<details><summary>Script</summary>
<p>



</p>
</details>






- [ ] Run batch - 

<details><summary>Batch 999</summary>
<p>


```ruby


```

</p>
</details>
