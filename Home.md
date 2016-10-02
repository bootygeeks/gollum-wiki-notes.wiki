# Home

## Scratchpad

gollum_wiki_user="gollum"
gollum_wiki_group="www"

# add -r
# maybe add -u gollum

sudo -EH -u root /usr/sbin/daemon -u git -P /srv/run/gollum_wiki.pid /srv/ruby/rbenv/shims/bundle exec rackup
