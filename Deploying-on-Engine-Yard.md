* Login here: https://cloud.engineyard.com/
* Add your `ssh` key if it's the first time (and click "Apply" next to "Snapshot" and "Terminate").

---

### Checklist
#### Before deploying
* Recommended: save a db dump (click on the active instance, "Database backups").
* Spin up a new instance for testing the new release.
* Create release (because it's shown on the about page).

#### After deploying
* Run data migrations if required (`bundle exec rake data:migrate`)
* Make sure Solr is working.
* Create and publish a site notice for the release.
* Migrate the IP address to the new instance if you decide to use the second instance instead of re-deploying to the current.
* Terminate instance after testing/switching to a new instance.

#### TODO checklist suitable for PRs
```
- [ ] Download db dump
- [ ] Draft site notice
- [ ] Merge to `master`

##### TODO
- [ ] Create release
- [ ] Deploy to live
- [ ] Add site notice

- [ ] Other things to not forget (run data migrations, invalidate reference caches)
- [ ] Make sure Solr is working ([test reference](http://antcat.org/references/143068/edit))
- [ ] GitHub cleanup (close issues etc)
```

#### Site notice draft template
```
Site notice draft

---

Title (AntCat 3.3.)

##### Changes and new features

* Zzz (%github)
* Zzz (%github)
* Zzz (%github)

##### New database scripts

* %dbscript:Name


##### Grab bag changes

* "3.3.-tweaks" (%github)
```

---

### Solr
##### Start/reindex Solr
This is required after deploying on a new instance. You need to do this on both application servers, since the Solrs does not share any files (it's on the TODO to setup a symlinked subdir).

```sh
cd /data/antcat/current
RAILS_ENV=production bundle exec rake sunspot:solr:start
RAILS_ENV=production bundle exec rake sunspot:solr:reindex

# Or:
/data/antcat/current/script/solr/restart_and_reindex production
```

If autocompletion in the reference search box doesn't work, then you probably need to start Solr. Usually it's not required to start/reindex Solr after re-deploying, but sometimes Solr's pid files become stale. When this happens, reference autocompletion may work, but saving references (will makes Solr index/reindex them) will not work.

This message will be shown when trying to `rake sunspot:solr:reindex` and the pid is stale:

```
Error - RSolr::Error::Http - 500 Internal Server Error - retrying...
Error - RSolr::Error::Http - 500 Internal Server Error - ignoring...
Error - RSolr::Error::Http - 500 Internal Server Error - retrying...
Error - RSolr::Error::Http - 500 Internal Server Error - ignoring...
```

To fix it: `ps aux | grep solr`, find the pid, and `kill <pid>`. And then start Solr.

This reference can be used for testing purposes: http://antcat.org/references/143068.

### SSH

How to fix `WARNING: POSSIBLE DNS SPOOFING DETECTED!`:
* Read [ey-docs/ssh-troubleshooting](https://github.com/engineyard/ey-docs/blob/master/pages/ssh-troubleshooting.md) and run `ssh-keygen -R <hostname>`.

### Importing a db dump to staging

Download db dump from database backups (dumped once per day) and set env variables:
```sh
DB_SERVER=.....compute.amazonaws.com
DB_DUMP_FILE=......sql.gz
```
or manually trigger dump:

```sh
# Remote.
NOW=$(date +"%Y-%m-%dT%H-%M-%S")
DB_DUMP_FILE="antcat.${NOW}.sql"
mysqldump -u deploy antcat > "/tmp/${DB_DUMP_FILE}"
gzip "/tmp/$DB_DUMP_FILE"
echo "Dumped to /tmp/${DB_DUMP_FILE}.gz"
echo "Run locally to set ENV variable:"
echo "DB_DUMP_FILE=\"${DB_DUMP_FILE}.gz\""
```

Download and import:
```sh
# Locally.
scp -o StrictHostKeyChecking=no deploy@antcat.org:/tmp/antcat.2020-03-06T21-01-57.sql.gz .

DB_SERVER_THAT_WILL_BE_DROPPED="ec2-35-165-205-57.us-west-2.compute.amazonaws.com" # Make sure it's not production!!!
scp $DB_DUMP_FILE deploy@$DB_SERVER_THAT_WILL_BE_DROPPED:/tmp # From local to other remote.

ssh -o StrictHostKeyChecking=no deploy@$DB_SERVER_THAT_WILL_BE_DROPPED 'mysql -u root -e "DROP DATABASE antcat;"'
ssh -o StrictHostKeyChecking=no deploy@$DB_SERVER_THAT_WILL_BE_DROPPED 'mysql -u root -e "CREATE DATABASE antcat;"'
ssh -o StrictHostKeyChecking=no deploy@$DB_SERVER_THAT_WILL_BE_DROPPED "zcat /tmp/$DB_DUMP_FILE | mysql -u root antcat"
```

### Switching production environment

* Let Joe know so he's ready to update the AntWeb import script.

#### Copy data to new production db

```
# ...
```

#### Put up maintenance page

* 'Select Maintenance Action': 'Enable Maintenance Mode'
* 'Select Application for Maintenance': 'All Applications in Environment'
* Click 'Update'

#### Migrate IP

From the Engine Yard Dashboard: 'Tools' -> 'IP Addresses' -> 'IP Migration Assistant'

* 'Select Source Environment': Select live IP in the 'Source' column (should be `54.68.32.9`, check with `nslookup antcat.org`)
* 'Select Destination Environment': Select new production environment in the 'Destination' column
* Click 'Migrate'
